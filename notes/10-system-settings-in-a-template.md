# Topic 10: System settings in a template: system IP, site ID, org name, ports

**Source for this note:** Cisco documentation.

## The short version

The system settings are the handful of values that decide where a device sits in the
overlay before any interface or VPN matters. In a template they are the first thing filled
in, and they are also the first thing to check when a device joins the fabric but behaves
like a stranger.

- **System IP** is the device's fixed location in the overlay. It works like a router ID and
  is independent of every interface address.
- **Site ID** says which site the device belongs to. Redundant devices at one site share it.
- **Domain ID** and **site ID** are both required on every device except the Validator.
- **Organization name** is not a device setting at all. It is a Manager setting that gets
  appended to the templates.
- **Ports** in the system settings are port hopping and the port offset, not the interface
  ports.

## What the system settings are for

Cisco's framing is that all devices have basic system-wide properties that the software uses
to build a view of the network topology. That is the whole purpose: these values are not
there to forward traffic, they are there so the overlay can describe itself.

The system IP is described as a fixed location in the overlay that functions the same way as
a router ID, independent of any interface address, and it is one of the components of a
TLOC. That page says four components; the TLOC page names three, the system IP, the color and
the encapsulation, and those are the three the identity note works with. The other host properties are the Validator's address or DNS name, and the domain
identifier and site identifier, which are required on all devices except the Validator.

That last part is worth pausing on. The Validator is the device that decides who gets in, so
it does not carry a domain or site ID of its own the way an edge does. Everything that joins
the fabric does.

## System IP

In a template, the system IP is a variable, not a constant. In the classic model it is a
device-specific variable inside the system feature template, filled in when the device
template is attached. In the configuration group model it is set at association: from
17.11.1a the Associate Devices page lets system IP and site ID be set there while deploying.

The rules for the value itself are in the identity note: a /32 IPv4 address that is unique in
the overlay, not in the 0.0.0.0/8, 127.0.0.0/8, 224.0.0.0/4 or 240.0.0.0/4 ranges, and not
used by another interface in VPN 0. What the template adds is the placement: it is the one
setting that has to be right per device before the device can be identified at all.

## Site ID

The site ID is the second per-device value, and the difference from the system IP is that it
is deliberately shared. Two edges at one branch are two system IPs and one site ID, which is
how the fabric and the policy system treat them as one location.

Range 0 to 4294967295, default 101. Like the system IP, it is a device variable in the
classic model and set at association in the configuration group model.

## Organization name

This one is different from the rest and it caught me out in the reading: the organization
name is not a per-device field in the system template. It is a Manager-level setting, in
Settings, next to the Validator address and the certificate settings, and those values are
appended to the device templates when they are pushed.

Three rules come with it:

- It must be identical to the name configured on the Validator.
- It has to be set before a CSR is generated, because it goes into the CSR.
- Once the control connections are up, the field is no longer editable.

That is why a wrong organization name shows up as a certificate or control connection
problem rather than as a bad template field.

## The ports in the system settings

The word "ports" in the system section means two things, and neither of them is an interface:

- **Port hopping**, enabled by default. When a device is behind NAT, it rotates through a
  pool of preselected OMP port numbers, the base ports, to establish DTLS connections when
  an attempt fails. The default base ports are 12346, 12366, 12386, 12406 and 12426.
- **Port offset**, values 0 through 19. It shifts the base port, and it exists for the case
  of several devices behind one NAT device, so that each one uses a unique base port.

The destination ports for the control connections themselves are in the control connections
note; this setting only decides whether the source side hops, and from which base.

Two more settings in the same advanced block are worth knowing because they show up in
troubleshooting:

- **Control session PPS**, default 300, polices the rate of DTLS control traffic.
- **On demand tunnel**, off unless enabled, with an idle timeout that defaults to 10 minutes.

## The rest of the system template

The fields around those four, from the same reference:

| Setting | Range or default |
| --- | --- |
| Overlay ID | 0 to 4294967295, default 1 |
| Max OMP sessions | 1 through 100 |
| Affinity group number | 1 through 63, used with Multi-Region Fabric |
| Time zone, location, description, device groups | free text, per device |
| GPS latitude and longitude | decimal degrees, optional |
| Track transport | enabled by default, watches the DTLS connection to the Validator |
| Track default gateway | enabled by default, checks next hop reachability for static routes |

The console baud rate is the one field where the pages disagree: the configuration groups
reference gives 9600 as the default, and the systems and interfaces guide gives 115200 for
the same field. Both list the same values (1200 to 115200). I would read the value off the
device rather than assume either default.

## Where these live in each model

- **Device template, classic model:** the system feature template holds the system IP and
  site ID as device-specific variables, the time zone, GPS, the tracking options and the port
  hopping block. The organization name and the Validator address come from Manager settings
  and are appended at push time.
- **Configuration group:** the System profile holds the same feature set, and the system IP
  and site ID move to the Associate Devices step. That split is the one real difference
  between the two models for this topic, and it is easy to miss when reading a group and
  wondering where the system IP went.

## What I would check

- `show sdwan running-config system` on the device: the system IP, site ID, domain ID and
  console baud rate as the device actually has them, not as the template intended them.
- `show sdwan control local-properties`: the system IP, site ID, organization name and
  certificate fields in one output, which is the fastest way to see a mismatch with the
  Validator.
- `show sdwan omp summary` for the site ID and overlay ID the device is advertising.

## What I took from it

- The system IP and site ID are identity, not configuration. They belong in a template only
  because templates are how a device gets its identity in this product.
- The organization name sits at a different level from the rest. It is a fabric-wide value
  that gets pushed down, not a per-device variable, and that is why a mismatch shows up as a
  certificate failure.
- Port hopping and port offset in the system settings are about getting through NAT, and they
  are per device. The interface and TLOC settings in the next topic are about which transport
  the device uses.
- Two Cisco pages giving different defaults for the same field is a reminder to read the
  value off the device when the answer matters.

## Sources

Cisco, read 22 December 2026:

- [Cisco Catalyst SD-WAN Systems and Interfaces Guide, Release 20.x, "Cisco Catalyst SD-WAN
 Basic System Overview" - the host properties, the system IP as a fixed location and router
 ID and one of the TLOC components, the domain and site identifiers required on all devices
 except the Validator, and the organization name rules](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/system-interface/vedge-20-x/systems-interfaces-book/systems-interfaces.html)
- [Cisco Catalyst SD-WAN Configuration Groups Reference Guide, "System Profile" - the Basic,
 Controller Settings and Advanced tables, port hopping with the five base ports, the port
 offset range, control session PPS and the console baud rate default](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/config-groups/configuration-group-guide/m-system-profile-config-group.html)
- [Cisco Catalyst SD-WAN Configuration Groups Reference Guide, "Introduction" - the device
 variables option from 17.11.1a, where system IP and site ID are set from the Associate
 Devices page](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/config-groups/configuration-group-guide/introduction.html)
