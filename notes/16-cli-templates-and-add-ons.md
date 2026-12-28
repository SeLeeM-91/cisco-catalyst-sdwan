# Topic 16: CLI templates and CLI add-on templates, and where they stop

**Source for this note:** Cisco documentation.

## The short version

CLI text reaches a device in three different containers, and they are not interchangeable.

- A **CLI template** is a device template. It is chosen instead of the form-built one, it
  carries the device's whole configuration, and attaching it replaces what the device had.
- A **CLI add-on feature template** is a feature template that sits inside a form-built
  device template and carries only the commands the forms cannot express. Its commands win
  over the other feature templates during the merge.
- A **CLI add-on profile** is the same idea on the configuration group side: one per group,
  and its commands override the corresponding group features.

Only the first one is a whole configuration. The other two are patches that are merged last,
and that is where their limits come from: one add-on per container, qualified commands only,
and no validation beyond the list.

## The three containers

| Container | What it is | Where it sits | What it does to the rest of the configuration |
| --- | --- | --- | --- |
| CLI template | A device template whose content is CLI text | In place of a form-built device template | Owns the whole configuration; only the difference is pushed, and attaching replaces the device's config |
| CLI add-on feature template | A feature template holding commands the forms cannot express | Inside a form-built device template, next to the feature templates | Merged last, so its commands take priority over the other feature templates |
| CLI add-on profile | A feature profile holding commands the group features cannot express | Inside a configuration group | Merged with the group's features and overrides the ones it repeats |

![the two override layers, the add-on feature template inside a device template and the add-on profile inside a configuration group, and the CLI template as the whole configuration it replaces](../diagrams/16-cli-text-places.png)

[Open the Excalidraw source](../diagrams/16-cli-text-places.excalidraw)

## CLI templates

The path is Configuration > Templates > Device Templates, then Create Template, then **CLI
Template**. There are two modes, and the newer one is the one to use.

**Device configuration** (17.2.1r and 20.1.1) takes the commands as they appear in
`show sdwan running-config`, describes the template in yang-cli, pushes only the difference
between the device and the template, and shows a preview of the changes before deployment.
Cisco's procedure lists the device model, the template name and description, and then the
configuration, which can be typed, pasted, uploaded from a file, or loaded from a reachable
device with **Load Running config from reachable device**.

**Intent** takes the older vEdge syntax and translates it to IOS XE on the way to the device.
It still works, and Cisco states that it will be deprecated in favor of the device
configuration mode.

Two version notes sit on the template itself. A template generated in a later Manager release
may not apply cleanly in an earlier one, so a template built on 20.7.x should come from 20.6.x
or earlier rather than from a newer Manager. And when a CLI template is pushed from Manager
20.13.1 or later to a device on an earlier IOS XE release, the endpoint tracker has to be
written as `track tracked-object <object-name> endpoint-tracker`.

## Variables in a CLI template

A value becomes a variable in one of two ways: select it in the editor and click **Create
Variable**, or type it directly as `{{variable-name}}`, for example `{{hostname}}`.

The values are filled per device on the device variables page after the template is attached,
either typed or imported from a CSV file. CLI templates also allow a custom length to be
defined for a variable, which the form-based variables do not.

An intent-mode example, from Cisco's page, shows what the substitution looks like:

```
system
   host-name {{hostname}}
   system-ip {{system_ip}}
   domain-id 1
   site-id {{site_id}}
   port-offset           1
   admin-tech-on-failure
   organization-name "XYZ"
   logging
    disk
     enable
```

## The CLI add-on feature template

This one exists for the commands that have no field in any feature template. Cisco's example
is `aaa authentication attempts login`, which Manager has no form for but the device accepts.

The procedure is Configuration > Templates > Feature Templates, Add Template, pick the device
model and devices, then scroll to the **OTHER TEMPLATES** section and choose **CLI Add-On
Template**. The template name takes letters, digits, hyphens and underscores only; the
description takes anything. The commands go in as they appear in `show sdwan running-config`,
and variables work the same way, by selection or by `{{variable-name}}`.

It is a feature template, so it only becomes active when it is added to a device template. It
was added in 17.2.1r and 20.1.1, and Cisco's guidance is that it enhances the feature templates
rather than replacing them.

## The CLI add-on profile in a configuration group

The configuration group version is a **CLI Profile** on the group, created from Configuration
> Configuration Groups, the group's menu, Edit, and then Start Configuration on the CLI Profile
card. If the group already has one, the card does not appear, because there is only one.

The commands are entered as they appear in `show sdwan running-config`, or imported from a
file, and the same `{{variable-name}}` mechanism applies, with values entered per device at
deployment or loaded from a CSV.

What it is for is the temporary override: the profile's commands win against the group
features that configure the same thing, so a setting can be changed for one deployment without
editing the feature that owns it. That also means a CLI profile is the wrong place to put
something a feature profile should own, because the override stays in force and the feature no
longer describes the device.

Two editor rules are specific to this container. A variable name or value must not contain a
semicolon. And a password can be selected and encrypted with **Encrypt Type 6**, but only a
password: encrypting a command can fail the deployment.

## Where they stop

The limits are different for each container, and they are the part worth remembering.

| Limit | Applies to | What happens |
| --- | --- | --- |
| One per device template | CLI add-on feature template | A second one cannot be added |
| 17.2.1r or later on the device | CLI add-on feature template | Not supported on earlier releases |
| Qualified commands only | All three | An unqualified command errors; `login local` is Cisco's example of one that is not supported |
| One per configuration group | CLI add-on profile | The card is hidden once one exists |
| No `!` as a sub-mode exit | CLI add-on profile | Parsing errors or a failed deployment; use `exit` |
| No aux port commands | CLI template | `line aux 0` and similar produce an error on ISR platforms |
| Quotes added by hand | CLI template | Importing from `show sdwan running-config` leaves quotes that have to be fixed in Manager |
| Controller policies ignored | CLI template | From 17.12.x a policy configured through a Controller template is ignored; use Configuration > Policies > Custom Options > CLI Policy instead |
| Whole configuration | CLI template | The template cannot carry only the new part; it is the device template, and attaching it replaces what the device had |

The qualified command list is the gate for all of it. The Cisco IOS XE Catalyst SD-WAN
Qualified Command Reference Guide is the list of commands that may appear in a CLI template,
and the CLI add-on containers draw from the same set. Anything outside it is not made to work
by being typed more carefully.

Cisco's own order of preference for a feature Manager cannot configure is worth keeping: the
relevant feature template together with a CLI add-on feature template first, and a device
configuration CLI template only when that is not enough.

## What to check

- `show sdwan running-config` on the device before writing the template, since that output is
  what both the CLI template and the add-ons are written against, quotes and all.
- The command against the Qualified Command Reference Guide before it goes into any of the
  three containers, because a qualified-looking command that is not on the list fails at
  deployment rather than at save time.
- The merge order on the device template: the CLI add-on feature template is the last thing
  merged, so a value it sets is the value the device ends up with even when a feature template
  says otherwise.
- The configuration group's CLI Profile card, for whether a profile already exists, before
  planning an override there.
- The device variables page after attach, for which `{{ }}` names were filled, since an
  unfilled variable is a command that deploys with the literal text or fails.

## What I took from it

- The word CLI covers three containers with different scopes: one is the whole configuration,
  two are patches merged last. Most of the confusion in this area is from treating them as
  variants of one feature.
- The override behavior is the useful part and the dangerous part. It is how a setting gets
  changed without touching the feature that owns it, and it is also how a group ends up not
  describing what the device is running.
- Qualified commands are the real boundary. The containers will accept the text you type;
  whether the device will take it is decided by a separate document, and the failure shows up
  at deployment.
- The version notes are specific and easy to miss: 17.2.1r for the add-on containers, the
  endpoint tracker syntax when Manager is newer than the device, and Controller policies
  moving to CLI Policy from 17.12.x.

## Sources

Cisco, December 2026:

- [Cisco Catalyst SD-WAN Control Components and Device Management Guide, Releases 26.x and
 Later, "CLI Templates for Cisco IOS XE Catalyst SD-WAN Devices" - the feature history, the
 benefits, the restrictions, the device configuration and intent modes, the Create Variable
 workflow and the `{{variable-name}}` form, the custom variable length, and the sample
 configurations](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/cc-device-mgmt/ctrl-comp-device-mgmt/cli-templates-for-cisco-ios-xe-catalyst-sd-wan-devices.html)
- [Cisco Catalyst SD-WAN Control Components and Device Management Guide, Releases 26.x and
 Later, "CLI Add-On Feature Templates" - the priority over feature templates during merges,
 the restrictions including one per device template and 17.2.1r or later, and the creation
 procedure under OTHER TEMPLATES](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/cc-device-mgmt/ctrl-comp-device-mgmt/cli-add-on-feature-templates.html)
- [Cisco Catalyst SD-WAN Configuration Groups Reference Guide, "CLI Add-On Profile" - the
 override of corresponding configuration group features, the one-per-group rule, the `!`
 delimiter warning, the semicolon rule for variables, and Encrypt Type 6 for passwords
 only](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/config-groups/configuration-group-guide/m-CLI-profile-config-group.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference Guide, "Introduction" - the
 qualified command list that CLI templates draw from](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-introduction.html)
