# Topic 11: Transport and VPN interface templates: TLOC, color, allow-service

**Source for this note:** Cisco documentation.

## The short version

The system settings in the last note decide who a device is. This topic is about the
interface that connects it to the outside, and there is one thing to understand before any
field makes sense: the transport interface itself is ordinary, and the tunnel interface
underneath it is the TLOC.

- A transport interface is a normal interface in VPN 0. The template adds one block to it,
  the tunnel interface, and that block is where the overlay identity of the link is set.
- A TLOC has three parts: system IP, color, encapsulation. The system IP comes from the
  system settings, the other two come from the tunnel interface.
- **Color** names the type of transport. It changes nothing about how the link forwards, but
  it decides which other TLOCs this one builds sessions with and which policies match it.
- **allow-service** is the short list of services allowed to arrive over the tunnel. Without
  it the tunnel carries only the overlay protocols.
- **Encapsulation** is GRE or IPsec, and configuring both on one tunnel produces two TLOCs.

## What the transport template is actually configuring

In VPN 0 the interface form looks the same as a service-side interface: interface name,
shutdown, a static address or DHCP, NAT, ACLs, shaping, MTU. Two things are different. It
is in the transport VPN, and it has a tunnel interface enabled under it.

Cisco's interface procedure for the configuration group model carries one instruction worth
repeating here because it is easy to skip: configure all of the router's interfaces, even
the ones not in use, so they exist in shutdown with all their default values configured.
The template describes the whole box, not just the WAN port.

The TLOC page gives the limit on how many of these a device can have: one tunnel interface
on a Controller or a Manager, and up to eight tunnel interfaces on an IOS XE device. Eight
is the ceiling for the platform, not a recommendation, and every one of them is a separate
TLOC with its own sessions.

## The three parts of a TLOC, and where each one is set

| Part | Where it is set | What it decides |
| --- | --- | --- |
| System IP | System settings, per device | The device's fixed location in the overlay |
| Color | Tunnel interface | The type of transport, and which TLOCs pair with it |
| Encapsulation | Tunnel interface, GRE or IPsec | How the overlay packet is carried, and the tunnel MTU |

![where the three parts of a TLOC are set: the system IP comes from the system settings, the color and the encapsulation come from the tunnel interface under the transport ethernet interface](../diagrams/11-tloc-parts.png)

[Open the Excalidraw source](../diagrams/11-tloc-parts.excalidraw)

That split explains the shape of a device with two WAN links: one system IP, two colors, two
TLOCs. The same device appears twice in the fabric, once per transport, and the only fields
that differ between the two are the ones in the tunnel block.

The command reference gives the default for the third part: encapsulation is not configured
on the tunnel interface unless you configure it. The color has a default of its own,
`default`, which is covered below.

## Color

The values, from the IOS XE command reference: 3g, biz-internet, blue, bronze, custom1,
custom2, custom3, default, gold, green, lte, metro-ethernet, mpls, private1 through
private6, public-internet, red, silver.

Three rules come with the list:

- **`default`** is what a tunnel gets when no color is set, and on an IOS XE device only one
  tunnel interface can have the color `default`.
- **Private colors** are metro-ethernet, mpls and private1 through private6. They use
  private addresses to reach the remote device inside a private network, and Cisco allows
  them in a public network as long as there is no NAT device between the two ends.
- **`restrict`** limits the TLOC to BFD sessions with remote TLOCs of the same color. Without
  it a TLOC will pair with any remote TLOC regardless of color.

Because a TLOC is the three parts together, two transports on one device have to differ in
color or in encapsulation to be two separate TLOCs rather than one advertised twice. The
only case Cisco states as a hard rule is the single `default` tunnel.

The color is also the field the policy side reads. The same names appear in TLOC lists and
in the color list a centralized policy matches on, so a color chosen for a link here is
reused there. A typo in this field is not a syntax error. It creates a path that no policy
and no other site shares, which is what the troubleshooting note on a color change describes.

## allow-service

A tunnel interface does not carry everything. Cisco's TLOC page puts it plainly: a tunnel
allows only DTLS, TLS and, on IOS XE, IPsec traffic through it. Anything else has to be
allowed one service at a time.

From the IOS XE command reference:

- **Values:** all, bfd, bgp, dhcp, dns, https, icmp, netconf, ntp, ospf, sshd, stun.
- **Enabled by default:** DHCP for IPv4 and IPv6, DNS, HTTPS and ICMP.
- **Cannot be disallowed:** DHCP, DNS, NTP and STUN.
- **`allow-service all`** overrides every individual allow or disallow line.
- **NTP** allowed on the tunnel needs an NTP server configured with `system ntp`.

The TLOC page adds a sentence that reads backwards at first: services affect only physical
interfaces. As I read it, the list is configured on the tunnel interface but applied on the
physical interface underneath, so it filters what arrives on the WAN port rather than what
crosses the overlay.

Two of these services are worth a line of their own:

- **BFD** in this list does not control the BFD sessions that build the overlay. Those follow
  the TLOCs. When I removed bfd from allow-service on a link the session count did not move,
  which is what the troubleshooting note on that change records.
- **STUN** lets the device ask a STUN server for the public address and port it is seen as,
  which is how it works out that it is behind NAT and what kind. `vbond-as-stun-server` is
  the alternative that asks the Validator instead. A tunnel used only for STUN carries no
  control traffic, so Cisco's page requires at least one more tunnel interface for control.

The form and the command reference do not list the same names. The Allow Service field in
the configuration group and feature template forms offers All, BGP, DHCP, NTP, SSH, DNS,
ICMP, HTTPS, OSPF, STUN, SNMP, NETCONF and BFD. The command reference enumerates sshd where
the form says SSH, and leaves SNMP out of its list even though its own example uses
`no allow-service snmp`. I would trust the form for the full set, the command reference for
the spelling, and the device's running configuration for what is actually there.

## Encapsulation

- **Values:** gre or ipsec.
- **Weight:** 1 through 255, default 1. A higher weight sends proportionally more traffic to
  the tunnel when several TLOCs share the same preference.
- **Preference:** 0 through 4294967295, default 0 in the form. A higher value is preferred.
- **Tunnel MTU:** the default IP MTU is 1468 for GRE and 1442 for IPsec, because IPsec adds
  more overhead.
- **Both on one tunnel:** Cisco creates two TLOCs for the interface, with the same IP address
  and the same color, differing only in encapsulation.

One gap I did not close: the 17.x feature template page for the VPN Ethernet interface lists
Color and Allow Service in its tunnel section but no Encapsulation field, while the
configuration group form and the CLI both take gre or ipsec. I have not confirmed how GRE is
set from a classic device template on IOS XE, so I would look at the form on the Manager
version in use before planning it that way.

## The rest of the tunnel block

| Setting | Range or default |
| --- | --- |
| Restrict | BFD only with remote TLOCs of the same color |
| Groups | 1 through 4294967295 |
| Border | Sets the TLOC as a border TLOC |
| Maximum control connections | 0 through 100, default 2; 0 means the tunnel builds none |
| Validator as STUN server | Asks the Validator for the public address instead of a STUN server |
| Exclude controller group list | 1 through 100, controller groups this tunnel may not connect to |
| Manager connection preference | 0 through 8, default 5 |
| Full port hop | From 17.18.1a, default disabled |
| Port hop | Default enabled, deprecated in favor of full port hop from 17.18.1a |
| Low-bandwidth link | Marks the tunnel as a low-bandwidth link |
| Tunnel TCP MSS | 500 through 1460 in the configuration group form, 552 through 1460 in the 17.x feature template |
| Carrier | carrier1 through carrier8, default `default` |
| NAT refresh interval | 1 through 60 seconds, default 5 |
| Hello interval | 100 through 10000 milliseconds, default 1000 |
| Hello tolerance | 12 through 60 seconds, default 12 |

The TCP MSS range is one more field where two Cisco pages disagree for the same setting.
Both agree that leaving it empty lets the MSS follow the tunnel MTU, which is the safer
default, so the range only matters once you decide to set it by hand.

## Where these live in each model

- **Configuration group:** Configuration > Configuration Groups, in the Transport and
  Management profile. The Transport VPN feature holds the interface, and the Ethernet
  Interface feature inside it has one Tunnel block with the color, restrict, maximum control
  connections, allow service and encapsulation fields together.
- **Classic device template:** Configuration > Templates > Device Templates > Create
  Template > From Feature Template, pick the device model, then under Transport and
  Management VPN and Additional VPN 0 Templates choose Cisco VPN Interface Ethernet and
  Create Template. The tunnel section holds Tunnel Interface, Color and Allow Service, and
  Carrier, NAT refresh interval, Hello interval and Hello tolerance sit behind Advanced
  Options.
- **CLI on IOS XE:** under `sdwan`, then `interface GigabitEthernet1`, then
  `tunnel-interface`, with `color`, `allow-service`, `encapsulation` and the rest as
  sub-commands in that mode.

## What I would check

- `show sdwan running-config sdwan` for the interface and its `tunnel-interface` block: the
  color, every allow-service line and the encapsulation as the device actually has them.
- `show sdwan control local-properties` for the device's own view of its TLOC, including the
  color, the encapsulation, the private and public address and port, and the maximum control
  connections.
- `show sdwan omp tlocs` for every TLOC the device learned, with the color and encapsulation
  on each line, which is the fastest way to see which colors exist in the fabric.
- `show sdwan bfd sessions` for one line per TLOC pair with the color column, and the count
  that changes when a color appears or disappears.

## What I took from it

- The transport template looks thin because most of what makes the link a transport lives in
  the tunnel block underneath it. The interface forwards, the tunnel identifies.
- Color is the only field in this topic that is a design decision rather than a fact about the
  link. Everything else can be read off the device afterwards. The color has to be chosen and
  then used the same way in policy, and nothing will complain if it is wrong.
- allow-service is not a data-plane filter. The overlay protocols cross the tunnel either
  way, and this list only decides which management and routing services may reach the device
  over that tunnel.
- Two fields in this topic are documented differently in two places, the allow-service names
  and the TCP MSS range. The device's own configuration is the tiebreaker both times.

## Sources

Cisco, read 23 December 2026:

- [Cisco Catalyst SD-WAN Network Configuration Guide, Releases 26.x and Later, "TLOC" - the
 three components, one tunnel interface on a Controller or Manager and up to eight on an IOS
 XE device, the restrict option, the tunnel carrying only DTLS, TLS and IPsec, services
 affecting physical interfaces, and the STUN server behavior](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/network/network-configuration-guide/sdwan-tloc/tloc.html)
- [Cisco Catalyst SD-WAN Interfaces Configuration Guide, Release 26.x and Later, "Configure
 VPN ethernet interface" - the configuration group procedure, the instruction to configure
 every interface, and the tunnel field table with color, restrict, maximum control
 connections, allow service and encapsulation](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/interfaces/interfaces-configuration-guide/vpn-ethernet-intface/configure-vpn-ethernet-interface.html)
- [Cisco Catalyst SD-WAN Systems and Interfaces Configuration Guide, Cisco IOS XE Catalyst
 SD-WAN Release 17.x, "VPN Ethernet Interface" - the feature template path through Device
 Templates and Additional VPN 0 Templates, its tunnel section, and the advanced options for
 carrier, NAT refresh interval, hello interval and hello tolerance](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/17-x/systems-interfaces/systems-interfaces-guide-17-x/vpn-ethernet-interface.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference Guide, "SD-WAN Tunnel Interface
 Commands" - allow-service syntax, the default and cannot-be-disallowed services, the color
 values and the private colors, and encapsulation with weight and default MTUs](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-sdwan-tunnel-interface-cmds.html)
- [Cisco Catalyst SD-WAN Configuration Groups Reference Guide, "Transport and Management" -
 the Transport VPN and Ethernet Interface features and the tunnel table with the allow
 service list, encapsulation, preference and weight](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/config-groups/configuration-group-guide/m-transport-management-profile-config-group.html)
