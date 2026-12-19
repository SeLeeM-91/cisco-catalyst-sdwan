# Topic 7: VPNs and segmentation: VPN 0 as transport, service VPNs, VRF

**Source for this note:** Cisco documentation.

## The short version

A VPN in SD-WAN is a segment: its own routing table, its own interfaces, and its own
address space. Three kinds exist, and the numbers are fixed:

- **VPN 0**, the transport VPN, carries the control traffic and every TLOC. On IOS XE this
  is the global VRF.
- **VPN 512**, the management VPN, carries out-of-band management traffic. On IOS XE this
  is the VRF `Mgmt-Intf`.
- **Service VPNs**, everything else, carry the user traffic at a site.

The part that confused me first: VPN and VRF are the same thing seen from two sides. Cisco
says so directly, "in the context of Cisco Catalyst SD-WAN, the terms VRF and VPN are used
interchangeably", and on IOS XE the VPN is literally configured as a VRF. When Manager
pushes a VPN feature template to an IOS XE device, it converts the VPN into a VRF on the
device. So the note keeps both words, but they are one mechanism.

## What a VPN actually is

Segmentation is not new. Cisco puts it plainly: the common forms are VLANs at Layer 2 and
VRFs at Layer 3, and a Layer 3 segment gives you two things, a route table of its own and
the ability to attach interfaces to that table.

The problem with doing only that is scope: a VRF on one router isolates traffic on that
router and nowhere else. SD-WAN extends it by carrying the segment identifier in the
packet, so the segment survives the trip across the overlay:

- The segment is decided at the edges of the router.
- The identifier travels in the packet.
- The transport in the middle knows nothing about segments.

That last point matters operationally. The underlay, whatever it is, does not need to be
VRF-aware, because the segmentation information is inside the overlay packet, not in the
underlay header.

## VPN 0: the transport VPN

VPN 0 carries the control plane and every transport interface. Cisco's description of it:

- It handles all control plane traffic carried over OMP sessions in the overlay.
- A device needs at least one interface in VPN 0 to take part in the overlay at all.
- At least one of those interfaces has to connect to a WAN transport, internet, MPLS or
  metro Ethernet.

A fresh device starts with every interface in VPN 0 except the management interface, and
every one of them shut. That is why an unconfigured edge has no control connections: the
interfaces exist, they are just down and have no color.

A transport interface in VPN 0 becomes a TLOC when three things are set on it: an IP
address, a color, and an encapsulation. That is the same set from the TLOC note, and it is
why VPN 0 is the only place those three live together.

On IOS XE, VPN 0 is the **global VRF**. The reason is separation by default: keeping every
TLOC in the global VRF means the transport network cannot reach the service network unless
something is deliberately configured to allow it. Several transport interfaces can sit in
the same global VRF and forward between each other.

## VPN 512: the management VPN

VPN 512 is out-of-band management, and it has three properties worth knowing:

- It is part of the factory-default configuration on IOS XE edges, configured and enabled
  by default. On controllers it is not configured by default.
- It is local to the device. It is not advertised in the overlay.
- On IOS XE it is the VRF `Mgmt-Intf`.

The consequence of the second point: if I want a management network that is reachable
across the overlay, VPN 512 is the wrong number. Cisco says to create a VPN with a number
other than 512 for that.

IPv6 is supported on transport interfaces in VPN 0 but not in VPN 512, so a dual-stack
management path is not a thing here.

## Service VPNs

Everything that is not 0 or 512 is a service VPN: the LAN side, the user traffic, the
routing protocols that face the site. An interface in a service VPN connects to a local
site network, not to a WAN cloud, and can carry the usual per-segment features, BGP, OSPF,
VRRP, QoS, shaping and policing.

The numbers are where the documentation stops agreeing with itself, which is worth writing
down rather than smoothing over. Three Cisco pages, three ranges:

| Page | Service VPN / VRF range it gives |
| --- | --- |
| Network Configuration Guide, "VPN" | VPNs 1–511 and 513–65530 |
| Same guide, "Configure VPN" | 1–65527, except 512 |
| Segmentation Configuration Guide, 17.x | VRF ID range 1 to 65525, excluding 512 |

All three agree on the only part that matters in practice: **0 and 512 are reserved, and
everything else is available.** The upper bound is somewhere just under 65535 and the pages
disagree by a few. If a design ever gets near it, the number to trust is the one in the
release notes for that specific release, not this table.

There is a scale limit that does have a real number. Segmentation supported 300 VRFs per
device originally; from Cisco IOS XE Catalyst SD-WAN Release 17.13.1a and Cisco Catalyst
SD-WAN Control Components Release 20.13.1 that went to 2,000 VRFs in the overlay with up to
500 on a single device.

## The identifier that travels

Each VRF on a router has a label. The router sends the label and the VRF ID to the
Controller, the Controller passes that router-to-VRF mapping to the other routers, and a
remote router uses the label to send traffic into the right segment. The receiving router
uses the label to demultiplex the traffic back into the right table. Cisco compares it to
how MPLS labels are used, and says the design is built on standard RFCs.

Two things follow from that:

- Every prefix on the Controller carries its VRF context, so the same prefix can exist in
  two segments without the two colliding. Each one is a separate route in a separate table.
- Isolation is a property of the tables. Two segments that both use 10.1.1.0/24 are not in
  conflict, they are simply two routes that never meet, unless something is configured to
  leak between them.

## Traffic between segments: route leaking

By default a service VPN cannot reach another service VPN, and neither can reach the
transport. Sharing a service across segments is a deliberate configuration: route leaking
replicates routes between VRFs through the RIB.

Cisco describes three shapes:

- **Global VRF to service VPN.** Bidirectional replication between VPN 0 and a service VPN,
  which is how a common service in the transport or a shared central service is made
  reachable from a segment.
- **Multiple service VPNs into the global VRF.** Several segments can leak their routes up
  to the global VRF at once.
- **Service VPN to service VPN.** Inter-service leaking keeps the exchange local to the
  device at a site instead of putting those routes through the Controller.

Leaked routes keep their properties, metric, source VPN, tags, administrative distance and
origin, and route maps can filter what leaks. There is also an OMP administrative distance
setting (range 1–251) so that a real OMP route can be preferred over a leaked one when both
describe the same prefix.

The usual reasons to use it are a central service that should not be duplicated per
segment, reaching branches that have not migrated to SD-WAN yet, and managing service-side
equipment through the underlay.

## Configuring it on an IOS XE edge

The first thing to know is the mode. On IOS XE SD-WAN devices, `config terminal` is not
supported; configuration is done in `config-transaction`.

A service VRF, with a route distinguisher and both address families:

```
config-transaction
 vrf definition 10
  rd 1:10
  address-family ipv4
   exit-address-family
  address-family ipv6
   exit-address-family
  exit
 exit
```

The interface that faces the site goes into that VRF with `vrf forwarding`, and gets an
address inside it:

```
config-transaction
 interface GigabitEthernet 2
  no shutdown
  vrf forwarding 10
  ip address 192.0.2.2 255.255.255.0
  exit
 exit
```

The transport side is the global VRF, and it needs a tunnel interface plus the tunnel
parameters that make it a TLOC:

```
config-transaction
 interface Tunnel 2
  no shutdown
  ip unnumbered GigabitEthernet1
  tunnel source GigabitEthernet1
  tunnel mode sdwan
  exit
exit

config-transaction
 sdwan
  interface GigabitEthernet 2
   tunnel-interface
    encapsulation ipsec
    color lte
    exit
   exit
  exit
 exit
```

Then OMP has to advertise the VRF. Without this the segment exists on the box and goes
nowhere, because the Controller never learns its routes:

```
config-transaction
 sdwan
  omp
   no shutdown
   address-family ipv4
    advertise connected
    advertise static
    advertise ospf external
    exit
   address-family ipv4 vrf 10
    advertise connected
    exit
   exit
  exit
 exit
```

That `address-family ipv4 vrf 10` block is the line that makes a service VPN part of the
overlay rather than a local VRF. Every service VPN needs its own.

Route leaking between the global VRF and a service VPN is two `route-replicate` statements,
one in each direction, using VRF 103 as the example from the Cisco page:

```
vrf definition 103
 !
  address-family ipv4
   route-replicate from vrf global unicast connected
   exit-address-family
  exit
!
global-address-family ipv4
  route-replicate from vrf 103 unicast connected
  exit-address-family
```

## Verifying it

- `show ip vrf brief` lists the VRFs and their interfaces. This is the first check that a
  service VRF exists and that an interface is actually in it.
- `show sdwan running-config` shows what the device is really running, including the
  `vrf forwarding` lines and the `sdwan` block, which is what I want after a template push,
  not what Manager thinks it sent.
- `show ip route vrf 10` shows the segment's own table, and `show ip route` shows the
  global one.
- In `show ip route`, a leaked route is marked with a `+`: `C+` is a replicated connected
  route, and the legend line says "+ - replicated route". If the leak is configured and no
  `+` appears, the leak is not working, regardless of what the configuration says.

## What I took from it

- A VPN is a route table, not a tunnel. The tunnel is the overlay, the VPN decides which
  table the traffic belongs to on each end.
- VPN 0 is not "the WAN interface", it is the transport segment. The TLOC lives in it
  because the TLOC is transport identity, and that is also why service traffic has no
  business there by default.
- The default isolation is the feature. Transport cannot reach service, and service VPN 1
  cannot reach service VPN 2, until route leaking says otherwise.
- The identifier carried in the packet is the reason segmentation scales past one router,
  and it is why the underlay never has to know about VRFs.
- The VPN ID ranges in the docs do not fully agree, so the safe rule is the simple one:
  avoid 0 and 512, and check the release notes before going anywhere near the ceiling.

## Sources

Cisco, read 19 December 2026:

- [Cisco Catalyst SD-WAN Network Configuration Guide, Releases 26.x and Later, "VPN" - the
 three types of VPN, the ranges, what VPN 0 requires, the tunnel interface rules, and VPN
 512 being local to the device](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/network/network-configuration-guide/sdwan-vpn/info-vpn.html)
- [Same guide, "Configure VPN" - the transport, management and service VPN configuration
 steps, the service VPN range given there, and the statement that IOS XE devices use VRFs
 and that Manager converts VPNs to VRFs](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/network/network-configuration-guide/sdwan-vpn/configure-vpn.html)
- [Cisco SD-WAN Network Segmentation, Releases 26.x and Later - segments and route tables,
 the VRF ID and label carried in the packet, the global VRF, the management VRF and the
 segmentation use cases](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/segmentation/network-segmentation.html)
- [Cisco Catalyst SD-WAN Segmentation Configuration Guide, Cisco IOS XE Release 17.x -
 the same concepts for IOS XE, the VRF ID range 1 to 65525 excluding 512, the 2,000 VRF
 scale change, and the `config-transaction`, `vrf definition`, `vrf forwarding` and OMP
 per-VRF examples](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/segmentation/ios-xe-17/segmentation-book-xe/segmentation.html)
- [Cisco Catalyst SD-WAN Routing Configuration Guide, Release 26.x and Later, "Route
 leaking" - the three leaking shapes, the properties leaked routes keep, the OMP
 administrative distance range and the note that VPN and VRF are used
 interchangeably](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/route-leaking-between-vpns-ref/route-leaking.html)
- [Same guide, "Configure route leaking" - the `route-replicate` statements in both
 directions, the `show ip route` output with the `+` replicated-route marker, and the
 `show ip route vrf` verification](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/route-leaking-between-vpns-ref/configure-route-leaking.html)
