# Topic 15: Bootstrap files and Plug and Play onboarding

**Source for this note:** Cisco documentation.

## The short version

A WAN edge leaves the factory with an image and a certificate, and nothing else. It has no
organization name and no idea where the Validator is, and without those two facts it cannot
join anything. Onboarding is the process of getting those facts onto the device.

- Three routes do it: Plug and Play through the Cisco PnP portal, a bootstrap file that
  Manager generates and the device reads from bootflash or USB, and manual day-0 CLI.
- A bootstrap file carries the organization name, the WAN interface to bring up, the
  Validator address, and a Manager-signed certificate. It does not carry the system IP or the
  site ID.
- The generic bootstrap file leaves out the device-specific identifiers, so one file works on
  many devices.
- The file name and its location decide whether the device reads it at all: `ciscosdwan.cfg`
  for hardware, `ciscosdwan_cloud_init.cfg` for the virtual platforms and OTP devices, and
  bootflash beats USB when both hold a copy.
- Bootstrap gets the device as far as an **unclaimed** entry in Manager. The system IP and
  site ID arrive afterwards, from the configuration group or template that gets attached.

## What a device has before it is onboarded

Every WAN edge ships with a serial number and a chassis number. The serial number is 40 bytes
and lives in the certificate, which on the hardware sits in the trusted board ID chip. The
chassis number exists only on WAN edge routers and maps one to one to the serial.

The Validator and the Controller use those two numbers to decide whether a device that turns
up asking to join is allowed to. Both sides learn them ahead of time:

- Controllers' serial numbers reach the Validator when Manager creates their CSR and installs
  the signed certificate, and the Validator pushes them to the Controllers.
- WAN edge serial and chassis numbers come from the authorized serial number file, which is
  uploaded to the Validators and the Controllers.

All of it hinges on the organization name matching, which is why it is case-sensitive and
why it appears in the device configuration file and in the certificate.

## The three onboarding paths

| Path | What it needs before the device arrives | What the device reads | When it fits |
| --- | --- | --- | --- |
| Plug and Play | Order placed in Commerce with Smart Account and virtual account, device registered in the PnP portal with a Validator controller profile | Nothing on the device; it finds the PnP server and is redirected | Factory-fresh hardware with a working WAN link and internet reachability |
| Bootstrap file | Manager reachable and configured, organization name and Validator IP set | A configuration file on bootflash or USB | No path to the PnP server, or the device has to be built on site |
| Manual CLI | Nothing beyond the device | Typed commands on the console | One or two devices, or a lab |

The three converge at the same place: the device talks to the Validator, authenticates with
its certificate, and shows up in Manager as a device waiting to be claimed.

![the three onboarding paths converging on the Validator, and the claim and template step that follows](../diagrams/15-onboarding-paths.png)

[Open the Excalidraw source](../diagrams/15-onboarding-paths.excalidraw)

## Plug and Play

PnP is the path where the device needs nothing configured on it at all. The paperwork happens
before it is powered on:

1. The order is placed in Cisco Commerce with the Smart Account and virtual account details.
2. The device serial number, Smart Account and virtual account land in the PnP portal from
   Commerce.
3. A Validator controller profile is added to the PnP portal for the same Smart Account and
   virtual account.
4. The device is associated with that controller profile, manually.
5. The PnP portal passes the Validator details, the device serial number, the organization
   name and the network ID to ZTP.
6. The provisioning file is downloaded from the PnP portal and uploaded to Manager, or
   Manager's **Sync Smart Account** option pulls the devices from the virtual account
   directly.

The provisioning file sits under **Controllers > Provisioning File** in the PnP portal, and
that tab is called **Control Components** from 17.13.1a.

The same file can be uploaded by hand when Manager cannot reach the PnP portal, and that is
also the case where the order matters: a device uploaded manually does not appear on the
Manager dashboard until it is deployed with the CLI bootstrap configuration that the Quick
Connect workflow generates.

Two failure modes are worth knowing before the first PnP device arrives. A template created
and scheduled on 20.3.x and then carried over an upgrade to 20.4.1 or later fails to push
when the device is onboarded by PnP or ZTP, and the fix is to reschedule the template after
the upgrade and onboard afterwards. And if the ZTP process is interrupted by a reload or a
power cycle, it does not restart; the device comes up on whatever image was in its original
configuration, and the upgrade has to be done by hand.

## Mode discovery under PnP

A device booting for the first time can come up in Autonomous mode or in Controller mode, and
PnP decides from what it finds whether that is the right one.

| Bootup mode | Deployment mode | Discovery | Mode change |
| --- | --- | --- | --- |
| Autonomous | DNA | PnP Connect, or an on-premises PnP server | None |
| Autonomous | SD-WAN Manager | PnP Connect | Change to Controller mode |
| Controller | DNA | PnP Connect, or an on-premises PnP server | Change to Autonomous mode |
| Controller | SD-WAN Manager | PnP Connect | None |

A mode change reboots the device, and the device then runs the discovery process for the mode
it landed in. From 17.2.1r, a device running an earlier IOS XE or Catalyst SD-WAN image starts
in whichever mode its configuration points at, which is why an upgraded device that was
autonomous comes up autonomous until PnP moves it.

## Automatic IP address detection

The WAN interface is normally a DHCP client, so it gets an address and a default gateway from
the DHCP server and carries on. When there is no DHCP server, the device falls back to
learning an address from ARP and carries on if that address reaches the PnP server.

The fallback is specific about how it works:

- The device resolves `devicehelper.cisco.com` or `ztp.cisco.com` against 8.8.8.8 or 8.8.4.4.
- The provider edge router has to have the device's address configured as a BGP neighbor, so
  that it sends ARP requests for it.
- The device only adopts an address after it has seen the same ARP request eight times
  within 150 seconds.
- The mask has to be 30 bits, with one PE router and one customer edge in the same VLAN.
- It applies to day zero only, is on by default, and works only in Controller mode.
- Supported platforms are the 1000 and 4000 Series ISRs and the Catalyst 8200 and 8300, and
  only on GigabitEthernet 0/0/0. VRRP, HSRP and GLBP on the PE router rule it out.
- An address learned this way does not survive a reboot before onboarding completes; it comes
  back when the PE's ARP cache expires and the exchange repeats.

## Generating and loading a bootstrap file

The file comes out of Manager, not out of a text editor. The device side is the part that
goes wrong:

1. Set the organization name and the Validator IP under **Administration > Settings**. If an
   enterprise root CA signs the device certificates, also set **WAN Edge Cloud Certificate
   Authorization** to **Manual**.
2. Upload the chassis ID and serial number of the device to Manager.
3. Under **Configuration > Devices**, open the device's menu and choose **Generate Bootstrap
   Configuration**, then **Cloud-init**.
4. Manager builds a MIME file holding the system properties, the root CA if there is an
   enterprise one, and the settings from the device's template, and offers it for download.
5. Rename it to `ciscosdwan.cfg`. Copying the contents into a file with that exact name works
   as well, and the name is case-sensitive.
6. Put the file on a bootable USB drive or on the device's bootflash, and boot the device.

The device reads the file during boot. If a copy exists in both places, bootflash wins. If
the device has any configuration on it already, this is not the route: the on-site bootstrap
process expects a factory-state device with a supported Manager image.

Which file name applies depends on the platform:

| Device | File name |
| --- | --- |
| Hardware platforms | `ciscosdwan.cfg` |
| CSR 1000v, ISRv, Catalyst 8000V, ASR1002-X, and other OTP-authenticated devices | `ciscosdwan_cloud_init.cfg` |

The two names differ in what they carry, not just in spelling: the hardware file includes the
UUID and no OTP, and the cloud-init file includes the OTP and no UUID validation.

## Generic bootstrap

The generic bootstrap configuration is the version with the device-specific details left
out, so the same file can be built for a batch of devices before anyone knows which serial
number goes where.

It contains four things:

- The organization name.
- The WAN interface to bring up on the device.
- The IP address of the Validator.
- A certificate signed by Manager, for the device to authenticate with.

The device then does this:

1. It comes up with a DHCP client on the VPN 0 interface and gets an address.
2. It connects to the Validator and appears in Manager as an unclaimed WAN edge.
3. Claiming it in Manager authenticates it with its installed certificate.
4. A configuration group carrying the system IP and the site ID is attached and deployed.
5. The device builds its control connections and joins the overlay.

Steps 4 and 5 are the ones the file cannot do, which is why a generic bootstrap is a first
hop and not an onboarding in itself.

## Mode change with a bootstrap file

A bootstrap file is also how a device is moved between Autonomous and Controller mode, and
the file name and location are different for each direction.

| From | To | Platforms | File and where it goes |
| --- | --- | --- | --- |
| Controller | Autonomous | All supported | `ciscortr.cfg`, any file system the device can read |
| Autonomous | Controller | CSR1000v, ISRv, Catalyst 8000V, ASR1002-X | `ciscosdwan_cloud_init.cfg` on bootflash, USB, CDROM0 or CDROM1 |
| Autonomous | Controller | ASR 1000 Series, ISR 4000 and ISR 1000 Series | `ciscosdwan.cfg` on bootflash or USB |

A device upgraded from 16.x to 17.2.1r or later boots in Controller mode, which is not always
wanted. Removing the stale artifacts before the upgrade keeps it out:

```
delete /force bootflash:/ciscosdwan*.cfg
delete /force /recursive bootflash:/.sdwaninstallerfs
delete /force /recursive bootflash:/.sdwaninstaller
delete /force /recursive bootflash:/.sdwaninternal
delete /force /recursive bootflash:/sdwan
delete /force /recursive bootflash:/vmanage-admin
delete /force /recursive bootflash:/.cdb_backup
delete /force /recursive bootflash:/.installer/active
delete /force /recursive bootflash:/.installer
```

For the virtual platforms, the same file is also what boots them into Controller mode when it
is supplied as user-data on AWS or custom-data on Azure and GCP. In that case four fields have
to be present in the file: `otp`, `uuid`, `vbond` and `org`.

## What the bootstrap file cannot carry

Two restrictions come with the mechanism rather than with any one platform:

- Cellular interfaces and other NIM module configuration are not supported through a
  bootstrap file. They get pushed after onboarding, as normal configuration.
- Anything that depends on Manager-side encryption has to stay out of the file. Manager and
  the device do not share the secret keys, so a Manager-encrypted configuration placed
  directly in a bootstrap file fails, and the failure shows up as a bootstrap or PnP failure
  rather than as an encryption error.

## Removing a device onboarded this way

The teardown follows the same order as the build, in reverse: detach the templates, disable
the WAN interface, invalidate the device, then remove it from the controller's list. Leaving
out the invalidation step leaves a device that still holds a valid certificate and still
counts against the authorized list.

## What to check

- In Manager, whether the device is present and **unclaimed**. Unclaimed means the certificate
  and the organization name were accepted and the template step is what remains.
- On the device, the bootflash contents, for the exact file name and for any stale
  `ciscosdwan*.cfg` left over from an earlier attempt.
- `show sdwan control local-properties` for the organization name, the Validator address and
  the control connection state the device ended up with.
- The organization name in **Administration > Settings** against the one in the device's
  certificate, character for character. It is case-sensitive.
- The WAN interface the file names against the interface that actually has the link, which is
  the most common reason a device that read its file never reaches the Validator.

## What I took from it

- Bootstrap answers two questions only, who the overlay belongs to and where the Validator
  is. Everything else about the device, including its system IP and site, comes later from a
  template or configuration group, and that split is what lets one generic file serve a whole
  batch.
- The file name is not cosmetic. `ciscosdwan.cfg` against `ciscosdwan_cloud_init.cfg` is the
  difference between UUID validation and OTP, and a device that ignores its file is usually
  reading the wrong name from the wrong place.
- PnP and the bootstrap file solve the same problem from opposite ends: PnP puts the device
  details in Cisco's portal and lets the device find its way, and the bootstrap file puts them
  in a file on the device. Which one is available decides the deployment, not preference.
- The mode change table is the part worth keeping: the same hardware needs a different file
  and a different location depending on which way it is being moved.

## Sources

Cisco, December 2026:

- [Cisco Catalyst SD-WAN Onboarding Guide, Releases 26.x and Later, "Onboarding Devices
 Using a Bootstrap File" - the overview of bootstrap onboarding and what the section
 covers](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/bootstrap-onboarding.html)
- [Cisco Catalyst SD-WAN Onboarding Guide, Releases 26.x and Later, "Generic bootstrap
 configurations process" - the four components of a generic bootstrap file and the five
 stages from file generation to control connections](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/bootstrap-onboarding/how-the-generic-bootstrap-configuration-works.html)
- [Cisco Catalyst SD-WAN Onboarding Guide, Releases 26.x and Later, "One Touch Provisioning
 to onboard Cisco IOS XE Catalyst SD-WAN Devices using generic bootstrap configuration" - the
 organization name, WAN interface, Validator IP and Manager-signed certificate as the contents
 of the file, and the unclaimed device that results](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/bootstrap-onboarding/one-touch-provisioning-onboard-cisco-sd-wan-devices-using-generic-bootstrap-configuration.html)
- [Cisco Catalyst SD-WAN Onboarding Guide, Releases 26.x and Later, "On-Site bootstrap
 process for Cisco IOS XE Catalyst SD-WAN devices" - the Generate Bootstrap Configuration
 steps, the MIME file, the `ciscosdwan.cfg` and `ciscosdwan_cloud_init.cfg` names, bootflash
 priority over USB, the factory-state requirement, and the cellular and NIM restriction](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/bootstrap-onboarding/on-site-bootstrap-process-for-cisco-sd-wan-devices.html)
- [Cisco Catalyst SD-WAN Onboarding Guide, Releases 26.x and Later, "Remove a Cisco IOS XE
 Catalyst SD-WAN Device onboarded using generic bootstrap configuration" - the teardown
 order: detach templates, disable the WAN interface, invalidate, remove](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/bootstrap-onboarding/remove-cisco-ios-xe-sd-wan-device-onboarded-using-generic-bootstrap.html)
- [Cisco Catalyst SD-WAN Onboarding Guide, Releases 26.x and Later, "Plug and Play onboarding
 workflow" - the six PnP steps, the provisioning file location and its rename to Control
 Components from 17.13.1a, the PnP and ZTP failure modes, the mode discovery table, and
 automatic IP address detection with its prerequisites and restrictions](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/onboarding-cisco-sd-wan-manager/pnp-workflow.html)
- [Cisco Catalyst SD-WAN Onboarding Guide, Releases 26.x and Later, "Mode discovery and mode
 change with a bootstrap file" - the file and location for each mode change direction, the
 stale artifact deletion commands, and the `otp`, `uuid`, `vbond` and `org` fields required
 for the virtual platforms](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/onboarding-cisco-sd-wan-manager/mode-change-bootstrap-file.html)
- [Cisco Catalyst SD-WAN Onboarding Guide, Releases 26.x and Later, "ZTP automatic
 authentication process" - the serial number and chassis number, where the certificate lives,
 the authorized serial number file, and the case-sensitive organization name](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/automated-bring-up/ztp-automatic-authentication-process.html)
- [Cisco Catalyst SD-WAN Onboarding Guide, Releases 26.x and Later, "Quick Connect Workflow"
 - the workflow entry point under Workflows, the device inventory sync options, the site name
 and system IP step from 20.18.2, and the manual-upload case that needs the CLI bootstrap
 configuration](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/quick-connect-wrkflw/access-the-quick-connect-workflow.html)
- [Cisco Catalyst SD-WAN Onboarding Guide, Releases 26.x and Later, "Upload devices manually
 to SD-WAN Manager" - the provisioning file under Controllers > Provisioning File, and the
 note that manually uploaded devices stay off the dashboard until deployed with the CLI
 bootstrap configuration](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/quick-connect-wrkflw/upload-devices-manually-to-sd-wan-manager.html)
