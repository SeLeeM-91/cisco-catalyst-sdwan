# Topic 4: Control connections in detail

**Source for this note:** Cisco documentation only.


## The short version

A control connection is the session a WAN Edge keeps open to the control components. It
carries the configuration from Manager, the routes and policy from the Controller, and
the authentication step at the Validator. It carries no user traffic - that is the IPsec
data plane, and it has its own ports and its own problems.

Three details decide whether a router joins at all, and they are the reason this topic
exists: the protocol it runs (DTLS over UDP, or TLS over TCP), the port it uses (12346 by
default, 23456 for TLS), and what happens when a firewall blocks that port (port hopping,
and the port offset for routers behind one NAT).

From topic 2, the order is fixed: Validator first, then Manager and Controllers. This note
is about the transport underneath that order.

## DTLS or TLS

The control plane runs DTLS by default. DTLS is UDP-based, so there is no handshake to
complete and no connection state to keep on the path - which is also why a firewall has to
be told about it explicitly.

TLS is the same idea over TCP. Cisco's stated reason for offering it is that firewalls
protect TCP servers better than UDP servers: TCP is connection-oriented, so the firewall
keeps the state of the session and lets the return traffic through without a separate rule.

One command on a Controller changes the fabric to TLS:

```
vSmart(config)# security control protocol tls
```

| | DTLS | TLS |
| --- | --- | --- |
| Transport | UDP | TCP |
| Default port on the Controller | 12346 | 23456 |
| How it is set | Default, nothing to configure | `security control protocol tls` on the Controller |
| Where it is used | Everywhere by default, and always to the Validator | Where the network requires TCP |
| Firewall behavior | UDP has no state, so the rules have to name the ports | The firewall keeps state and allows the return traffic |

Three rules about mixing the two, all from the same page:

- **Connections to the Validator are always DTLS.** Cisco's wording is that these
  connections must be handled by UDP, so TLS is not an option there even when the rest of
  the fabric is on TLS.
- **TLS wins when the two ends disagree.** If one device is set to TLS and the other is
  not, the control connection between them uses TLS.
- **TLS is set per Controller, and it spreads only one hop.** Configure it on one
  Controller and every connection from that Controller is TLS, including the ones to the
  other Controllers. But the other Controllers still use DTLS to everything else until TLS
  is configured on them too. To have the whole fabric on TLS, set it on every Controller.

The TLS port can be moved off 23456 with `security control tls-port number`, any port from
1025 to 65535.

*(Cisco docs - Catalyst SD-WAN Security Configuration Guide, "Configure Control Plane
Security Parameters"; Design Guide, "Control Connections")*

One operational rule that belongs with TLS: keep the tunnel hello interval at 1000 and the
hello tolerance at 12, which are the values Cisco specifies for TLS control connections.
Longer values let the connection time out during a certificate install or renewal, and the
new certificate is then marked invalid, which keeps the control component out of the fabric
until it is fixed. Cisco notes that this can happen on Manager versions before 20.7.

*(Cisco docs - Controller Certificate Deployment Guide, "Deploy" prerequisites)*

## The ports, and why there is more than one

The base port for DTLS is 12346. The base port for TLS is 23456. That is the simple part.
The part that catches people out is that Manager and Controllers run one control
connection per CPU core, and each core has its own base port.

| From | To | DTLS destination port | TLS destination port |
| --- | --- | --- | --- |
| WAN Edge | Validator | UDP 12346 | Not used, always DTLS |
| WAN Edge | Manager | Core 0 = 12346, Core 1 = 12446, up to Core 7 = 13046 | Core 0 = 23456, Core 1 = 23556, up to Core 7 = 24156 |
| WAN Edge | Controller | Same per-core numbers | Same per-core numbers |
| Manager | Validator | 12346, then 12446 per core | Not used |
| Controller | Validator | 12346, then 12446 per core | Not used |
| Manager | Controller | 12346 | 23456 |
| Controller | Controller | 12346 | 23456 |

DTLS source ports from the edge are the base ports plus the port offset, covered in the next
section. On TLS the edge picks a random source port above 1024 and the destination is the
Controller's port.

The practical consequence: if the Manager has four vCPUs, a firewall rule that opens only
12346 does not let it reach the Validator. Each core needs its port. Cisco makes the point
that every core of every Controller and every Manager has to be connected to every
Validator, and that missing cores cause data plane and management problems later.

![which port the edge uses for each control component](../diagrams/04-ports.png)

[Open the Excalidraw source](../diagrams/04-ports.excalidraw)

*(Cisco docs - Design Guide, "Firewall Port Considerations" and Table 2, "DTLS, TLS, and
IPsec ports for SD-WAN device connections")*

## Port hopping

If the edge cannot get a control connection on 12346, it does not sit there retrying the
same port. It moves through five base ports and then starts again:

12346 -> 12366 -> 12386 -> 12406 -> 12426 -> back to 12346

Each step adds 20, which is what keeps the five ranges from overlapping once offsets are
involved. The wait between attempts grows: about 1 minute on the first port, about 2
minutes before 12386, about 5 before 12406, and about 6 before 12426.

![port hopping from 12346 through 12426 and back](../diagrams/04-port-hopping.png)

[Open the Excalidraw source](../diagrams/04-port-hopping.excalidraw)

Who hops, and who does not:

- **WAN Edge routers hop.** It is on by default, and the same base port number is then
  used for the IPsec tunnels and BFD sessions to other edges.
- **The Validator never hops.** It always connects to edges on 12346.
- **Manager and Controllers do not hop.** Cisco's note is that they normally sit behind a
  NAT that behaves, port hopping is generally not needed there, and it should be kept
  disabled on them.

On the firewall side this means opening all five base ports, and all five plus the offset
for any edge that uses an offset. Opening only 12346 gives a fabric that works until the
day it does not.

### Turning it off

```
system
no port-hop
```

Cisco recommends disabling port hopping on routers in the data center or regional hub,
and on branch TLOCs that use private colors, because a hop can disturb BFD and the data
connections. The reason is in the mechanism: a hop is a new control connection, and the
TLOC updates that go with it can be lost while the connection is unstable, leaving the
IPsec security association out of step with the peer and the BFD session down.

Two more behaviors worth knowing:

- From IOS XE Release 17.9.x, a TLOC with port hopping enabled that has a control
  connection but no BFD session port-hops about every 2 minutes, so the control connection
  flaps on that interval. That is expected, not a fault, and the fix is to get BFD sessions
  up on that TLOC rather than to chase the flap.
- Port hopping can also be triggered by something other than a failed attempt: a change of
  system IP, or adding a TLOC with a different color, can cause a hop even when port
  hopping is configured off.

*(Cisco docs - Onboarding Guide, "Port hopping" and "Effects of port hopping"; Design
Guide, "Firewall Port Considerations")*

## Port offset, and what NAT does to it

When several edges sit behind one NAT device and share a public IP address, they cannot all
start from 12346. The NAT has to tell them apart, and if they all use the same source port
the mapping is ambiguous. The port offset is the answer: a number from 0 to 19, added to
the base port.

```
system
port-offset 1
```

With the default offset of 0, an edge uses 12346, 12366, 12386, 12406, 12426. With offset
1 it uses 12347, 12367, 12387, 12407, 12427. The rule for a shared NAT is simple: one device
keeps offset 0, and the others get 1, 2, 3 and so on.

![two edges behind one NAT, each with its own port offset](../diagrams/04-port-offset.png)

[Open the Excalidraw source](../diagrams/04-port-offset.excalidraw)

The offset is a hint to the NAT, not a guarantee from it. If the NAT translates source ports
without preserving the original, it can hand out a different port anyway - when several
devices behind the same public IP want the same port, or when the port is already in use.
The public port in the device's own output is then the one that matters, not the one I
configured.

There is a subtler failure in the same area. Two edges behind one NAT can advertise the same
public IP address and the same UDP port when they learn their mappings through different
Validators. RFC 7857 allows a NAT to reuse a public port for connections to different
destinations, so the two edges genuinely end up advertising the same endpoint. The result
is a hub that cannot tell which spoke owns a session: control connections come up, and the
BFD and IPsec tunnels to those spokes never establish. The workaround is to give the spokes
stable, distinct public mappings, either endpoint-independent mapping or static
translations.

One more NAT case, on IOS XE with NAT overload on the transport interface (TLOC extension to
a public transport). The source ports for control and data connections then come from the
overload pool, 5062 to 6200, not from the 12346 range. From Release 17.10.1a,
`ip nat settings preserve-sdwan-ports` in a CLI add-on template keeps the SD-WAN ports
instead.

*(Cisco docs - Onboarding Guide, "Port offset" and "Configure the port offset"; Design
Guide, "Firewall Port Considerations" and "Ports Behind NAT Overload Interfaces")*

## How many connections, and to whom

The counts matter because a device that has fewer than it should is treated as a problem,
not as a device that is working.

- **To the Validator:** one connection per transport, and it is temporary. The edge drops it
  once it has what it needs.
- **To the Manager:** one connection, over one transport only - the first transport that
  connects. `vmanage-connection-preference` on the tunnel interface sets which transport
  wins; the default is 5, and 0 means never connect over that transport. That is how an LTE
  link is kept off the management path.
- **To the Controllers:** one connection per transport to each Controller by default. A
  single connection over one transport is enough to receive the control plane, and the
  second Controller is there for redundancy. `max-control-connections` caps how many
  Controllers an edge connects to, and by default it is set to the same value as
  `max-omp-sessions`.

If an edge cannot reach the number of components it should, its connections are "out of
equilibrium", and it keeps a permanent connection to the Validator until the count is right
again.

On the control component side the counts are fixed by the number of cores: each core of each
Manager and each Controller holds a control connection to each Validator, one connection
exists between a Manager and each Controller, one between any two Controllers, one between
any two Managers, and none at all between redundant Validators.

The safety net when the Controllers are unreachable: the edge keeps running on the last
control plane information it received for the length of the OMP graceful restart timer,
which is 12 hours by default. Losing the Controllers does not stop the tunnels that are
already up.

*(Cisco docs - Design Guide, "Control Connections", "WAN Edge Control Connections" and
"Control Connection Summary")*

## The timers

| Setting | Default | What it does |
| --- | --- | --- |
| `hello-interval` | 1000 ms | How often the edge sends a Hello on the control connection |
| `hello-tolerance` | 12 s | How long it waits for a Hello before declaring the tunnel down |

With the defaults, if no Hello arrives within 11 seconds the tunnel is declared down at 12.
The tolerance has to be at least twice the interval. The interval is in milliseconds and
the tolerance is in seconds, which is a good way to misconfigure it once.

When the two ends disagree, a tunnel between an IOS XE device and a controller uses the
values configured on the IOS XE device. The range for the interval goes from 100 ms to
600000 ms, but 100 ms on a low-bandwidth link is enough to make the control connection flap,
so Cisco's advice there is to stay above it.

Cisco also gives a bandwidth figure for control traffic: 650 to 700 kbps minimum for a
control connection carrying traffic without dropping data, with the default timers.

*(Cisco docs - Qualified Command Reference, `hello-interval`, `hello-tolerance` and
`max-control-connections`)*

### Reading the connection history

`show sdwan control connection-history` lists every attempt with an error code, and the
legend is long enough that the codes worth keeping are the ones you will actually meet:

| Code | Meaning |
| --- | --- |
| CTORGNMMIS | Certificate Org name mismatch |
| CERTEXPRD | Certificate expired |
| DISTLOC | TLOC disabled |
| VB_TMO | Peer Validator timed out |
| NOVMCFG | No configuration in Manager for the device |
| SYSIPCHNG | System IP changed |
| DUPSYSIPDEL | Duplicate system IP |
| DUPSER | Duplicate serial number |

The last four are the ones that catch people out. `NOVMCFG` is a device that reached the
fabric before Manager had a configuration for it, `SYSIPCHNG` is the re-registration case
from note 6, and the two duplicates are why a serial number and a system IP each have to be
unique per device.

*(Cisco docs - Qualified Command Reference, `show sdwan control connection-history`, "Legend
for Errors")*

## What I would check on a device

| Command | What it shows |
| --- | --- |
| `show sdwan control connections` | Peer type, protocol (dtls or tls), peer private and public IP and port, color, state, uptime. The public port is what the NAT is actually using |
| `show sdwan control local-properties` | The same private and public port view, plus the certificate and organization fields from topic 3 |
| `show sdwan control connections-history` | Past connection attempts and why they failed, when the current state looks fine but the uptime is short |

Three patterns to look for first:

- A connection that is up but flapping on a fixed interval points at port hopping, not at
  the network - especially on a TLOC with no BFD session.
- A control connection that never leaves the first port while a firewall sits in the path
  usually means the firewall allows 12346 only, and the hop to 12366 is being dropped.
- Two spokes behind one NAT that authenticate but never form tunnels to each other point at
  duplicate public endpoints rather than at certificates.

*(Cisco docs - Qualified Command Reference, troubleshooting commands; Design Guide,
"Firewall Port Considerations")*


## Sources

Cisco documentation, December 2026:

- [Cisco Catalyst SD-WAN Design Guide - "Control Connections", "WAN Edge Control
 Connections", "Control Connection Summary", "Firewall Port Considerations" with the DTLS,
 TLS and IPsec port table, and "Ports Behind NAT Overload Interfaces"](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/SDWAN/cisco-sdwan-design-guide.html)
- [Cisco Catalyst SD-WAN Security Configuration Guide, Release 26.x and Later, "Configure
 Control Plane Security Parameters" - DTLS by default, the TLS command, TLS precedence, the
 Validator staying on DTLS, the TLS port](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/security/security-configuration-guide/configure-security-param.html)
- [Cisco Catalyst SD-WAN Onboarding Guide, Release 26.x and Later, "Port hopping" - the five
 base ports, the wait times, who hops and who does not, `no port-hop`, the 17.9.x flapping
 behavior](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/firewall-ports-for-deployments/port-hopping.html)
- [Same guide, "Port offset" - the 0 to 19 range, the duplicate public endpoint problem and
 RFC 7857](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/firewall-ports-for-deployments/port-offset.html)
- [Same guide, "Configure the port offset" - the `system port-offset` command and the two
 worked examples](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/firewall-ports-for-deployments/configure-the-port-offset.html)
- [Same guide, "Effects of port hopping" - control connections and BFD restarting when a
 controller recovers](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/firewall-ports-for-deployments/effects-of-port-hopping.html)
- [Same guide, "Ports used by Cisco vEdge Devices" - the five base ports to open on a
 firewall, and the public port column](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/firewall-ports-for-deployments/ports-used-by-edge-devices.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference, tunnel interface commands -
 `hello-interval`, `hello-tolerance`, `max-control-connections` and their defaults](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-sdwan-tunnel-interface-cmds.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference, system commands - `port-hop`
 and `port-offset`](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-system-commands.html)
