# Topic 12: Service-side routing with OSPF

**Source for this note:** Cisco documentation.

## The short version

The service side runs ordinary OSPF between the edge and the LAN. The protocol does not
change because the router is an SD-WAN edge. What changes is where the routes go next.

- OSPF **intra-area and inter-area** routes go into OMP with no configuration at all.
- OSPF **external** routes do not. They need `advertise ospf external`.
- Routes the edge learns over OMP do **not** go into OSPF on their own. The LAN gets them
  only through a `redistribute omp` line or a default route.
- The OSPF template is attached inside a service VPN, so each segment gets its own process
  and its own areas.

## Where OSPF sits on an edge

An edge router has two routing domains meeting in one box. On the service side it speaks
OSPF to the LAN switches and routers. On the transport side it speaks OMP to the controllers
and, through them, to every other edge. The edge is the only place where the two tables
meet, and the OSPF template is where the crossing is decided.

![the two routing domains meeting at the edge: OSPF on the service VPN side, OMP on the overlay side, internal OSPF routes crossing into OMP automatically, and the external and return directions each needing a line](../diagrams/12-ospf-boundary.png)

[Open the Excalidraw source](../diagrams/12-ospf-boundary.excalidraw)

Cisco's routing guide also allows OSPF on the transport side, in VPN 0, for the case where
the router is not directly connected to the WAN cloud and has to learn its way to it. That
is a different use of the same template and not what this note is about.

## What the OSPF template configures

The template is reached in the classic model from Configuration > Templates > Device
Templates > Create Template > From Feature Template, then Service VPN, then Additional VPN
Templates, then OSPF. It belongs to the service VPN it is added to.

### The basic block

| Field | Range or default |
| --- | --- |
| Router ID | 32-bit dotted decimal, unique to the process |
| Distance for external routes | 0 through 255, default 110 |
| Distance for inter-area routes | 0 through 255, default 110 |
| Distance for intra-area routes | 0 through 255, default 110 |

All three distances default to 110, which is the IOS default for OSPF. They are split into
three fields because a network that mixes OSPF with another protocol usually needs to prefer
or defer one class of OSPF route rather than all of them.

### Areas and interfaces

An area is a 32-bit number, and area 0 has to exist for OSPF to work at all. Each area holds
a list of interfaces.

| Area field | What it does |
| --- | --- |
| Area number | 32-bit area identifier |
| Area type | Stub or NSSA |
| No summary | Stops summary routes being injected into the area |
| Translate | For NSSA, when this router translates Type 7 to Type 5: always, candidate or never |
| Area range | Prefix, cost for the Type 3 summary, and whether to advertise it |

| Interface field | Range or default |
| --- | --- |
| Interface name | `ge slot/port` or a loopback |
| Hello interval | 1 through 65535 seconds, default 10 |
| Dead interval | 1 through 65535 seconds, default 40, four times the hello |
| LSA retransmission interval | 1 through 65535 seconds, default 5 |
| Interface cost | 1 through 65535 |
| Designated router priority | 0 through 255, default 1 |
| Network type | Broadcast, point-to-point or non-broadcast, default broadcast |
| Passive interface | Off by default; advertises the address without running OSPF on it |
| Authentication | Simple, or message-digest with a key ID and key |

### The advanced block

| Field | Range or default |
| --- | --- |
| Reference bandwidth | 1 through 4294967 Mbps, default 100 |
| RFC 1583 compatible | On by default; turning it off moves the summary cost calculation to RFC 2328 |
| Originate default route | Off; when on, always, with a metric default of 10 and type 1 or type 2 |
| SPF calculation delay | 0 through 600000 ms, default 200 |
| Initial hold time | 0 through 600000 ms, default 1000 |
| Maximum hold time | 0 through 600000 ms, default 10000 |
| Policy name | A localized control policy applied to routes coming in from OSPF neighbors |

The last field is the one that matters most in practice. It is a route policy on inbound
OSPF routes, applied before they are considered for redistribution into OMP, so it is where
a prefix gets filtered or its attributes changed before it enters the overlay.

## OSPF into OMP

Cisco's OMP redistribution page draws the line between what OMP takes automatically and what
it does not:

- **Automatic:** connected, static, OSPF intra-area and OSPF inter-area routes.
- **Needs explicit configuration:** BGP, EIGRP, LISP, IS-IS and OSPF external routes.

The reason given is loop prevention and suboptimal routing, and it explains the behaviour
that surprises people: a LAN prefix in area 0 appears in the overlay with nothing configured,
while a redistributed static or a default route on the LAN router does not.

To carry OSPF external routes, the `advertise ospf external` line goes under the OMP address
family for the VPN:

```
sdwan
 omp
  address-family ipv4 vrf 10
   advertise ospf external
   advertise connected
   advertise static
```

`advertise ospf route-map <name>` applies a route map to the OSPF routes on the way in, and
the external keyword widens that to internal routes as well. Without the route map, every
OSPF route in that VPN is a candidate.

## OMP into OSPF

The other direction is not automatic, and Cisco says so directly: routes a device receives
over OMP are not redistributed into the other routing protocols on the router, because that
would push the whole overlay into the access network. The redistribution has to be turned on
on each device that needs it.

In the template that is the Redistribute table, with Protocol set to OMP, optionally with a
route policy. In the CLI it is a `redistribute omp` line under the OSPF process in that VRF.

There are two ways to give the LAN the rest of the network, and they are not the same:

- **Redistribute OMP into OSPF.** Every remote prefix becomes an OSPF route on the LAN, with
  the overlay's own metrics behind it. Correct when the LAN routers need per-prefix detail,
  and heavy on a large fabric unless a route policy trims it.
- **A default route.** `Originate default route` with always, or a static default pointing at
  the edge, and the LAN sends everything to the edge. Correct when the LAN is simple and the
  edge is the only exit, and it hides path detail the LAN does not need anyway.

## Where it lives in each model

- **Classic device template:** Service VPN > Additional VPN Templates > OSPF, one template
  per service VPN, with the areas, interfaces and redistribution inside it.
- **Configuration group:** the Service profile lists OSPF Routing as one of its features,
  alongside BGP and the interface features for the same VPN.
- **CLI on IOS XE:** a normal OSPF process inside the VRF, so `router ospf <pid> vrf <vpn>`,
  with the redistribution under it, and the OMP side under `sdwan omp address-family ipv4
  vrf <vpn>`.

## What to check

- `show ip ospf neighbor vrf 10` for the adjacencies with the LAN routers, and whether they
  reach FULL. Anything less is a timer, MTU, area or authentication mismatch, not an SD-WAN
  problem.
- `show ip ospf interface vrf 10` for the area each interface landed in, the cost, the
  network type and the timers.
- `show ip route vrf 10 ospf` for what OSPF actually installed, which is the only proof that
  the redistribution worked.
- `show sdwan omp routes` for what the edge is advertising into the overlay, with the origin
  type on each route. An OSPF route shows intra-area or inter-area or external, and that
  subtype is what tells you whether it crossed automatically or through the external line.
- `show ip protocols vrf 10` for the redistribution as the router has it, which is faster
  than reading the template back.

## What I took from it

- OSPF on the service side is ordinary OSPF. Everything SD-WAN-specific about it is the
  boundary, not the protocol.
- The asymmetry is the thing to remember: internal OSPF routes flow into the overlay by
  default, and nothing flows out of the overlay into OSPF by default.
- The origin type on an OMP route is the quickest way to see which of the two happened,
  because it says intra-area, inter-area or external on the route itself.
- A default route and a redistribution both "work" from the LAN's point of view, and they
  behave very differently the day a second exit appears.

## Sources

Cisco, December 2026:

- [Cisco Catalyst SD-WAN Routing Configuration Guide, Releases 26.x and Later, "Configure
 OSPF" - the feature template path through Service VPN and Additional VPN Templates, the
 basic, area, interface, area range and advanced field tables with their ranges and
 defaults, and the transport-side use of OSPF](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/ospf-ospfv3-protocol-ref/configure-ospf.html)
- [Cisco Catalyst SD-WAN Routing Configuration Guide, Releases 26.x and Later, "OMP route
 redistribution" - the routes OMP takes automatically, the ones that need explicit
 configuration, the statement that OMP routes are not redistributed into other protocols by
 default, and the `advertise ospf external` and route map examples](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/OMP-routing-protocol-ref/omp-route-redistribution.html)
- [Cisco Catalyst SD-WAN Configuration Groups Reference Guide, "Service Profile" - OSPF
 Routing as one of the features of the Service profile](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/config-groups/configuration-group-guide/m-service-profile-config-group.html)
