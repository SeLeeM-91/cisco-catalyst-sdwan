# Troubleshooting 1: TLOC state up, BFD state down

## The short version

The topology: one Controller, one Validator, one Manager, four sites, and one edge router
per site with two transports (MPLS and internet). The Manager device list has three columns
that look like they measure the same thing: TLOC status, BFD sessions, and control
connections. They do not. Each one is built from a
different test at a different end of the network, and they can disagree for a long time
without any of them being wrong.

The case I worked through: initially the status was showing TLOC 2/2, BFD 6/6,
and control connections 3/3. I shut the far-end interface on the INET transport router in
the path. Edge1's own GigabitEthernet1 never moved. Manager then showed TLOC 2/2, BFD 3/6,
and control connections 2/2. Two columns said the site was healthy while the third said
half its tunnels were gone, and the third one was the honest one.

The reason is simple once the three are separated. TLOC state is local. It reports the
device's own interface and tunnel, and it never tests the far side. BFD is the only one of
the three that needs an answer from the other end, so it is the one that drops when the
path dies somewhere you cannot see from the edge.

## What each column is built from

| Column | Built from | Whose state it reports |
| --- | --- | --- |
| TLOC | the local transport interface, the tunnel interface on it, and the TLOC being registered | the local device only |
| BFD | a session over the IPsec tunnel that needs a reply from the remote TLOC | both ends of that tunnel |
| Control connections | DTLS or TLS sessions to the Validator, Manager and Controllers | the local device and the controllers |


## Two things called BFD

Cisco ships two features under the same name, and which one I am looking at decides what a
failure means:

- **Legacy BFD**, from Cisco IOS XE Catalyst SD-WAN Release 17.3.1a, is BFD for the routing
  protocols. It tracks a neighbor learned by BGP, OSPF or static routing so a dead path is
  noticed faster than the protocol's own timers.
- **Cisco Catalyst SD-WAN BFD**, which Cisco calls overlay BFD, is the one behind the BFD
  column on the device list: the sessions built over the IPsec tunnels between edges, which
  is what this note is about.

They are configured and read differently, so the first question in a BFD problem is which
one I am looking at. There is also a restriction worth knowing on IOS XE devices in
controller mode: BFD for static routes is not supported, so legacy BFD cannot be used to
track a static route there.

*(Cisco docs - Routing Configuration Guide, "BFD protocol for Cisco SD-WAN", including
"Restrictions for Cisco IOS XE Catalyst SD-WAN devices in controller mode")*

## Why the TLOC count stays the same

A TLOC is the device's own connection to a transport. Cisco defines it as the combination
of the system IP address, the color that names the transport, and the encapsulation type.
All three are properties of the local device. Nothing in that definition is a measurement
of the path.

The TLOC sits on a tunnel interface, and the tunnel interface carries only DTLS, TLS and
IPsec, plus whatever the allow-service lines add. If the physical interface under the
tunnel is up and the tunnel interface is up, the device has everything it needs to
advertise the TLOC to the Controller. It does that with no knowledge of whether anyone can
reach it.

That is what happened here. The interface I shut was on the transport router, not on
Edge1. Edge1's GigabitEthernet1 stayed up, so the tunnel interface stayed up, so the TLOC
stayed up, so the device list showed TLOC 2/2 for a site that could not reach half its peers.


## Why BFD count dropped to 3

BFD is the opposite kind of test. It runs on the IPsec connection between two edges and
its job is to detect failures between forwarding engines. A session comes up only when
both ends exchange hellos and each end reports its state to the other. Cisco's state table
is built entirely from what the peer answers: an up session stays up while the peer says
up or init, and goes down when the peer says down.

So BFD has a peer, and the peer's silence is the signal. Hello packets go out every one
second by default, and if enough of them go unanswered the session is declared down, with
a default multiplier time of seven seconds. The far end here could not answer, because the
path to it was shut. BFD went down 3 of 6 sessions, which is exactly what a broken path
between some pairs looks like when the rest of the fabric is fine.

The totals matter too. The number of BFD sessions a device expects is not fixed by its own
configuration: it follows the number of remote TLOCs the Controller advertised to it. The
Controller keeps advertising them here, because Edge2 and the other peers still had their
own TLOCs up and never withdrew them. Nothing withdrew, so the total stayed at 6 and only
the up count moved. That is the difference between 0/0 and 3/6: 0/0 means the device lost
its control connection and knows about nothing, while a total that stays put with a
falling up count means the device still knows the peers and cannot reach some of them.

## What does take a TLOC down?

Only local conditions do it:

- the physical interface under the tunnel going down
- the tunnel interface going down, or the TLOC being shut
- the TLOC being disabled, which shows up in the control connection history as DISTLOC
- the device itself losing its registration, for example after its system IP or its
  configuration changes and it has to register again

Losing reachability upstream is not on that list. Neither is a firewall or a provider
outage, as long as the local interface stays up.

## The first case: shutting the interface at the far end

![TLOC list with the biz-internet TLOC up and its BFD session down](images/tloc-list-bfd-down.jpg)

*What to look at: the biz-internet row. TLOC state is up and BFD state is down on the same
TLOC, while the mpls row above it is up in both columns. One column tests the box, the
other tests the path.*

The device list is where the confusion starts, because the columns sit next to each other
and only one of them is an end to end test. In my case it read:

| Column | Value | What it meant |
| --- | --- | --- |
| TLOC | 2/2 | both TLOCs on Edge1 were up at Edge1 |
| BFD | 3/6 | three of six sessions had a peer answering |
| Control connections | 2/2 | both control connections were up |

![Manager device list showing Edge1 with Control 2/2, BFD 3/6 and TLOC 2/2](images/manager-device-list.jpg)

*What to look at: the three counters on one row. TLOC 2/2 and Control 2/2 read as healthy,
BFD 3/6 does not, and the amber health marker is the only hint on the row that something is
wrong.*

A device list that looks half healthy while the overlay is half dead is the expensive part
of this. Somebody watching the TLOC column sees green and stops looking. Meanwhile, when a
BFD session goes down, the route pointing over that IPsec tunnel is removed from the
forwarding table but stays in the routing table. The route is still there to be looked at,
the adjacency is not there to be used, and traffic takes whatever the next best path is or
gets dropped if there is none.

That is why I now read BFD first on this screen and treat the TLOC column as a check on the
local configuration, not as a health check on the network.

Two places in Manager describe the same thing less ambiguously. The Site BFD Connectivity
dashlet calls a site with a TLOC or tunnel down "Partial WAN Connectivity", which is the
phrase that matches what was actually happening. And the alarms separate the two ideas
properly: a BFD TLOC Down alarm fires when all BFD sessions for a TLOC are down, while a
Control TLOC Down alarm fires when all control connections for a TLOC are down.

The OMP route table shows the same thing from the other side. The prefix keeps its entries,
and the path over the broken TLOC carries a status that says it cannot be used:

![show sdwan omp routes with 192.168.1.0/24 over mpls as C, I, R and over biz-internet as Inv, U](images/omp-routes-biz-internet-invalid.jpg)

*What to look at: 192.168.1.0/24 appears twice, once over mpls with status C, I, R and once
over biz-internet with status Inv, U. The legend at the top of the output defines Inv as
invalid and U as TLOC unresolved, so the prefix is still reachable over mpls while the
biz-internet path is not usable. Both paths are still listed here, which is the far-end
signature: the path over the far end went unusable but did not go away. The second case is
the other way round, and its OMP table has the biz-internet path missing altogether.*

## The second case: shutting the interface on the edge

The first case had the fault away from Edge1. This one puts it on Edge1: I shut
GigabitEthernet1, the biz-internet interface, on Edge1 itself. Same missing path, and the
Manager columns move the other way.

![Manager device list with Edge1 at Control 2/2, BFD 3/3 and TLOC 1/2 while the other sites stay green](images/manager-device-list-local-shut.jpg)

*What to look at: the Edge1 row. TLOC reads 1/2 where it read 2/2 before, and BFD reads
3/3 instead of 3/6. Control stays at 2/2 and is not 0/0, because those connections ride the
mpls transport, which was never touched. The other sites are still green.*

The TLOC table on Edge1 shows where the sessions went:

![Edge1 TLOC table with mpls up in both columns and the biz-internet TLOC down with no BFD state](images/tloc-list-local-shut.jpg)

*What to look at: the biz-internet row. TLOC state is down and the BFD state is not down,
it is empty. There is no session left to report a state, because the interface under the
tunnel is shut and the TLOC went with it. The mpls row above is up in both columns.*

One number in the second screenshot is a trap. The biz-internet row still shows jitter 0.28,
loss 19.03 and latency 0.86 with the TLOC down and the BFD cell empty. Those are not current
measurements. BFD is what measures them, and there is no session left on that color to
measure anything, so the row is showing what was recorded before the interface went down.
It is not a diagnosis of this outage either: I shut the interface myself, and the row would
look the same if the interface had failed on its own.

![show sdwan omp routes on Edge2 with 192.168.1.0/24 on mpls only and the other three prefixes on mpls and biz-internet](images/omp-routes-local-shut.jpg)

*What to look at: this is Edge2's table, an edge I never touched, and 192.168.1.0/24 has a
single path left, over mpls. The biz-internet path it had is gone from a table on a
different device. The other three prefixes still show two paths each, one over mpls and one
over biz-internet, because their TLOCs were not withdrawn. Withdrawing a TLOC takes its
paths out of the OMP table, so every prefix that was riding it loses that color, on the
other edges as well as its own.*

## The two cases side by side

That empty BFD cell is the whole difference between the two cases:

| | Far end shut | Local interface shut |
| --- | --- | --- |
| TLOC state | up, TLOC count 2/2 | down on the shut color, TLOC count 1/2 |
| BFD state on the TLOC | session listed, state down | no state, the session is gone |
| BFD count on the device row | 3/6, total unchanged | 3/3, total dropped with the sessions |
| Control connections | 2/2, the mpls ones still up | 2/2, same reason |
| What it says | the far side stopped answering | the local side lost the interface or the color |
| Where to start | the path between the two edges | the local interface and its tunnel |

Both end in the same loss of forwarding. The column that moves is what tells me which side
to start on. A down BFD with the TLOC still up points away from the edge. A down TLOC
points at the edge itself.

The rule about BFD totals from earlier reads the same from the other end. Edge1 withdrew
its biz-internet TLOC, so it built no sessions on that color and its own total fell from 6
to 3. The other three sites dropped to 5/5 for the same reason: one remote TLOC left the
fabric, so there was one less session to build. Nobody's up count fell. A total that
shrinks across the fabric is a withdrawal, not a broken path.

## Checking it in order

| Command | What it tells me |
| --- | --- |
| `show sdwan control connections` | Peer type, protocol, private and public IP and port, local color, state and uptime for each control connection. Confirms the control plane is intact, which rules out the 0/0 case before looking at anything else |
| `show sdwan bfd sessions` | One line per remote TLOC: system IP, site ID, state, source and remote TLOC color, source IP and port, encapsulation, multiplier, interval and uptime. This is the list that shows which paths are dead |
| `show sdwan interface` | The local interfaces, their up or down state, addressing and the tunnel on top of them. This is the local half that TLOC state is built from, so it explains why the TLOC did not move |
| `show sdwan tunnel statistics` | Packets transmitted and received on the IPsec connections, with drops. If a tunnel shows traffic going out and nothing coming back, the path is dead regardless of what the TLOC says |

Two more that I use alongside them:

| Command | What it tells me |
| --- | --- |
| `show sdwan bfd summary` | Sessions total, sessions up, sessions max and flap count in four lines. The fastest way to see the same numbers as the device list without opening Manager |
| `show sdwan bfd history` | Past session events, which is how I tell a path that is down from a path that keeps flapping |

The order matters. Control connections first, because if they are down the rest of the
output describes a device that has fallen out of the fabric and nothing else means
anything. Then BFD sessions, which is where the actual answer is. Then interfaces and
tunnel statistics to place the fault on the local side or on the path.

![show sdwan omp peer output with one Controller peer up and R/I/S 6/6/2](images/omp-peer.jpg)

*What to look at: one peer, state up, and R/I/S 6/6/2, which is six routes received, six
installed and two sent. The control plane is doing its job, so a BFD column that is short of
its total is a path problem and not an OMP problem.*

## Which one to trust for transport health

BFD. It is the only one of the three that is answered by the far end, and Cisco's own
guidance says a down BFD session means no traffic can flow between those TLOCs. Tunnel
statistics corroborate it at the packet level.

TLOC state is useful for the opposite question: is the local side configured and up. A
down TLOC is a local fault and the fastest one to fix. An up TLOC says nothing about the
path.

## Sources

Cisco documentation, December 2026:

- [Cisco Catalyst SD-WAN Network Monitoring Guide, Release 26.x and Later, "BFD protocol" -
 the hello interval and multiplier, the three session states and the peer response table,
 the FIB and RIB behavior when a session goes down](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/network-monitoring/network-monitoring-guide/monitor-the-network/bfd-protocol-info.html)
- [Same guide, "BFD Sessions" and "Determine the Status of Network Sites" - sessions-total
 against sessions-up, the 0/0 control connection case, the underlay issue case where the
 total stays and the up count falls, and the Site BFD Connectivity states](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/Monitor-And-Maintain/monitor-maintain-book/m-network.html)
- [Cisco Catalyst SD-WAN Routing Configuration Guide, Release 26.x and Later, "BFD protocol
 for Cisco SD-WAN" - BFD running on the IPsec connection independently of the DTLS control
 tunnels, and the two BFD types](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/bfd/bi-directional-forwarding-detection-bfd-.html)
- [Same guide, "Troubleshoot common BFD errors" - starting from `show sdwan control
 connections`, with the output sample I used for the field names](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/bfd/troubleshoot-common-bfd-errors.html)
- [Cisco Catalyst SD-WAN Network Configuration Guide, Release 26.x and Later, "TLOC" - the
 system IP, color and encapsulation definition, the tunnel interface and the services it
 allows, and the restrict option](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/network/network-configuration-guide/sdwan-tloc/tloc.html)
- [Same guide, "Verify TLOC extension" - the `show sdwan bfd sessions` columns: system IP,
 site ID, state, source and remote TLOC color, source IP and port, encapsulation,
 multiplier, interval and uptime](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/network/network-configuration-guide/sdwan-tloc-extension/verify-tloc-extension.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference, Troubleshooting Commands -
 `show sdwan bfd sessions`, `show sdwan control connections` and `show sdwan tunnel
 statistics` with their descriptions](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-troubleshooting-commands.html)
- [Cisco IOS XE Catalyst SD-WAN Alarms Guide - "BFD TLOC Down", defined as all BFD sessions
 for a TLOC being down, and "Control TLOC Down", defined as all control connections for a
 TLOC being down](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/alarms-reference-guide/cisco-ios-xe-catalyst-sd-wan-alarms-guide/sd-wan-alarms-guide.html)
- [Cisco Catalyst SD-WAN Troubleshooting Guide, "Troubleshoot BFD tunnel issues" - the
 Tunnel Troubleshooting workflow from Manager 20.18.1, and the list of conditions it
 checks, from the local TLOC being created through to the BFD state](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/troubleshooting/guide/troubleshooting-guide/troubleshooting-tools-methods-wrapper/bfd-tunnel-troubleshooting.html)
- [Cisco support document, "Troubleshoot Common SD-WAN Control and Data Plane Issues" - the
 control connection failure codes, including DISTLOC for a disabled TLOC](https://www.cisco.com/c/en/us/support/docs/routers/sd-wan/222302-troubleshoot-common-sd-wan-control-and-d.html)
