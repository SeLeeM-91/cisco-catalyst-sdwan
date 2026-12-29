# Topic 17: Policy framework, centralized against local, control against data

**Source for this note:** Cisco documentation.

## The short version

Policy in Catalyst SD-WAN is split on two independent axes, and every policy sits at one
point of the grid.

- **Where it is provisioned**: centralized on the Controller, or local on the device.
- **What it touches**: the control plane, or the data plane.

That gives four combinations, and they behave differently in one important way: centralized
control policy stays on the Controller and is never pushed to a device. The other three end up
on the device, either because the Controller pushes them or because they are configured there.

- Control policy is the equivalent of routing protocol policy; data policy is the equivalent of
  ACLs and firewall filters.
- A centralized policy is assembled from three pieces: lists, a policy definition, and a policy
  application.
- Localized control policy is route policy for BGP and OSPF at the site. Localized data policy
  is ACLs and QoS on an interface.

## The two axes

| | Centralized, on the Controller | Local, on the device |
| --- | --- | --- |
| Control plane | Network-wide routing: filters and modifies the OMP routes the Controller stores and advertises. The configuration stays on the Controller and is never pushed; what reaches the devices is the result, as OMP routes | Route policy for BGP and OSPF on the site network: route maps, attributes and path selection in the device's own routing process |
| Data plane | Path selection and VPN membership: pushed to the devices in OMP, matched on the 6-tuple or on VPN lists, and bidirectional | ACLs and QoS applied to an interface: explicit ACLs, the implicit service ACLs on the tunnel, marking, policing and mirroring |

![the four combinations of the policy grid, with centralized control policy marked as the one configuration that stays on the controller](../diagrams/17-policy-axes.png)

[Open the Excalidraw source](../diagrams/17-policy-axes.excalidraw)

The consequence of the split is worth stating plainly. A control policy change does not touch
the devices at all: the Controller recalculates and advertises different routes, and the devices
install what they are given. A data policy change is a configuration change on every device in
the site list.

## The three building blocks of a centralized policy

A centralized policy is the sum of lists, one or more policy definitions, and at least one
policy application, in that order of construction.

| Block | What it holds |
| --- | --- |
| Lists | The targets: `site-list`, `vpn-list`, `tloc-list`, `prefix-list`, `data-prefix-list`, and the application and SLA lists used by application-aware routing |
| Policy definition | What to do: `control-policy`, `data-policy`, `vpn-membership-policy`, `app-route-policy`, `cflowd-template` |
| Policy application | Where it applies: `apply-policy`, which is always site-oriented and always takes a `site-list` |

The CLI shape of that, on a Controller, is `policy` then `lists`, then the policy definition,
then `apply-policy` with the site list. Everything the policy matches on is named in a list
first, which is why the lists come first in both the menu and the CLI.

## Centralized control policy

The Controller is the routing engine of the overlay. It builds its route table from what the
devices advertise, and it distributes routes back to them. Centralized control policy is
applied in two directions against that table:

- **Inbound** filters or modifies what the devices advertise before it reaches the route table.
  A rejected route is silently discarded.
- **Outbound** filters or modifies what the Controller redistributes. A rejected route is not
  advertised.

The default, with no control policy at all, is that everything is shared: every device
redistributes its site prefixes, sends all its TLOCs and service routes, and the Controller
accepts all of it and redistributes it within each VPN. That default is a full mesh, and it is
what a control policy is usually there to change. Cisco's own example is hub-and-spoke built by
rewriting the destination TLOC of a route so that both branches point at the hub instead of at
each other.

Two operational rules come with it:

- The policy has to be identical on every Controller in the domain. Each Controller acts
  independently, so a mismatch means two different topologies being advertised.
- Within a policy, sequences are numbered and evaluated from the lowest number up. The first
  match wins and stops the evaluation, and anything unmatched falls to the default action,
  which is reject.

## Centralized data policy

Data policy is pushed to the devices in the site list, over OMP, and it is bidirectional: it can
match traffic coming from the service side, from the tunnel side, or both.

The match is on the 6-tuple (source and destination address and port, DSCP, protocol) or on VPN
membership. What it decides is whether the traffic is permitted, which path it takes, and what
QoS it gets. Cisco's examples are the familiar ones: local sources allowed only to the local
network, voice over one path and data over another, and specific sources allowed to specific
destinations only.

VPN membership policy is the special case. It is always applied outbound from the Controller,
and it only decides which VPNs a device receives routes for; because it never touches the
choice of interface, it can live centrally while the rest of the data policy is a device
concern.

## Localized policy

Localized control policy is route policy: BGP and OSPF on the site side, with the usual route
maps, attributes and path selection. It affects the device's own routing process and the routes
it exchanges with the site routers, not the overlay.

Localized data policy is ACLs, and Cisco draws a distinction worth keeping:

- **Explicit ACLs** are the ones configured on the device, and they can be applied in any VPN.
- **Implicit ACLs** are the services on the tunnel interface. DHCP, DNS and ICMP are enabled by
  default; BGP, Netconf, NTP, OSPF, SSHD and STUN can be enabled.

An IPv4 ACL can go on any VPN and in either direction; an IPv6 ACL can only go on a tunnel
interface in VPN 0. Outbound means from the service side into the tunnel, inbound means arriving
from the tunnel. The same ACL machinery carries the QoS actions, and packet mirroring, which on
these platforms is 1:1.

## Where each one is configured

- Centralized: **Configuration > Policies > Centralized Policy**, through the wizard, which
  walks the groups of interest (site lists, VPN lists and the rest), then topology and VPN
  membership, then traffic rules, then the sites and VPNs the policy applies to. The same
  policy can be built on the Controller CLI.
- Localized: through a device template, or the CLI on the device. There is no central
  application step, because there is nothing to apply it to.

Two release notes belong with this. From 17.18.1a and 20.18.1 a failed policy download raises
the `policy-enforcement-status` alarm, which is the first place a policy that did not land
shows up. From 26.1.1 policies are validated before deployment for accuracy and platform
compliance. A deployment's status is only tracked for 30 minutes; a large policy that takes
longer stops being monitored.

## What to check

- `show sdwan policy service-path` with a source, destination and protocol, which walks the
  path a flow would take and names the AAR and data policies and the sequence that matched, or
  the drop reason.
- `show sdwan policy tunnel-path` with the same arguments, which shows the tunnel chosen and
  the same policy names, plus any SLA exception.
- The Controller for the control policy itself, since it never reaches the device: the device
  can only show the routes it was given.
- `show sdwan omp routes`, `show sdwan omp tlocs` and `show sdwan omp services` for the effect
  of a control policy, which is a different set of routes rather than a policy object.
- The site lists for overlap before applying anything. A site in two site lists with the same
  policy type applied to both is the documented way to get unpredictable behavior.

## What I took from it

- The grid is the whole framework: two axes, four combinations, and one of them behaves
  differently because its configuration never leaves the Controller.
- Centralized control policy changes what the Controller advertises; centralized data policy
  changes what the devices do with packets. Only the second is a device configuration change.
- Lists first, definition second, application third is not a menu layout, it is the data model:
  nothing can be matched that has not been named in a list.
- The default with no policy is full mesh with everything shared, so every control policy is a
  subtraction or a redirection from that starting point.
- Localized policy is ordinary IOS routing and ACL work that happens to sit on an SD-WAN
  device, which is why it is configured there and not centrally.

## Sources

Cisco, December 2026:

- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Policy
 Overview" - the separation of control and data policy, the separation of centralized and
 localized policy, the feature history for policy enforcement failure and policy validation,
 and the definition of each of the four combinations](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/policy_overview_12221.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Policy
 architecture" - centralized control policy living on the Controller and never being pushed,
 the inbound and outbound directions, the default full-mesh behavior, route types, the
 hub-and-spoke example, and traffic engineering](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/policy_overview_12221/cisco_policy_framework_basics_12219.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Cisco
 Catalyst SD-WAN Controller Policy components" - lists, policy definitions and policy
 applications, the policy types, the site-list as the application target, and the TLOC and
 route attributes that can be matched or set](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/policy_overview_12221/vsmart-policy-architecture-components.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Localized
 policies" - route policy as localized control policy, explicit and implicit ACLs, the default
 services on the tunnel, IPv4 against IPv6 ACL placement, direction on the interface, QoS
 actions and mirroring](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/local-policy/overview-localized-policy.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Overview of
 centralized policies" - the 6-tuple match, VPN membership, and the note that centralized
 control policy configuration remains on the Controller](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/sd-wan-centralized-policy/overview-centralized-policies.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Best practice
 for Cisco Catalyst SD-WAN Controller policy processing and application" - sequential
 evaluation from the lowest sequence number, the reject default, one policy of each type per
 site list, site-list overlap, the direction rules, the identical configuration requirement
 across controllers, and the 30 minute deployment status window](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/policy_overview_12221/understand-vsmart-policy-processing-application.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Configure
 centralized policies" - the CLI construction order and the wizard sections: groups of
 interest, topology and VPN membership, traffic rules, and applying policies to sites and
 VPNs](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/sd-wan-centralized-policy/config-centralized-policies.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Policy status
 and health monitoring" - the service-path and tunnel-path show commands and their output,
 including the AAR and data policy names, sequence numbers and drop reasons](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/policy_overview_12221/monitor-policy-status-and-health-commands.html)
