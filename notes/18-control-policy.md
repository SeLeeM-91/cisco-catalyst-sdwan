# Topic 18: Control policy, TLOC lists and preferred path

**Source for this note:** Cisco documentation.

## The short version

A control policy runs on the Controller and changes the routes the Controller stores and
advertises. It never reaches a device as configuration; the device only sees a different set of
OMP routes.

- Each sequence holds one match condition, on a route or on a TLOC, and one action.
- Sequences are numbered and evaluated from the lowest number up. The first match wins, and
  anything unmatched falls to the default action, which is reject.
- The actions that matter for path control are the ones that change the next hop: `set tloc`,
  `set tloc-list`, `set preference` and `set tloc-action`.
- A TLOC list carries a preference per TLOC. When several TLOCs in the list satisfy the match,
  the highest preference wins, and a tie is used for ECMP.
- The same result can be built two ways: raise the preference of the path to use, or rewrite
  the next hop to a different TLOC entirely. The first shifts preference between existing
  paths; the second sends traffic somewhere it would not have gone.

## What a control policy is allowed to touch

Only two kinds of object: OMP routes and TLOC routes. A sequence matches one or the other, never
both, and the CLI reflects that with `match route` and `match tloc` as separate statements.

It is applied per site list, and it is unidirectional. `apply-policy site-list <name>
control-policy <name> in` filters what the Controller accepts from those sites; `out` filters
what it advertises to them. A policy that has to work in both directions is two policies.

Two limits belong at the top because they explain most surprises:

- A policy holds at most 1024 sequences, counting the default one.
- The default action is reject. A route that matches nothing is dropped, so a control policy
  that filters one prefix out of a site also needs `default-action accept` if everything else
  is meant to keep flowing.

## The shape of a control policy

| Part | What it does |
| --- | --- |
| Lists | Name the things the policy matches and applies to: `site-list`, `vpn-list`, `prefix-list`, `tloc-list`, `color-list`, `community-list` |
| Sequences | Numbered match and action pairs, evaluated from the lowest number up |
| Actions | `reject`, or `accept` with a set of modifiers: `export-to`, `set omp-tag`, `set preference`, `set service`, `set tloc`, `set tloc-list`, `set tloc-action` |
| Application | `apply-policy` with a site list, in or out |

![the inbound and outbound hook points around the Controller route table, with the sequence evaluation and the set actions on the accept path](../diagrams/18-control-policy-flow.png)

[Open the Excalidraw source](../diagrams/18-control-policy-flow.excalidraw)

The two hook points are the part worth holding on to. Inbound policy runs before the route is
installed, so it decides what the Controller knows. Outbound policy runs after the route is in
the table, so it decides what the sites are told. The same prefix can be accepted from one site
and rewritten for another, and that is the basis of every topology built with a control policy.

## Match parameters

The match table is split by object, and the split matters because a route match cannot look at
TLOC attributes and a TLOC match cannot look at the prefix.

| On a route (`match route`) | On a TLOC (`match tloc`) |
| --- | --- |
| Prefix list | TLOC address |
| Site ID, site list | Site ID, site list |
| VPN, VPN list | Color, color list |
| TLOC, TLOC list | Carrier |
| Preference (0 to 255) | Preference |
| OMP tag | OMP tag |
| Origin, originator | Originator |
| Community list, community type and criteria | Domain ID, group ID |
| Path type, region, role (hierarchical SD-WAN) | |

Two footnotes from Cisco's own table are easy to trip over: `match origin` exists only on vEdge
devices and not on the IOS XE platforms, and to use `set tloc` or `set tloc-list` the sequence
also needs the VPN set, because a TLOC on its own does not say which VPN the route belongs to.

## TLOC lists and the preferred path

A TLOC list is a named set of TLOCs, each with its address, color, encapsulation and an optional
preference from 0 to 4294967295.

That preference is the whole mechanism. When a sequence accepts a route and sets a TLOC list,
and several TLOCs in the list satisfy the match, the Controller advertises the one with the
highest preference. If two or more share the highest value, traffic is spread across them in
ECMP fashion.

So there are two different ways to prefer a path, and they are not the same operation:

- **Set the preference** on the TLOCs already in play, which reorders the paths a device
  already has to the same destination.
- **Set the TLOC or TLOC list** in the action, which replaces the next hop with a different one
  and can point traffic at a site it was not going to use at all.

Cisco's own warning about the second one is worth keeping: if a local IPsec preference is set
for the local preferred color on the edge, that local preference takes precedence, and the
preferred TLOC configured in the centralized policy is not considered.

## Topology in the wizard

The policy wizard builds control policy in three shapes, under **Configure Topology and VPN
Membership**, and each of them is the same control policy underneath.

| Topology | What it builds | How it is expressed |
| --- | --- | --- |
| Hub-and-Spoke | One or more hub site lists and spoke site lists per VPN list | Control policy that redirects spoke-to-spoke traffic through the hub |
| Mesh | Named mesh regions, each a site list | Control policy that keeps traffic inside the region |
| Custom Control (Route & TLOC) | Sequences built by hand | Route sequences and TLOC sequences, with drag-and-drop ordering |

VPN membership sits next to the topology and is separate: it decides which sites receive routes
for which VPNs, and only one VPN membership policy can exist at a time, so every site list and
VPN list has to go into that one policy.

## A worked example: redirect through an intermediate site

Cisco's support document on `tloc-action` is the clearest short example of the mechanism, and
it is a control policy that sends traffic between two sites through a third:

```
control-policy REDIRECT_VIA_VEDGE2
  sequence 10
   match route
    prefix-list SITE_40
   !
   action accept
    set
     tloc-action primary
     tloc 192.168.30.105 color biz-internet encap ipsec
```

A second sequence does the same for the other site's prefix, and the policy is applied
outbound to the site list holding both sites. The `tloc` in the action is the intermediate
device, so the route a branch receives points at that device rather than at the destination
branch.

The document also names the failure mode. `set tloc-action` only works end to end when the
underlay is contiguous: the TLOC used to reach the intermediate hop has to be the same TLOC the
intermediate hop uses to reach the final destination. When it is not, the underlay is disjoint
and the policy fails with the TLOC action, even though the data tunnels look up.

## What to check

- The applied policy on the Controller, since nothing about it exists on the device: `out` and
  `in` are separate applications of possibly separate policies.
- `show sdwan omp routes` on a device for the effect rather than the policy: the same prefix
  with a different TLOC next hop, or missing entirely, is what a control policy looks like from
  the branch.
- `show sdwan omp tlocs` for the preference values the device ended up with, which is how a
  preference change shows.
- The default action of every control policy before it is applied, because reject is the
  default and an unintended default drops everything the sequences do not name.
- The site lists for overlap, for the reason the framework note gives: one site in two site
  lists with the same policy type applied is undefined behavior.

## What I took from it

- Control policy is routing policy with a different vocabulary. Every operation in it is either
  "accept or reject this route" or "change where this route points", and the topology features
  are just canned versions of those two.
- Preference and next hop are separate levers. Preference reorders paths to the same place; a
  TLOC action sends traffic somewhere else, and only the second one can build a hub-and-spoke
  or a service chain.
- The reject default is the sharpest edge in the whole feature. A policy written to filter one
  prefix, without a default action, quietly becomes a policy that filters everything.
- The disjoint underlay caveat explains a class of "the policy is applied but nothing changed"
  cases: the policy is fine, the path it wants does not exist end to end.

## Sources

Cisco, December 2026:

- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Configure
 centralized policies" - the CLI order for a control policy, the match route and match tloc
 statements, the action set including tloc, tloc-list, tloc-action, preference, omp-tag and
 service, the default-action statement, the apply-policy in and out forms, the three topology
 types in the wizard, one VPN membership policy at a time, the 1024 sequence limit, and the
 one match and one action per sequence rule](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/sd-wan-centralized-policy/config-centralized-policies.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Cisco IOS XE Catalyst SD-WAN Release
 17.x, "Centralized Policy" - the TLOC list with its address, color, encapsulation and
  preference, the rule that the highest preference wins and ties go to ECMP, the preference
  range, the note that set tloc and set tloc-list need the VPN set, the local IPsec preference
  taking precedence over the centralized preferred TLOC, and the full control policy match
  parameter table including the vEdge-only origin match](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/centralized-policy.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Cisco IOS XE Catalyst SD-WAN Release
 17.x, "Policy Basics CLI Reference" - the control policy command hierarchy, match route
  against match tloc, and the action tree under accept](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/policy-basics-CLIs.html)
- [Cisco Support, "Tloc-action in a Centralized Control Policy Does Not Work" - the redirect
 through an intermediate site example with set tloc-action primary and set tloc, and the
 disjoint underlay condition that makes the action fail](https://www.cisco.com/c/en/us/support/docs/routers/sd-wan/214232-why-set-tloc-action-in-a-centralized-con.html)
