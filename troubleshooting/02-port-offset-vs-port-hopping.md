# Troubleshooting 2: Port offset and port hopping are not the same thing

**Source for this note:** Cisco documentation, plus one session in the DevNet on-demand
Catalyst SD-WAN 20.18 sandbox.


## The short version

Both of these change the UDP port a WAN Edge uses, both are built around the number 12346,
and both show up in the same places in the output. They are still two different mechanisms
with two different scopes, and reading one as the other sends you looking at the wrong
device.

The difference in one line: the port offset is one number for the whole box, the hop is a
step to the next port for a single TLOC. I had them backwards at first, and what sorted it
out was arithmetic on the ports I could see rather than any command.

## The two mechanisms side by side

| | Port offset | Port hopping |
| --- | --- | --- |
| Scope | the whole device, one value | a single TLOC, or the whole device if you disable it |
| What it does | adds 0 to 19 to the base port | steps to the next base port after a failed attempt |
| Values | 0 through 19, default 0 | 12346, 12366, 12386, 12406, 12426, then back to 12346 |
| Command | `system port-offset number` | on by default, `no port-hop` turns it off |
| Why it exists | several edges behind one NAT public IP, so the NAT can tell them apart | keep trying until a control connection comes up when a port is blocked |

## Port hopping

Port hopping is a connection establishment process. The device tries the base port, and if
the attempt does not succeed it increments the port and tries again, rotating through five
base ports with longer waits each time.

The five are 12346, 12366, 12386, 12406 and 12426, and the step between them is 20. The
waits are about 1 minute before the first hop, then about 2 minutes, then about 5, then
about 6, and after the fifth port the cycle returns to 12346.

![port hopping from 12346 to 12426 in one, two, five and six minute steps](../diagrams/ts02-port-hopping.png)

[Open the Excalidraw source](../diagrams/ts02-port-hopping.excalidraw)

Who hops matters. WAN Edge devices hop when they are establishing connections to the
Validator, Manager and Controllers. Controllers and Manager are normally behind a NAT that
behaves, so they generally do not hop. A Validator never hops: it always answers on 12346.

Port hopping can be turned off per TLOC or for the whole device with `no port-hop`. Two
things to know before you rely on that. First, some events still cause a hop even with it
off, including a change of system IP or a color change while a TLOC is being added. Second,
from 17.9.x a TLOC that has a control connection but no BFD session hops about every two
minutes, which shows up as control connection flaps at a two minute interval and is
expected behavior rather than a fault.

## Port offset

The port offset is a single value on the device. It is configured as `system port-offset
number`, takes 0 through 19, and defaults to 0. It is added to the base port, so a device
with offset 1 uses 12347 as its first port.

Its purpose is narrow and worth stating plainly: several edges behind one NAT device, each
needing a different port so the NAT can identify which device a session belongs to. Cisco's
example is two devices behind the same full-cone NAT, one left at 0 and the other set to 1.

![two edges with different port offsets behind one public IP](../diagrams/ts02-port-offset.png)

[Open the Excalidraw source](../diagrams/ts02-port-offset.excalidraw)

The offset applies to the whole hop sequence, not just the first port. With offset 2 the
device tries 12348, 12368, 12388, 12408 and 12428. The step stays 20, so the five ports
never overlap with those of a device using a different offset. That is the whole design:
offsets are spaced by one, hops are spaced by twenty.

## Telling them apart from the port number alone

This is the part that fixed my own confusion, and it needs no extra command.

An offset cannot produce a **first** port above 12365. The offset tops out at 19 and the
base port is 12346, so the first port a device tries is always between 12346 and 12365. That
holds for the first port only, because the offset shifts every port in the hop sequence: a
device with offset 5 tries 12351, 12371, 12391, 12411 and 12431. A first port of 12366 or
above is a hop port, because 12366 is exactly one hop step above the base.

Then the scope settles the rest. An offset is one value per device, so it cannot make two
TLOCs on the same box use different ports.

A lab example makes that concrete. One edge carried two TLOCs for the same system IP, both
with ipsec encapsulation, one on the internet subnet and one on the mpls subnet. The mpls
TLOC reported a public port and a private port of 12346. The biz-internet TLOC on the same
box reported 12366. Same device, two TLOCs, a difference of exactly one hop step: that is
hopping. No port offset can produce it, because there is only one offset on the device and
it would have moved both TLOCs together.

The rest of that TLOC's detail told the same story. The status field showed C, I and R with
bfd-status up, and loss-reason, lost-to-peer and lost-to-path-id were all reported as not
set. Nothing was lossy and nothing was down at the edge. The port had simply moved one hop
along, and reading that as an offset would have sent me looking for a `port-offset` command
that was never there.

![TLOC detail for the mpls TLOC with public and private port 12346](images/tloc-detail-mpls-12346.jpg)

*What to look at: public-port and private-port, both 12346, on the mpls TLOC. No offset and
no hop: this is the base port on a device with the default port offset of 0.*

![TLOC detail for the biz-internet TLOC on the same edge with port 12366](images/tloc-detail-biz-internet-12366.jpg)

*What to look at: public-port and private-port, both 12366, on the biz-internet TLOC of the
same device. Same box, one hop step up. An offset of 20 does not exist, so this cannot be an
offset.*

The reverse case is just as useful. Two different devices showing 12346 and 12347 are
almost certainly offsets of 0 and 1, because a hop would have moved the second one to
12366, not to 12347.

| What you see | What it is |
| --- | --- |
| one device, one port between 12346 and 12365 | the base port plus that device's offset |
| one device, two TLOCs on 12346 and 12366 | hopping on one TLOC |
| two devices on 12346 and 12347 | offsets 0 and 1 |
| a first port of 12366 or above | a hop port, since an offset can only reach 12365 on the first try |

## Where to look

`show sdwan control local-properties` is the one I use. It prints a row per transport
interface with the public IPv4 address and public port next to the private IPv4 address and
private port, along with the color, the state and the NAT type. If there is no NAT in the
path, the private and public ports are the same. With a NAT, the public port is the one the
NAT is using, and it is also the port BFD uses.

`show sdwan omp tlocs` shows the TLOC routes learned over OMP with their public and private
endpoint attributes, which is the view of the same thing from the far side: what the peer
was told to send to.

Two smaller ones are worth keeping in mind. `show sdwan control connections` shows the
public port in use for each control connection, which is where a hop becomes visible as a
different port than the one you expected. And `clear sdwan control port-index` resets a
hopped TLOC back to its base port, which is useful before a reboot so the device comes back
on the port you have opened in the firewall. It resets control connections and BFD sessions
when you run it.

## What breaks when you mix them up

The case that costs time is a site behind symmetric NAT peering with a site whose TLOC
extension sits behind NAT overload. The BFD hellos arrive from a port the far side has no
session for and get dropped, so the tunnels never come up even though the control
connections are fine.

Cisco's fix for that case uses both mechanisms deliberately: disable port hopping on that
color or system-wide with `no port-hop`, then add a port offset so the two devices behind
the shared NAT do not land on the same source port. The static NAT document walks through
it and finishes by checking that the device is actually on the base port after the change.

That is the practical reason to keep the two straight. One of them is about which device a
port belongs to, and the other is about retrying until something answers. Turning off the
wrong one leaves the collision in place.


## Sources

Cisco, read 16 December 2026:

- [Cisco Catalyst SD-WAN Onboarding Guide, Release 26.x and Later, "Port hopping" - the five
 base ports, the wait times, who hops and who does not, `no port-hop`, the external
 triggers that still cause a hop, and the 17.9.x two minute behavior](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/firewall-ports-for-deployments/port-hopping.html)
- [Same guide, "Port offset" - multiple devices behind one NAT, the 0 to 19 range, the
 default of 0, and the RFC 7857 duplicate public endpoint problem](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/firewall-ports-for-deployments/port-offset.html)
- [Same guide, "Configure the port offset" - `system port-offset`, and the worked example
 where a device with offset 1 starts on 12347 and hops by 20 from there](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/firewall-ports-for-deployments/configure-the-port-offset.html)
- [Same guide, "Ports used by Cisco vEdge Devices" - the base port plus the four hop ports,
 the note that the offset shifts all five, and the private and public port columns in
 `show control local-properties`](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/firewall-ports-for-deployments/ports-used-by-edge-devices.html)
- [Same guide, "Effects of port hopping" - control connections and BFD sessions restarting
 when a controller recovers](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/firewall-ports-for-deployments/effects-of-port-hopping.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference, Troubleshooting Commands -
 `show sdwan omp tlocs` and `clear sdwan control port-index` with their descriptions](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-troubleshooting-commands.html)
- [Cisco support document, "Configure Static NAT for TLOC Extension for Interoperability with
 Symmetric NAT" - the symmetric NAT case, disabling port hopping, adding a port offset, and
 checking the base port afterwards](https://www.cisco.com/c/en/us/support/docs/routers/xe-sd-wan-routers/222973-configure-static-nat-for-tloc-extension.html)
- [Cisco support document, "Troubleshoot SD-WAN Hub Tunnels with Symmetric NAT" - a
 `show sdwan control local-properties` sample with the public and private port columns, and
 the NAT type letters](https://www.cisco.com/c/en/us/support/docs/routers/xe-sd-wan-routers/226660-troubleshoot-sd-wan-hub-tunnels-with.html)
