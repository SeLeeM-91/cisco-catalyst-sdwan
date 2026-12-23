# Topic 9: Configuration Groups vs feature templates vs CLI templates

**Source for this note:** Cisco documentation.

## The short version

There are three ways to get configuration onto a device from Manager, and they are not
versions of each other:

- **Feature templates** are the building blocks. One template per feature, filled in on a
  form, specific to a device type.
- **Device templates** are those building blocks stacked into a complete configuration, with
  variables for the parts that differ per device. This is the classic model.
- **Configuration groups** are the newer model: a group applied to devices, built out of
  feature profiles, where a profile is a reusable set of features.
- **CLI templates** are the escape hatch for anything the forms cannot express, and they
  behave differently from all of the above.

A device can be attached to a configuration group or to a device template, but not both.
That one sentence decides most of the design: pick the model per device, not per feature.

## The classic model: feature templates inside a device template

Cisco's own definition of a feature template: the building blocks of a complete
configuration. For each feature a device can have, Manager gives a form, and the form holds
every configurable parameter for that feature. They are specific to the device type, because
the same feature looks different on different platforms, and the same device type can have
several templates for the same feature.

A device template is what you get when you consolidate those feature templates into the
complete operational configuration for a device. It is also specific to a device type, so:

- Devices of the same type with the same configuration share one device template.
- Devices of the same type with different configurations need separate templates.

The parts that differ between devices are handled with **variables**. Some parameters are
identical everywhere and some change per device: system IP, site ID, hostname, IP addresses,
coordinates, BGP neighbors. Those become variables, with a scope of global or device
specific, and the values are entered when the template is attached, either by hand or from
a CSV file.

A device template can also be built from CLI instead of forms, by uploading a text file,
pasting configuration, or typing it in. That is still a device template, and it still owns
the whole configuration of the device.

## The newer model: configuration groups and feature profiles

Cisco's definitions, from the Configuration Groups Reference Guide:

- A **configuration group** is a logical grouping of features or configurations applied to
  one or more devices.
- A **feature profile** is a reusable building block of configurations, created from
  features that are required, recommended or uniquely used, and combined to complete a
  device configuration.
- A **feature** is one of the individual capabilities inside a profile.

So the nesting is group, then profile, then feature, against the older device template, then
feature template. The practical difference is reuse: a profile can be shared across several
configuration groups, and the group is what gets attached to devices.

The release history matters if I meet it in a live network, because the feature grew in
phases:

| What | IOS XE | Manager |
| --- | --- | --- |
| Configuration groups and feature profiles | 17.8.1a | 20.8.1 |
| Phase II, the Create Configuration Group workflow, security profile | 17.9.1a to 17.10.1a | 20.9.1 to 20.10.1 |
| Policy profile, variables and Type 6 encryption in a CLI profile | 17.10.1a | 20.10.1 |
| Dual device site configuration | 17.12.1a | 20.12.1 |
| Default values for device-specific variables, creating a group without a workflow | 17.15.1a | 20.15.1 |
| Device tagging for dual device sites | 26.1.1 | 26.1.1.1 |

Two things in that table are worth remembering. Dual device site configuration, where one
group covers a primary and a secondary router and the WAN and LAN interfaces are split
between them, only arrived in 17.12.1a. And before 17.15.1a a configuration group had to be
created through a workflow; from 17.15.1a it can be built directly on the Configuration
Groups page, reusing profiles that already exist.

## Where CLI templates fit

Two paths reach the same place, and the confusion is that the word "CLI" describes both the
route and the thing it produces.

**The form path.** One feature template per feature, filled in on a form. Then a device
template that stacks those feature templates. Then the device template is attached to the
device.

**The CLI path.** Configuration > Templates > Device Templates, then Create Template and
choose CLI Template. There is no separate layer under it and no feature templates
underneath: the CLI template you create is the device template. You pick the device model,
choose Device configuration, and type, paste or upload the configuration that appears in
`show sdwan running-config`. Any value can become a variable, either by selecting it and
clicking Create Variable or by typing `{{ name }}` directly, and the values are filled in per
device after the template is attached.

"From CLI" does not mean the Manager server's own CLI. Nothing is typed on the vManage box
and nothing runs there. It means the template's content is CLI text for the router, entered
through Manager's web form.

```mermaid
flowchart LR
    subgraph FORM["Form path"]
    F1["Feature templates<br/>system, VPN interface, routing"] --> F2["Device template<br/>stacks the feature templates"]
    end
    subgraph CLIPATH["CLI path"]
    C1["CLI template<br/>configuration text with variables"]
    end
    F2 -->|"attach to the device"| D["Device<br/>configuration replaced"]
    C1 -->|"is already the device template,<br/>attach to the device"| D
```

Inside that path there are two modes. **Device configuration** takes the IOS XE commands as
they appear in `show sdwan running-config`, pushes only the difference between the device and
the template, and previews the changes before deployment. **Intent-based** takes the older
vEdge-style intent syntax and translates it to IOS XE syntax. From 17.2.1r and 20.1.1 both
are available, and both produce a device template.

The thing that is genuinely an add-on rather than a path is the **CLI add-on feature
template**. That one is a feature template, so it sits inside a form-built device template
next to the normal feature templates, and it carries commands the forms cannot express. Its
commands take priority over the other feature templates during a merge, only one is allowed
per device template, and only qualified commands are accepted, so each command should be
tested on the device before it goes in. Cisco's order of preference for something the GUI
cannot do is the normal feature template plus a CLI add-on feature template first, and a
device configuration CLI template only when that is not enough.

**Where both paths end.** One device template per device, owning the whole configuration, and
attaching it replaces the configuration the device had. That is why the CLI path is not a
small addition to a device template; it is a device template. The template cannot carry just
the new part, which is why the first step is always to read the device with
`show sdwan running-config` and build the template from that.

## Which one to use

- A new deployment on a release that has configuration groups: use them. Profiles are
  reusable, the group is the unit of attachment, and the workflow catches bad settings before
  the push.
- An existing deployment already built on device templates: stay there until there is a
  reason to move. A device cannot be in both, so the move is per device and it is a
  migration, not an edit.
- A single feature the GUI does not expose: a CLI add-on feature template inside the existing
  device template.
- A whole configuration expressed as CLI, or a device the templates cannot model: a
  device configuration-based CLI template, with the overwrite warning in mind.
- Anything policy-shaped, centralized data or control policy: neither. Those are policies,
  not templates, and they live on the Controller.

## What I took from it

- Feature templates are not a provisioning model on their own. They only become one when a
  device template consolidates them.
- Configuration groups are the same idea with an extra layer of reuse, and the layer is the
  point: a profile belongs to a group, and a group belongs to devices.
- The either-or rule is the one that bites. A device on a configuration group cannot also
  have a device template, so a half-migrated estate is a set of devices on one model or the
  other, never a blend on the same box.
- CLI templates are a scalpel with a full-configuration blast radius. Add-on templates are
  the safe version, because they merge rather than replace.
- Whatever the model, the device only knows what was pushed. `show sdwan running-config` is
  the answer to every "Manager says it is configured" question.

## Sources

Cisco, read 21 December 2026:

- [Cisco Catalyst SD-WAN Control Components and Device Management Guide, Releases 26.x and
 Later, "Configure Devices" - the two template types, the feature template and device
 template definitions, device-type specificity and the variable handling](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/cc-device-mgmt/ctrl-comp-device-mgmt/configure-devices.html)
- [Cisco Catalyst SD-WAN Configuration Groups Reference Guide, "Introduction" - the
 configuration group, feature profile and feature definitions, the feature history table from
 17.8.1a to 26.1.1, the workflows and the dual device site configuration](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/config-groups/configuration-group-guide/introduction.html)
- [Cisco Catalyst SD-WAN Systems and Interfaces Configuration Guide, Cisco IOS XE Release
 17.x, "CLI Templates for Cisco IOS XE Catalyst SD-WAN Devices" - the device
 configuration-based CLI templates, pushing only the difference, the preview, and the
 recommended order of feature template then CLI add-on then CLI template](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/17-x/systems-interfaces/systems-interfaces-guide-17-x/cli-templates-for-cisco-ios-xe-catalyst-sd-wan-devices.html)
- [Same guide, "Feature history for CLI add-on feature templates" - the CLI add-on feature
 template, its priority over feature templates during merges, the one-per-device-template
 restriction and the qualified command rule](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/17-x/systems-interfaces/systems-interfaces-guide-17-x/cli-add-on-feature-templates.html)
- [Cisco Catalyst SD-WAN Segmentation Configuration Guide, Cisco IOS XE Release 17.x - the
 statement that a pushed CLI template overwrites the device configuration and has to contain
 everything the device needs](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/segmentation/ios-xe-17/segmentation-book-xe/segmentation.html)
