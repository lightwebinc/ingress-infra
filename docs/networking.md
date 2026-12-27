# Networking

## Egress interface modes

`shard-proxy` sends IPv6 UDP multicast datagrams out of one or more named network interfaces.
The `networking` Ansible role configures the egress interface in one of two modes:

| Mode | Variable | Description |
|----------------|-------------------------|-------------------------------------------------|
| Plain ethernet | `egress_mode: ethernet` | Use an existing physical/VLAN interface as-is |
| GRE tunnel | `egress_mode: gre` | Create a GRE tunnel to a remote fabric endpoint |

Set `egress_mode` in `ansible/group_vars/all.yml` or per-host in the inventory.

---

## Plain ethernet

The simplest configuration. The proxy node has a physical or logical interface directly on (or routed
to) the multicast fabric L2 segment. No additional setup is required beyond ensuring IPv6 is enabled
on the interface and that multicast routing/MLD snooping is configured on the fabric switches.

```yaml
egress_mode: ethernet
egress_iface: eth1        # interface name on target host
```

### Ubuntu 24.04: Netplan snippet

The `networking` role writes `/etc/netplan/60-ingress-infra.yaml` (dual-stack
DHCP/SLAAC on the egress NIC plus the scope-derived multicast route; assign a
static fabric address by other means if your fabric has no RA/DHCPv6):

```yaml
network:
  version: 2
  ethernets:
    eth1:
      dhcp4: true
      dhcp6: true
      accept-ra: true
      routes:
        - to: "ff05::/16"   # matches mc_scope: site
          scope: link
```

### FreeBSD 14: rc.conf snippet

The role sets the egress NIC to DHCP + SLAAC in `/etc/rc.conf` (static fabric
addressing is left to the operator):

```text
ifconfig_vtnet1="DHCP"
ifconfig_vtnet1_ipv6="inet6 accept_rtadv"
```

---

## GRE tunnel

Use GRE when the ingress node connects to the multicast fabric over IP (e.g., a cloud VM reaching a
colocation fabric router). The role creates a GRE interface, assigns an IPv6 address to it, and
configures the routing table so multicast traffic uses the tunnel.

The fabric is **IPv6-only**. The GRE tunnel runs over IPv6 (`ip6gre` on Linux, `gif` on FreeBSD).
The local and remote endpoints are IPv6 addresses.

```yaml
egress_mode: gre
egress_iface: gre6-bsp             # the tunnel: MULTICAST_IF and the multicast route follow egress_iface
gre_local_ip6: "2001:db8:a::1"    # IPv6 address of this node (tunnel source)
gre_remote_ip6: "2001:db8:a::254" # IPv6 address of the fabric router (tunnel destination)
gre_iface: gre6-bsp               # tunnel interface name
gre_inner_ipv6: "2001:db8:2::2/64"
```

Set `egress_iface` to the tunnel interface: the proxy's `MULTICAST_IF`, the
unit's pre-start route and the multicast route the role applies all follow
`egress_iface`, not `gre_iface`. On FreeBSD the role always names the tunnel
`gif0` and does not read `gre_iface`, so set `egress_iface: gif0` there. It
appends `gif0` to `cloned_interfaces`, keeping any interfaces already listed
there. The role restarts `gif0` (`service netif restart gif0`, which creates
it) and then adds the live multicast route, so one converge brings up the
tunnel and its route. It restarts an interface only by name, and only when the
configuration it writes for it changed or, for `gif0`, when it does not run that
configuration: a converge that changes nothing leaves `gif0`, the proxy bound to
it and every other interface alone. What each converge applied is recorded in
`/var/db/ingress-infra-netif.json`, so a converge stopped between its rc.conf
writes and the restart is finished by the next one. A host without that record
(the first converge with this role) restarts only an interface that fails its
live check (`gif0` not up with its tunnel and inner address; the ethernet
interface down, or its rc.conf lines changed by this converge), so a node an
earlier version set up keeps running untouched.
It never restarts `lo0`: the BGP VIPs are added and removed live (`ifconfig
lo0 inet VIP/32 alias`, `ifconfig lo0 inet6 VIP6 prefixlen 128 alias`,
`-alias`), so 127.0.0.1, ::1 and the other VIP stay, and a VIP the role no
longer gives also loses its rc.conf line.
Every converge also compares the running `gif0` with its configuration (up, tunnel
endpoints and inner address, by value) and restarts it when they differ; after
a restart it stops with an error if they still differ, because `service netif
restart` exits 0 even when an `ifconfig` it runs fails.
It also lists the route (`bsp_mcast`) in `ipv6_static_routes`, so a boot
installs it. When a route for the prefix already goes through another
interface (`egress_iface` or `egress_mode` changed while the old interface
stays up), the role moves it there with `route change`, so the change takes
effect at once.

### Ubuntu 24.04

The role creates `/etc/netplan/61-ingress-infra-gre.yaml`:

```yaml
# /etc/netplan/61-ingress-infra-gre.yaml
network:
  version: 2
  tunnels:
    gre6-bsp:
      mode: ip6gre
      local: "2001:db8:a::1"
      remote: "2001:db8:a::254"
      addresses:
        - "2001:db8:2::2/64"
      routes:
        - to: "ff05::/16"
          scope: link
```

### FreeBSD 14

The role appends to `/etc/rc.conf`:

```text
ifconfig_gif0="tunnel 2001:db8:a::1 2001:db8:a::254"
ifconfig_gif0_ipv6="inet6 2001:db8:2::2/64"
cloned_interfaces="gif0"
ipv6_route_bsp_mcast="ff05::/16 -interface gif0"
ipv6_static_routes="bsp_mcast"
```

When `cloned_interfaces` or `ipv6_static_routes` already lists other names,
`gif0` and `bsp_mcast` are added to that list instead.

---

## IPv6 multicast routing

The proxy sends datagrams to addresses in the `FF<scope>::/16` range determined by `mc_scope`.
The OS must have a route for that prefix pointing at the egress interface.

### Route prefix derivation

The route prefix is derived automatically from `mc_scope`:

| `mc_scope` | Derived `mc_route_prefix` |
|------------|---------------------------|
| `link` | `ff02::/16` |
| `site` | `ff05::/16` |
| `org` | `ff08::/16` |
| `global` | `ff0e::/16` |

On FreeBSD hosts `link` installs no multicast route: FreeBSD reserves
`ff02::/16` (at boot `rc.d/routing` installs `ff02::/16 ::1 -reject`), so a
route for it can never be installed. Sending does not need one: the
shard-proxy sets `IPV6_MULTICAST_IF` on the egress interface, and FreeBSD then
picks that interface without a route lookup (`ip6_output()`, `in6_src.c`
`selectroute()`), so a single-segment link-scope fabric works. The role
skips the route, removes a route line an earlier converge wrote for another
scope, and prints a warning; a sender that does not set `IPV6_MULTICAST_IF`
hits the reject route. The same applies to an `mc_route_prefix` of
`ff02::/16` in any spelling.

To override (e.g. when `mc_group_id` narrows the address space further):

```yaml
mc_route_prefix: "ff05:0:0:1234::/64"   # explicit prefix, skips auto-derivation
```

Leave `mc_route_prefix: ""` (the default) to use the auto-derived scope prefix.

### Egress hop limit (routed / ip6gre mesh)

The proxy sets `IPV6_MULTICAST_HOPS` on its egress socket from `proxy_egress_hoplimit`
(rendered as `EGRESS_HOPLIMIT`). The default is `1` (a single L2 segment, matching the
binary default); on a routed or `ip6gre`-mesh fabric raise it to `64` so egress multicast
frames survive past the first hop and reach cross-tunnel receivers:

```yaml
proxy_egress_hoplimit: 64   # routed / ip6gre mesh; default 1 dies at hop 1
```

### Multicast route: Ubuntu 24.04

The route is injected as a `routes:` stanza in the egress interface's netplan file
(`/etc/netplan/60-ingress-infra.yaml` or `61-ingress-infra-gre.yaml`) and applied
immediately via `ip -6 route replace`.

```yaml
routes:
  - to: "ff05::/16"   # matches mc_scope: site
    scope: link
```

### Multicast route: FreeBSD 14

The route is persisted via an `ipv6_route_bsp_mcast` entry in `/etc/rc.conf`, and its name
is added to `ipv6_static_routes`, the list a boot (`rc.d/routing`) installs routes from.
Names already in that list stay, and `bsp_mcast` is never listed twice. After restarting
any interface it changed, the role also applies the route immediately via `route add -inet6`:

```text
ipv6_route_bsp_mcast="ff05::/16 -interface eth1"
ipv6_static_routes="bsp_mcast"
```

IPv4/IPv6 forwarding is also enabled:

```text
gateway_enable="YES"
ipv6_gateway_enable="YES"
```

---

## Multiple egress interfaces

`shard-proxy` supports comma-separated `-iface` values and fans out each datagram to all
listed interfaces. To use multiple egress interfaces, set `egress_iface` as a list:

```yaml
egress_iface:
  - eth1
  - gre0
```

The role joins the list into a comma-separated string and renders it as `MULTICAST_IF` (the env equivalent of the `-iface` flag); the multicast route and the rc.d / systemd pre-start route use the first entry.

---

## Ingress interface

The ingress (sender-facing) interface is where `shard-proxy` listens for BRC-124/BRC-128 (or legacy BRC-12) frames.
This is typically the default route interface and requires no special configuration beyond reachability
from senders.

```yaml
listen_addr: "[::]"       # bind all interfaces
udp_listen_port: 8725     # UDP ingress (always active)
tcp_listen_port: 0        # TCP ingress for reliable delivery (0 = disabled)
```

Both transports share the same forwarding pipeline; they can run simultaneously. Enable TCP by setting
`tcp_listen_port` to a non-zero port value.

If eBGP is enabled, the ingress interface IP (or BGP VIP) is announced via BGP.
See [bgp.md](bgp.md).

### Miner ingress (privileged frames)

The user ports above are transaction-only. Block announcements (BRC-131,
which carry the coinbase inline), the deprecated standalone coinbase frame
(BRC-133), and subtree data (BRC-132) are privileged control-plane frames
that egress to a broadcast group every subscriber receives, so they may
originate only from miner-tier peers. They are no longer submitted as multicast
frames (the miner multicast port is deprecated): blocks and subtrees arrive as
header-stripped **BRC-144** / **BRC-143** push frames on dedicated TCP ports,
disabled by default:

```yaml
subtree_listen_port: 8726     # TCP BRC-143 subtree push ingest; 0 = disabled
block_listen_port: 8727       # TCP BRC-144 block push ingest; 0 = disabled
```

The proxy reframes each into the fabric internally. These push ports **must** be
reachable only by miner-tier sources; enforce this at the host firewall /
provider security group (allow them only from the miner tunnel CIDRs, tunnel-
bound), since `ingress-infra` does not manage a host firewall itself. Only the
transaction port (8725) stays open to all senders. See
[bsv-multicast DESIGN.md § Ingress Authorization](https://github.com/lightwebinc/bsv-multicast/blob/main/DESIGN.md#ingress-authorization-miner-tier-gate).

### BRC-148 BEEF object plane

BEEF (`FrameVer 0x09`) is an **open** ingress class, like transactions, not
like the privileged subtree/block lanes. BEEF submission records (leading
`0xBEEF` tag) and framed 0x09 frames ride the **public tx port 8725**; no
firewall change is needed for them. `beef_listen_port` (standard **8728**)
optionally opens a *dedicated* lane for flow separation / load balancing; if
enabled, open it as a normal public ingress port (it carries no privileged
classes). The plane's multicast band is `0x1000`–`0x1FFF` (extended by
`beef_shard_bits`); deployments that enumerate multicast group ranges (mesh
`mc_router`, PIM/MLD) must permit join/forward for that band in addition to
the transaction shard groups (`0x0000`–`0x0FFF`) and control groups
(`0xF800`+). An `FF05::B:0/112` (site) or `FF0E::B:0/112` (global) range already covers it.

## Dedup backend connectivity

The tier-2 ingress dedup backend (`txid_dedup_backend`) is an out-of-band TCP
service on the management network: Redis/Valkey/Dragonfly on 6379, or Aerospike
Community Edition on 3000 (client). It is independent of the multicast fabric.
Backend errors fail open (the proxy forwards the frame and records a metric),
so a backend outage never stops ingress. See
[shard-common cache backend](https://github.com/lightwebinc/shard-common/blob/main/docs/cache-backend.md).
