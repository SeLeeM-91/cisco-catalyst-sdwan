# Troubleshooting 4: A color change moves the BFD count, allow-service does not

**Source for this note:** Cisco documentation, plus the DevNet on-demand Catalyst SD-WAN
20.18 sandbox.


## The short version

Two changes on Edge1, both aimed at the same column, and only one of them did anything.

The first was `no allow-service bfd` on the biz-internet tunnel. Nothing moved anywhere:
6 of 6 on all four edges, every row green, before and after.

The second was changing that interface's color to custom1. The TLOC stayed up and the TLOC
column still read 2/2, but no other site had a custom1 TLOC, so nothing paired with it. The
BFD count fell from 6 to 3 on Edge1 and from 6 to 5 on the other three sites, and every row
stayed green.

The second one is the lesson. A color is part of the TLOC's identity, not a label on the
interface, and a color that no other site shares leaves the TLOC up with nothing behind it.

## What allow-service does not control

`bfd` is one of the accepted values of allow-service, alongside bgp, dhcp, dns, https,
icmp, netconf, ntp, ospf, sshd and stun, so the command is real and the device accepted it.
I removed it from the biz-internet tunnel and left it out.

Nothing changed. BFD stayed 6 of 6 on Edge1 and on the other three sites, and the device
list stayed fully green.

The reason is what a tunnel interface carries in the first place. It passes DTLS, TLS and
IPsec, and the allow-service entries add other kinds of traffic on top of those. The BFD
sessions counted in that column are carried inside the IPsec tunnels between the edges,
which the tunnel allows anyway, so a service entry for bfd has nothing to do with whether
those sessions exist.

That makes the command useless as a way to disable a session, and useless as a way to test
what a session carries.

The defaults explain why. Cisco's command reference says DHCP, DNS, HTTPS and ICMP are
enabled on a tunnel interface by default, and lists the services that cannot be disallowed
as DHCP, DNS, NTP and STUN. `bfd` is in neither list, so `no allow-service bfd` removed
something that was not on in the first place, and the overlay sessions never depended on it.

What the entry is for is my reading rather than a Cisco sentence: allow-service decides
which services the tunnel interface accepts, and a BFD relationship with a routing neighbor
is the case where that would matter, not the overlay sessions counted on the device list. I
am labelling that as inference because the pages give the defaults and the accepted values
but do not say what the bfd value changes in the overlay case.

![Manager device list with all four edges green at Control 3/3, BFD 6/6 and TLOC 2/2](images/device-list-allow-service-no-change.jpg)

*What to look at: all four rows after `no allow-service bfd`. Control 3/3, BFD 6/6, TLOC
2/2 and a green health marker on every site. The change I made is not visible anywhere on
this screen, which is the finding.*

## Color is part of the TLOC identity

A TLOC is three things: the system IP address, the color, and the encapsulation. The color
identifies the transport tunnel. It is not a name for the interface.

I changed the biz-internet interface on Edge1 to custom1. Edge1 still had two interfaces and
two TLOCs, both up, so the TLOC column read 2/2 as it did before. But a session needs a
remote TLOC of its own color to pair with, and no other site had custom1. Nothing formed
over it.

The counts moved in a way that shows exactly which sessions went:

| Edge | BFD before | BFD after | What the new total counts |
| --- | --- | --- | --- |
| Edge1 | 6/6 | 3/3 | the three mpls TLOCs on the other sites |
| Edge2, Edge3, Edge4 | 6/6 | 5/5 | the four TLOCs among the other three sites, plus Edge1's mpls |

Cisco describes the same arithmetic for the `restrict` option: when a TLOC color is
restricted, tunnel connections form only with remote TLOCs of the same color, and the
session total falls while the up count matches it. Nothing was restricted here. There was
simply no remote custom1 TLOC for the new one to pair with, so the total dropped to the
TLOCs that could still pair.

![Manager device list with Edge1 at BFD 3/3 and the other three sites at BFD 5/5, all green](images/device-list-color-change.jpg)

*What to look at: Edge1 at BFD 3/3 and the other three at 5/5, with TLOC 2/2 and a green
health marker on all four. The totals fell with the sessions, so the up count matches the
expected count and nothing on the row is flagged.*

## Why the screen looks healthy

Every row is green. The totals dropped to the number of TLOCs that could pair, the up count
matches the total, and the health marker has nothing to complain about. Half of Edge1's
paths are gone and the device list reads better than it did in the first case of note 1,
where at least the row was amber.

That is the part worth keeping: the BFD column only says something when the total is
compared with what the site should have. A total that shrank is as much a signal as an up
count that fell.

## The check to run before blaming the path

Note 1's rule was that TLOC state is local and BFD is the end to end test, so TLOC 2/2 with
BFD 3/6 means the far end stopped answering. That reading still holds when the total is the
right size for the fabric, which for four sites with two colors each is six sessions.

What changed is that a BFD column below the expected total now has a second cause. Before
treating it as a path failure:

- `show sdwan bfd sessions` shows the local and remote colors on each row. The sessions
  that exist, and the colors they were built on, separate a missing color from a dead path.
- `show sdwan omp tlocs` shows the local TLOCs with their colors, which is where a changed
  color shows up.
- The total itself. Six sessions for four sites with two colors each. A total of 3 or 5
  means the fabric has fewer pairings than the sites imply, and that is a color question.

Then the path.

## What I took from it

- A service entry on the tunnel is not the control for BFD, so removing one proves nothing
  about a session.
- The color is part of the TLOC identity. Changing it creates a different TLOC that has to
  find peers, and with no peers it stays up and carries nothing.
- A green device list is not the same as a complete one. Compare the totals before trusting
  the up count.


## Sources

Cisco, read 17 December 2026:

- [Cisco Catalyst SD-WAN Network Configuration Guide, Release 26.x and Later, "TLOC" - the
 system IP, color and encapsulation definition, the tunnel interface carrying only DTLS,
 TLS and IPsec with allow-service adding other services on top, and the restrict option
 limiting connections to TLOCs of the same color](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/network/network-configuration-guide/sdwan-tloc/tloc.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference, tunnel interface commands -
 `allow-service` and its values including bfd, and the services enabled by default](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-sdwan-tunnel-interface-cmds.html)
- [Cisco Catalyst SD-WAN Network Monitoring Guide, Release 26.x and Later, "BFD protocol" -
 the advertised TLOC count setting the session total, and the restrict and
 max-control-connections examples where the total falls to match the up count](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/network-monitoring/network-monitoring-guide/monitor-the-network/bfd-protocol-info.html)
- [Cisco Catalyst SD-WAN Routing Configuration Guide, Release 26.x and Later, "BFD protocol
 for Cisco SD-WAN" - BFD running on the IPsec connection independently of the DTLS control
 tunnels](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/routing/routing-configuration-guide/bfd/bi-directional-forwarding-detection-bfd-.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference, Troubleshooting Commands -
 `show sdwan bfd sessions` with its local and remote color columns, and `show sdwan omp
 tlocs`](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-troubleshooting-commands.html)
