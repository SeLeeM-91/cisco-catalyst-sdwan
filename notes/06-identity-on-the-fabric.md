# Topic 6: Identity on the fabric: system IP, site ID, organization name, domain ID, colors

**Source for this note:** Cisco documentation.


## The short version

Five settings decide who a device is and where it belongs, and they are easy to mix up
because they all live in the same place on the device:

- System IP address: the device's own identity on the overlay.
- Site ID: which site the device is part of.
- Organization name: which fabric the device belongs to at all.
- Domain ID: which controllers serve that fabric.
- Color: which transport a given path is on.

The first two are about the device's place inside a fabric. The organization name and the
domain ID are about getting into the fabric in the first place: get either wrong and the
control connections never form. The color is not about the device at all, it is part of the
identity of each transport, and it decides which other transports a session can pair with.

## System IP address

The system IP is a persistent address that identifies the device on the overlay. Cisco's
glossary calls it a router ID for the overlay: it is independent of the interface addresses,
so an interface can be readdressed without changing who the device is, and it does not need
to be a routable address.

The constraints are specific, from the command reference:

- It is an IPv4 address in dotted notation, with the /32 implied.
- It can be any IPv4 address except 0.0.0.0/8, 127.0.0.0/8, 224.0.0.0/4, 240.0.0.0/4 and
  later.
- Each device in the overlay must have a unique one.
- The same address cannot be used for another interface in VPN 0.
- The device uses it internally as the loopback address in the transport VPN.
- It is used as the router ID for BGP and OSPF, unless a different router ID is configured,
  in which case that one wins.

On the IOS XE edge it is set in the system block:

```
Router(config)# system
Router(config-system)# system-ip 172.16.255.11
```

Why it matters more than a hostname: the system IP is one of the three parts of every TLOC
(system IP, color, encapsulation), so it appears in every BFD session, every OMP route next
hop and every row on the Manager device list. Manager also uses it to identify the device
for configuration download. Change it and the device is a different device as far as the
overlay is concerned, which is the re-registration case from the first troubleshooting note.

## Site ID

A site ID is an integer that identifies a site in the overlay. Redundant edge devices at the
same site share it, which is how the fabric and the policy system treat two boxes as one
location.

- Range: 0 to 4294967295, default 101.
- The same value on every router that sits at that site.
- Set in the system block:

```
Router(config)# system
Router(config-system)# site-id 50
```

The site ID travels with the routes: every OMP route carries the site ID of the site it came
from, and topology and policy work in terms of sites, not devices. Two devices at one branch
with different site IDs are two locations to the controller, whatever the rack says.

## Organization name

The organization name is the fabric's name. It is part of the trust and authentication
context, it is case sensitive, and it must be identical everywhere:

- On every device in the overlay.
- On the Validator.
- In the certificates that the devices hold.

A mismatch stops control connections from forming, which makes it one of the first things to
check when an edge will not join.

In Manager it is set before the CSR is generated, because the name goes into the CSR:
Administration > Settings > Organization Name, entered twice and saved. It must be identical
to the name configured on the Validator, and once the control connections are up the field is
no longer editable.

On the device it is in the system block:

```
Router(config)# system
Router(config-system)# organization-name MyFabric
```

From Manager release 20.15.1 the length is limited to between 1 and 128 characters.

## Domain ID

The domain ID is an integer that identifies the SD-WAN domain: the logical scope in which
edges and controllers exchange control information. A device forms controller relationships
within its domain, and the Validator itself is not a domain member.

On the controller it is set in its system block:

```
vSmart# config
vSmart(config)# system
vSmart(config-system)# domain-id 1
```

Where the organization name is the fabric's name, the domain ID is the fabric's number: the
name has to match the certificates, the number has to match the controllers the device is
expected to talk to. A device configured for one domain will not build relationships with
controllers in another, however correct everything else is.

## Color

A color is a software construct that identifies the transport tunnel. It is the second part
of the TLOC, and it is the part people change when they are reorganizing transports.

The documented values are 3g, biz-internet, blue, bronze, custom1, custom2, custom3, default,
gold, green, lte, metro-ethernet, mpls, private1 through private6, public-internet, red and
silver. Two rules from the command reference are worth keeping:

- metro-ethernet, mpls and private1 through private6 are private colors. They use private
  addresses to reach the far side in a private network, and can be used on a public network
  only if there is no NAT device between the two ends.
- On an IOS XE device only one tunnel interface can carry the color default.

It is set on the tunnel interface:

```
interface GigabitEthernet2
 tunnel-interface
  color mpls
```

The color is not decoration. It decides which remote TLOCs a session can pair with, which is
the whole subject of the fourth troubleshooting note: a TLOC whose color no other site has
stays up with nothing behind it.

## How the five fit together

| Setting | The question it answers | Where it lives | What goes wrong when it does not match |
| --- | --- | --- | --- |
| System IP | which device is this | system block, one per device | a duplicate breaks the overlay identity, and a change re-registers the device |
| Site ID | which site is this part of | system block, one value per site | one site turns into two in topology and policy |
| Organization name | which fabric is this | system block, plus the certificates | control connections never form |
| Domain ID | which controllers serve it | system block, matched by the devices | the device builds no controller relationships |
| Color | which transport is this path | the tunnel interface | the TLOC has no peer of its color and carries no sessions |

## Where to check them

- `show sdwan running-config` on the edge, for the system block and the tunnel interface
  colors in one place.
- `show sdwan control connections`, where the peer's system IP is on every row, which is the
  quickest way to see which device a session is really with.
- `show sdwan omp tlocs` and `show sdwan bfd sessions`, where the colors of the local and
  remote TLOCs appear together.
- In Manager, the device list carries the system IP per row, and the certificates page is
  where an organization name mismatch shows up first.

## What I took from it

- The system IP is the identity that matters. A hostname is for people, the system IP is what
  every TLOC, session and route carries.
- The site ID is a policy and topology idea, not an addressing one, and it is shared by every
  device at the site.
- The organization name and the domain ID are both "join the fabric" settings, and both fail
  in the same place: the control connection never comes up.
- A color is part of a TLOC, so changing one is not renaming a link, it is creating a
  different path that has to find peers.


## Sources

Cisco documentation, December 2026:

- [Cisco Catalyst SD-WAN Terminology - the definitions of system IP address, site ID,
 organization name, domain ID and TLOC color](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/terminology/sd-wan-terminologies.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference, System Commands - `system-ip`,
 `site-id` and `organization-name` in system configuration mode, with the address rules,
 ranges, defaults and the organization name length limit](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-system-commands.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference, tunnel interface commands - the
 `color` command, the full list of values, the private colors and the single default
 interface rule](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-sdwan-tunnel-interface-cmds.html)
- [Cisco Catalyst SD-WAN Onboarding Guide, Release 26.x and Later, "Configure the
 organization name" - the Manager menu path, the match with the Validator, the CSR and the
 field becoming read-only](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/first-time-settings/configure-organization-name.html)
- [Same guide, "Configure the Cisco Catalyst SD-WAN Controller" - the system IP, site ID and
 `domain-id` steps in the controller's system block](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/onboarding-sdwan-controller/configure-controller.html)
- [Cisco Catalyst SD-WAN Network Configuration Guide, Release 26.x and Later, "TLOC" - the
 system IP, color and encapsulation definition, and the same-color rule for restricted
 TLOCs](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/network/network-configuration-guide/sdwan-tloc/tloc.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference, Troubleshooting Commands -
 `show sdwan running-config`, `show sdwan control connections`, `show sdwan omp tlocs` and
 `show sdwan bfd sessions`](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-troubleshooting-commands.html)
