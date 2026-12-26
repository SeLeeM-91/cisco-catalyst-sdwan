# Topic 14: Device variables and attaching a device to templates

**Source for this note:** Cisco documentation.

## The short version

A template describes a device type, not a device. The parts that differ between two routers
of the same type are variables, and the values are supplied at the moment the template is
attached.

- A parameter becomes a variable when its scope is set to **Device Specific**, and it gets a
  **key** that identifies it in the template and in the CSV file.
- Values arrive one of two ways: typed per device in the Attach Devices dialog, or uploaded
  as a CSV file with one row per device.
- The CSV file has three fixed columns in a fixed order, `csv-deviceId`, `csv-deviceIP` and
  `csv-host-name`, and then one column per variable key.
- A single push can carry up to 500 variables.
- Attaching is a staged operation: values, preview, config diff, rollback timer, then push.

## What a variable is

Within a feature template, some commands and options are identical on every device of that
type and some change from device to device. Cisco's examples of the ones that change are the
system IP address, the geographic latitude and longitude, the timezone and the overlay site
identifier. Those are exactly the values the earlier notes treated as per-device: the system
settings in topic 10 and the interface addresses in topic 11.

Static values stay in the template. Variable values are supplied when the template is
attached, so one device template serves every router of that type at every site, and the
per-device data lives in one place instead of in a copy of the template.

![the device template's keys matching the column headings of the variables file, and the two devices that come out of the attach](../diagrams/14-variables-attach.png)

[Open the Excalidraw source](../diagrams/14-variables-attach.excalidraw)

## The key

Setting a parameter's scope to Device Specific opens an Enter Key box with a default key,
and the key can be replaced with any string. That key is the contract: it is what the CSV
column heading has to be, and it is what Manager matches to the variable when the file is
imported.

Two consequences follow from that, and both cause real failures:

- The key is the only link between the file and the template, so a renamed key silently
  orphans the column that used the old name.
- Keys have to be unique within the template. Two parameters sharing a key means one value
  fills both, and the second one is wrong without anything saying so.

## The CSV file

Cisco recommends the file once the overlay is more than a few devices, and the format is
prescriptive about the first three columns.

| Column | Heading | What it carries |
| --- | --- | --- |
| 1 | `csv-deviceId` | The serial number, which is how the device is identified |
| 2 | `csv-deviceIP` | The system IP, which populates the system ip command |
| 3 | `csv-host-name` | The hostname, which populates the system hostname command |

Every column after those three is a variable key from the Enter Key box, and those can be in
any order. Each row is one device. A cell with nothing to say stays blank rather than
carrying a placeholder.

One spreadsheet can cover the whole overlay, controllers and edges together, or there can be
one per device type; the system identifies the device type from the serial number, which is
why the serial is the first column rather than the hostname.

Manager can generate a skeleton file with all the required columns and one row per device
type, which is the safer way to start than typing headings from memory: the headings are the
keys the templates actually use, and a typo in a heading is a column that silently does
nothing.

## Attaching a template to devices

The classic workflow, from Configuration > Templates > Device Templates:

1. Select the device template, open the menu and choose **Attach Devices**.
2. Move the devices from Available to Selected in the dialog.
3. Enter the variable values, either in the table or with **Import File** for the CSV.
4. **Update**, then **Next**.
5. Preview the configuration for each device, and use the Config Diff tab to see it against
   what the device is running.
6. Set the rollback timer, then push.

The same templates can be attached to many devices at once, which is the point of the
variable model: one operation, one file, one configuration per device.

Manager checks the system IP values before it goes further. If two devices in the batch share
one, it stops and asks for the duplicate to be fixed before the push, which is the same rule
the identity note has: the system IP has to be unique in the overlay.

## Changing values later

After a push, a value can still be changed without rebuilding the template. On the device
template, the menu has **Change Device Values**, which lists every device attached to it,
and from there **Edit Device Template** opens the variable list for one device. Update, Next,
then Configure Devices pushes the new values.

That is the routine for a device that was attached with a wrong site ID or a placeholder
hostname: the template stays as it is, and only the values move.

## Optional rows

Marking a section as an optional row dims its variable parameters and takes them out of the
template, so they cannot be given a value there. On attach, a parameter that is not needed
is left blank. This is how one template covers a feature that only some devices in the group
use, without a second template for the others.

## The configuration group side

Configuration groups keep the same idea with a different surface. Any field in a feature can
be marked device-specific, and the values are supplied on the **Associated Devices** page of
the group rather than in an attach dialog.

- **Change Device Values** in the group's Associated Devices view edits the values without
  deploying the group, which is also the route for a user who has permission to edit values
  but not to deploy.
- From 17.11.1a and 20.11.1 the System profile's system IP and site ID can be set on that
  page during deployment.
- From 17.15.1a and 20.15.1 a device-specific parameter can carry a default value and a
  description, and Manager applies the default when the group is deployed.
- From 17.12.1a and 20.12.1 a variable name can contain dots, forward slashes and square
  brackets.
- RBAC decides which variables a user can see and change, so two people looking at the same
  group can legitimately see different fields.

One group can also carry devices of different models. Manager applies only the features a
given device supports, so the same group can include a platform that lacks one of its
features without the deployment failing.

## What to check

- The device template's variable list, for the keys: that is what a CSV file has to match.
- `show sdwan running-config system` and `show sdwan control local-properties` on the device
  for the values that actually landed, which is the only proof the file was read correctly.
- The Manager device list for a device in **In progress** or **Failed** state after a push,
  which is where a rejected variable shows.
- The CSV file itself for the three fixed columns in the right order, and for a serial number
  in every row.

## What I took from it

- The template is per device type and the variable is per device, and the key is the only
  thing joining them. Everything else in this topic follows from that.
- The three fixed columns exist because the serial number is the identity Manager trusts,
  and the system IP and hostname are needed before any other value can be applied.
- Attaching is a staged operation with a preview and a rollback timer, and that is what makes
  a batch push survivable: the wrong file is caught before the devices are touched.
- The two models differ in surface, not in idea: a variable is a variable whether it is
  filled in an attach dialog or on an Associated Devices page.

## Sources

Cisco, December 2026:

- [Cisco Catalyst SD-WAN Control Components and Device Management Guide, Releases 26.x and
 Later, "Configure Devices" - template variables and the examples of variable parameters, the
 Device Specific scope and the Enter Key box, the 500 variable limit, the CSV format with the
 three fixed columns, the skeleton file, the Attach Devices workflow with preview and
 rollback timer, Change Device Values, and optional rows](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/cc-device-mgmt/ctrl-comp-device-mgmt/configure-devices.html)
- [Cisco Catalyst SD-WAN Configuration Groups Reference Guide, "Using Configuration Groups" -
 the Associated Devices page, the Change Device Values workflow, the note that variable names
 can contain dots, slashes and brackets from 17.12.1a, RBAC over variables, and mixed device
 models in one group](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/config-groups/configuration-group-guide/using-config-groups.html)
- [Cisco Catalyst SD-WAN Configuration Groups Reference Guide, "Introduction" - the device
 variables option from 17.11.1a, default values for device-specific variables from 17.15.1a,
 and the release history that puts both in order](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/config-groups/configuration-group-guide/introduction.html)
