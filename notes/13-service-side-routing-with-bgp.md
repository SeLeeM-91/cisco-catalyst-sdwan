# Topic 13: Service-side routing with BGP

**Source for this note:** Cisco documentation.

## The short version

BGP on the service side is ordinary BGP between the edge and the LAN routers, running inside
a service VPN. The boundary is the same one OSPF has, but BGP brings three things that
change the arithmetic:

- **Distances decide who wins.** Cisco's BGP template defaults are 200 for internal and
  local routes and 20 for external ones, and those numbers sit against the overlay's own
  distance, so which table a prefix lands in is a design choice, not a detail.
- **BGP into OMP is not automatic.** Connected and static go up on their own. BGP routes
  learned from the LAN do not, until the OMP side advertises them.
- **OMP into BGP is never automatic.** The address family has to redistribute OMP, with a
  route policy if the LAN should not see the whole fabric.
- **The AS path can travel.** Propagate AS Path carries it into the OMP route, so the far
  side can see where a prefix came from rather than only that it exists.

## Where BGP sits on an edge

The edge is the meeting point of two routing domains, the LAN on the service side and the
overlay on the transport side, and BGP is the LAN's half of that boundary in any service VPN
other than VPN 0 or VPN 512. Cisco also allows BGP on the transport side, in VPN 0, for a
device that is not directly connected to the WAN cloud. That is a separate template with a
separate job, and this note is about the service side.

![a LAN prefix crossing the overlay: LAN router A over eBGP to Edge A, an OMP route carrying the origin and the AS path, Edge B, and LAN router B, with the advertise and redistribute steps marked](../diagrams/13-bgp-path.png)

[Open the Excalidraw source](../diagrams/13-bgp-path.excalidraw)

The template is reached in the classic model from Configuration > Templates > Device
Templates > Create Template > From Feature Template, then Service VPN, then Additional VPN
Templates, then BGP.

## The basic block

| Field | Range or default |
| --- | --- |
| Shutdown | No to enable BGP for the VPN |
| AS number | Local AS, required |
| Router ID | Dotted decimal, 32 bits |
| Propagate AS Path | Off by default; carries AS path information into OMP |
| Internal routes distance | 0 through 255, default 200 |
| Local routes distance | 0 through 255, default 200 |
| External routes distance | 0 through 255, default 20 |

Those three distances are where BGP differs most from OSPF in the same position. OSPF's
three all default to 110. Here the local and internal values are 200 and the external value
is 20, and Cisco states the effect directly: by default a route received locally from BGP is
preferred over a route received from OMP. Raising or lowering these is how a site chooses
between a LAN route and an overlay route for the same prefix.

## The address family block

| Field | Range or default |
| --- | --- |
| Address family | IPv4 or IPv6 unicast |
| Maximum paths | 0 through 32, iBGP multipath into the route table |
| Redistribute protocols | static, connected, ospf, omp, nat, natpool-outside, each with a route policy |
| Network | Prefix and length to advertise |
| Aggregate address | Prefix, AS set path, summary only |

Cisco names the minimum for the service side explicitly: choose **OMP** under Redistribute,
because OMP routes are not redistributed into BGP by default. That single line is what gives
the LAN the rest of the fabric.

The aggregate options are the usual pair. AS set path generates the AS set for the
aggregate, and summary only filters the more specific routes out of the update.

## Neighbors

At least one neighbor is required for BGP to function at all.

| Field | Range or default |
| --- | --- |
| Neighbor address | IPv4 or IPv6 |
| Remote AS | The peer's AS number |
| Address family | IPv4 unicast is the only one the software supports |
| Maximum prefixes | 1 through 4294967295, default 0 for no limit |
| Threshold | Percentage of the maximum at which to warn or restart |
| Route policy in, route policy out | Optional policy on each direction |
| Shutdown | On to bring the session up |

| Advanced field | Range or default |
| --- | --- |
| Next-hop self | Off by default |
| Send community, send extended community | Off by default |
| Negotiate capability | On by default |
| Source interface address or name | Optional, for the TCP connection |
| eBGP multihop | TTL 0 through 255, default 1 |
| Password | MD5 authentication, up to 25 characters |
| Keepalive time | 0 through 65535 seconds, default 60 |
| Hold time | 0 through 65535 seconds, default 180 |
| Connection retry time | 0 through 65535 seconds, default 30 |
| Advertisement interval | 0 through 600 seconds, default 5 for iBGP and 30 for eBGP |

The maximum prefixes field with its threshold is the practical guard on a service-side
session: it caps what a misbehaving LAN router can push into the edge, and the warning or
restart choice decides what happens when the cap is reached.

## BGP into OMP

Cisco's BGP page is direct about the default: IOS XE devices advertise connected and static
routes to OMP on their own, but they do not advertise BGP external routes learned by the
device. On the OMP side that is the `advertise bgp` line with a route map:

```
sdwan
 omp
  address-family ipv4 vrf 10
   advertise bgp route-map LAN-IN
   advertise connected
   advertise static
```

Two things about that line are worth knowing before it is typed. The route map has to exist
first: from Manager 26.2.1 the association is validated, and an undefined route map is
rejected rather than silently ignored. And the route map is where the site filters what it
sends, so the fabric sees the prefixes the site means to advertise rather than everything
the LAN router hands over.

Propagate AS Path is the field that decides whether the AS path travels with the route. With
it on, the OMP route carries the path, and the receiving site can make a policy decision
based on where the prefix came from. With it off, the prefix arrives without that history.

## OMP into BGP

The other direction has no default at all. The address family's Redistribute list has to
include OMP, and a route policy is the difference between the LAN learning a handful of
summaries and the LAN learning every prefix in the fabric. On a large overlay that policy is
not optional in practice, because the edge would otherwise push the whole OMP table into a
LAN router that has no reason to hold it.

## Where it lives in each model

- **Classic device template:** Service VPN > Additional VPN Templates > BGP, one template
  per service VPN, with the AS, distances, address family, neighbors and route policies
  inside it. The transport-side BGP template lives under Transport and Management VPN and
  Additional VPN 0 Templates.
- **Configuration group:** the Service profile carries the BGP feature, with the same
  redistribution list that includes OMP.
- **CLI on IOS XE:** a normal BGP process inside the VRF, so `router bgp <asn> vrf <vpn>`
  with the address family, redistribution and neighbors under it, and the OMP side under
  `sdwan omp address-family ipv4 vrf <vpn>`.

## What to check

- `show ip bgp summary vrf 10` for the neighbor state and the prefix counts, which is the
  first place a policy or a timer problem shows.
- `show ip bgp vrf 10` for the table, and the local preference and AS path on each entry.
- `show ip bgp neighbors vrf 10` for the timers, the capabilities negotiated and the policies
  applied in each direction.
- `show ip protocols vrf 10` for the redistribution as the router has it.
- `show sdwan omp routes` for what the edge put into the overlay, with the origin type on
  each route: BGP external or internal is what says whether the advertise line did its job.

## What I took from it

- The boundary is the same as OSPF's, but the defaults are not. Distances of 200 and 20
  instead of 110 make the choice between a LAN route and an overlay route explicit, and the
  default already prefers the LAN's own BGP route over the overlay's.
- Both directions need a line, and only connected and static go up on their own. The two
  lines to remember are `advertise bgp route-map` on the way into the overlay and
  `redistribute omp` on the way out.
- The route policy is not decoration in either direction. One decides what leaves the site,
  the other decides how much of the fabric lands on a LAN router.

## Sources

Cisco, December 2026:

- [Cisco Catalyst SD-WAN Routing Configuration Guide, Release 26.x and Later, "Configure
 BGP" - the feature template path through Service VPN and Additional VPN 0 Templates, the
 basic block with the three distances and their defaults, the address family with the
 redistribution list, the neighbor and advanced neighbor fields, and the statement that BGP
 external routes are not advertised to OMP by default](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/border-gateway-protocol/configure-bgp.html)
- [Cisco Catalyst SD-WAN Routing Configuration Guide, Release 26.x and Later, "OMP route
 redistribution" - BGP listed among the protocols that need explicit configuration, the
 `advertise bgp route-map` example, and the route map validation introduced in Manager
 26.2.1](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/OMP-routing-protocol-ref/omp-route-redistribution.html)
- [Cisco Catalyst SD-WAN Configuration Groups Reference Guide, "Service Profile" - the BGP
 feature in the Service profile and its redistribution options, including omp](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/config-groups/configuration-group-guide/m-service-profile-config-group.html)
