# Topic 5: OMP routes, TLOC routes and service routes

**Source for this note:** Cisco documentation.


## The short version

OMP carries three kinds of route, and each answers a different question:

- TLOC routes: where the transports are, so a path has somewhere to point.
- OMP routes, also called vRoutes: which prefix is reachable, and over which TLOC.
- Service routes: where a service sits, and which label sends traffic into it.

The first two are redistributed to the other edges. Service routes are not: the controller
keeps them in its own table and uses them to steer traffic into a service.

The second half of this note is the two path limits, because they are the part people mix
up. Both default to 4, both are called `send-path-limit` in the CLI, and they are set on
different devices for different reasons.

## What OMP does

OMP is the control plane protocol of the overlay. Every edge runs it with every controller
it has a control connection to, over the same DTLS or TLS tunnel, and it carries three kinds
of route: TLOC routes that say where a transport endpoint is, OMP routes that carry the
prefixes an edge learned at its own site, and service routes that advertise what a device
can reach through a service.

The controller takes those advertisements, keeps them in a route table, decides which paths
are best, and hands the result to the other edges. That is why an edge can reach a prefix at
a site it has never spoken to: the controller told it about the prefix and about the TLOC to
use as the next hop.

![TLOC, OMP and service routes in the controller route table and which of them reach the other edges](../diagrams/05-route-types.png)

[Open the Excalidraw source](../diagrams/05-route-types.excalidraw)

## TLOC routes

A TLOC is a 3-tuple: the system IP address of the device, a color, and an encapsulation
type. OMP advertises each TLOC separately, as a TLOC route.

The TLOC is the only part of the OMP routing domain the underlay can see. It has to be
reachable by the physical network, either directly in the routing table or as the
NAT-translated address on the outside of a NAT device. Inside OMP it plays the part BGP
gives to the next hop: an OMP route is only usable once its TLOC resolves.

A TLOC route carries:

| Attribute | What it holds |
| --- | --- |
| TLOC private address | the private address of the interface behind the TLOC |
| TLOC public address | the NAT-translated address, when there is one |
| Carrier | whether the transport is public or private |
| Color | the link type, and part of the TLOC identity |
| Encapsulation | the tunnel encapsulation type |
| Preference | used to choose between TLOCs advertising the same OMP route |
| Site ID | the site the TLOC belongs to |
| Tag | optional transitive attribute used to steer routing information to or from a group of TLOCs |

What a TLOC route tells me is that a device has a transport, at an address, with a
preference. What it does not tell me is whether anything at the far end answers. That is the
whole subject of the first troubleshooting note, and it is why the TLOC column stays up when
the path is dead.

## OMP routes

An OMP route is a tuple of a prefix and a TLOC, which is why the same prefix appears several
times in the table, once per path. In BGP terms it is the prefix in the NLRI, and the TLOC
is the next hop.

An edge advertises the routes it learned from its own site. The types it can put into OMP
are connected (direct), static, BGP, EIGRP, LISP, OSPF inter-area, intra-area and external,
OSPFv3 in the same three forms, and IS-IS. Which of those are advertised is configuration,
not automatic for all of them.

The attributes on an OMP route:

| Attribute | What it holds |
| --- | --- |
| TLOC | the next hop, as the system IP, color and encapsulation |
| System IP | the OMP speaker that originated the route, on optimized advertisements |
| Origin | where the route came from (BGP, OSPF, connected, static) and the metric that came with it |
| Originator | the OMP identifier of the originator, the address the route was learned from |
| Preference | higher is more preferred |
| Site ID | the site the route belongs to |
| Tag | optional transitive attribute used to control what is accepted, preferred or redistributed |
| VRF | the VPN or segment the route belongs to |

Some of these values are set locally (system IP, color, encapsulation, carrier, preference,
service, site ID, VRF) and some can be changed by control policy on the controller.

The status letters in `show sdwan omp routes` are the part I use most, because they say why
a path is or is not in use:

| Letter | Meaning |
| --- | --- |
| C | chosen |
| I | installed |
| Red | redistributed |
| R | resolved |
| Rej | rejected |
| L | looped |
| S | stale |
| Inv | invalid |
| U | TLOC unresolved |
| Ext | extranet |
| Stg | staged |

`C, I, R` on the mpls path and `Inv, U` on the biz-internet path is exactly the pair from
the first troubleshooting note: the prefix is still in the table over both colors, but the
second path is invalid because its TLOC does not resolve.

## Service routes

Service routes are how a device that hosts a service tells the controller about it. Hub
devices and local branch devices advertise the services in their network, and OMP sends
these using the service route SAFI bits of the OMP NLRI. The controllers keep them in their
own routing table and do not send them back out to the devices.

A service route carries:

| Attribute | What it holds |
| --- | --- |
| VPN ID | the VPN the service belongs to |
| Service ID | the service type: FW (1), IDS (2), IDP (3), and netsvc1 to netsvc4 for custom services (4 to 7) |
| Label | the service label the controller substitutes into the OMP route to send traffic through the service |
| Originator ID | the address of the service node advertising the service |
| TLOC | the transport location of the device hosting the service |
| Path ID | the OMP path identifier |

The steering happens at the controller. For traffic that has to pass through a service, the
controller replaces the label in the OMP route with the service label, which points the
traffic at the device that hosts the service. That is the mechanism behind service chaining,
and it is why service routes never need to reach the edges: only the controller acts on
them.

## The two path limits

Two limits control how many paths are advertised, they both default to 4, and they are set
on different devices. The first is the edge's limit on what it tells the controller. The
second is the controller's limit on what it hands out.

### How many paths an edge advertises per prefix

In Manager, the field is Paths Advertised Per Prefix, in the OMP part of a System profile:

- Configuration Groups, 26.x: Configuration > Configuration Groups, then the OMP feature in
  a System profile, Basic Configuration section.
- Classic templates, 20.x: Configuration > Templates > Device Templates, then the System
  template, OMP section, where the same field is listed as Number of Paths Advertised Per
  Prefix.

Range 1 to 16, default 4. The edge advertises each route-TLOC tuple to the controller, and
this caps how many equal-cost tuples it sends for one prefix. If the limit is lower than the
number of tuples, only the best route or routes are advertised.

The CLI equivalent on the IOS XE edge, through the CLI add-on template:

```
config-transaction
 sdwan
  omp
   send-path-limit 8
   commit
```

Sitting next to it in the same profile is ECMP Limit, also range 1 to 16 and also default 4,
and it is a different limit again: it caps how many OMP paths the edge installs into its own
route table. Its CLI is `ecmp-limit`. So there are three 4s in play on the edge side alone:
paths advertised, paths installed, and the controller's paths sent.

### How many paths the controller sends out, and whether it sends backups

On the controller the same setting is `send-path-limit`: the maximum number of equal-cost
routes it redistributes per prefix. Default 4, range 1 to 16, and up to 32 for a controller
in a hierarchical fabric from 20.8.x, and for any controller from 20.9.x.

The backup behaviour is a separate switch, `send-backup-paths`, and it is for controllers
only. By default OMP advertises only the best route or routes. With `send-backup-paths`
configured, it also advertises the first non-best route, in addition to the best ones.

Both live in the controller's `omp` block. This is the form Cisco's own document shows for
the controller's configuration, before and after the change:

```
vsmart1# show running-config omp | details
omp
 no shutdown
 send-path-limit   4
 no send-backup-paths
 no discard-rejected
 graceful-restart
 timers
  holdtime               300
  advertisement-interval 1
  graceful-restart-timer 43200
  eor-timer              300
```

The hold time in that output is the one that changes with the release, so it is worth
knowing what the default is before reading it as a configuration choice. On the control
components it is 300 seconds from 20.18.x, 5400 seconds on 20.16.x, 300 seconds from 20.12.1
to 20.15.x, and 60 seconds before 20.12.1. On IOS XE it is 300 seconds from 17.18.1 and
5400 seconds on 17.16.x. The advertisement interval default is 1 second, and Cisco
recommends 5 seconds on edges and 20 on the controllers.

```
vsmart1# show running-config omp
omp
 no shutdown
 send-path-limit 16
 send-backup-paths
 graceful-restart
```

In Manager, the OMP section of a controller's System profile has a Send Backup Paths field,
described as controller only, with an on or off value. I did not find a documented Manager
field for the controller's send-path-limit value itself, so on the controller I treat the
CLI as the way to set the number, and I am flagging that rather than claiming the field does
not exist.

I also could not verify the exact interactive prompt sequence for entering these on the
controller, so what is above is the running-config form Cisco documents, which is what I
would compare against after making the change.

### Why they get conflated

- Same default, 4.
- Same command name, `send-path-limit`, on both devices.
- Same block, `omp`, on both devices.
- The only difference is which device you are configuring, and what each limit governs: the
  edge's limit decides what the controller can learn, the controller's limit decides what
  the edges are offered.

Both matter when something goes wrong. If the edge advertises 4 tuples and the controller
sends 4, a policy that rejects the paths in the middle can leave an edge with nothing, even
though both limits are at their default. That is the case in Cisco's document: raising the
controller's limit and turning on backup paths is what fixed it, not touching the edge.

### Checking what is in effect

- On the edge: `show sdwan omp routes`, `show sdwan omp tlocs`, `show sdwan omp summary` and
  `show sdwan omp peers`. The routes and tlocs tell me what arrived, the summary gives the
  counts, the peers tell me the sessions are there.
- On the edge, for services: `show sdwan omp services`.
- On the controller: `show running-config omp` for the two values, and
  `show omp routes vpn <vpn> <prefix> advertised detail` for what it is actually sending.

## What I took from it

- The three route types are not three views of one thing. TLOC routes are where the paths
  are, OMP routes are what is reachable over them, service routes are where a service sits.
- An OMP route is only usable once its TLOC resolves, which is why the two tables are always
  read together.
- Service routes stop at the controller by design, so an edge never sees them and never
  needs to.
- Path limits: find out which of the three is biting before changing anything, and remember
  the controller's limit and the edge's limit are the same command on different boxes.


## Sources

Cisco, read 17 December 2026:

- [Cisco Catalyst SD-WAN Routing Configuration Guide, Release 26.x and Later, "OMP route
 advertisements" - OMP routes and TLOC routes, the site-local route types, and the
 attributes of each](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/OMP-routing-protocol-ref/omp-route-advertisements.html)
- [Same guide, "Configure OMP" - Paths Advertised Per Prefix and ECMP Limit with their
 ranges and defaults, the Manager paths for Configuration Groups and classic templates, the
 send-path-limit and ecmp-limit CLI procedures, and the Send Backup Paths field](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/OMP-routing-protocol-ref/configure-omp.html)
- [Cisco Catalyst SD-WAN Routing Configuration Guide, Cisco IOS XE Release 17.x, "Configure
 OMP" - the classic template path through Configuration > Templates > Device Templates and
 the System template OMP fields](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/routing/ios-xe-17/routing-configuration-guide-17-x/OMP-routing-protocol-ref/configure-omp.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference, OMP Commands - `send-path-limit`
 and `ecmp-limit` in OMP configuration mode, their defaults, ranges and the hierarchical
 fabric increase to 32](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-omp-commands.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Release 26.x and Later, "Service
 chaining in Cisco SD-WAN" - service routes advertised over the service route SAFI, the
 attributes, and the controller keeping them in its RIB](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/service-chaining-wrapper/service-chaining-sdwan.html)
- [Same guide, "Configure service chaining" - the service route a hub advertises for a
 firewall or a custom service, and the label the controller substitutes](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/service-chaining-wrapper/configure-service-chaining.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference, Troubleshooting Commands -
 `show sdwan omp routes`, `show sdwan omp tlocs`, `show sdwan omp services`, `show sdwan omp
 summary` and `show sdwan omp peers`](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-troubleshooting-commands.html)
- [Cisco support document, "Troubleshoot OMP Route Instability in Failover Scenario" - the
 controller running-config with send-path-limit and send-backup-paths, what each setting
 does, and the change that fixed the case](https://www.cisco.com/c/en/us/support/docs/routers/sd-wan/218089-troubleshoot-omp-route-instability-in-fa.html)
- [Cisco Catalyst SD-WAN Network Configuration Guide, Release 26.x and Later, "TLOC" - the
 system IP, color and encapsulation definition](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/network/network-configuration-guide/sdwan-tloc/tloc.html)
