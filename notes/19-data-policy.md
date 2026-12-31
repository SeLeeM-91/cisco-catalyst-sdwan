# Topic 19: Data policy, matching traffic, steering and dropping

**Source for this note:** Cisco documentation.

## The short version

A data policy is the ACL and traffic-steering layer of the overlay. It runs on the device, not
on the Controller, and it does three jobs in one place: permit or drop, choose the path, and
mark the packet.

- It is applied per VPN list and per direction: from the service side, from the tunnel side, or
  both.
- Sequences are numbered and evaluated from the lowest number up. The first match wins.
- A matching sequence either drops or accepts. Everything useful happens on the accept side:
  counters, DSCP, forwarding class, policer, local TLOC preference, a different TLOC, a service
  chain, NAT, DNS redirect.
- The default action is drop. With no sequences at all, the default is to accept; once there is
  one sequence, anything it does not match is dropped.
- One policy carries at most 64 filters. A policy that needs more than that, or that needs
  several kinds of treatment for the same match, has to be a custom sequence.

## Where a data policy runs

The configuration is built centrally and pushed to the devices in the site list over OMP, which
is the opposite of control policy: the devices hold it and execute it.

It is scoped twice, by VPN list and by direction. The CLI makes the direction explicit:

```
from-vsmart data-policy ...
 direction from-service
 vpn-list vpn-1
```

`from-service` looks at traffic arriving from the LAN side, `from-tunnel` at traffic arriving
from the overlay, and the policy can be written for both. That is why the same five-tuple can be
treated differently in each direction, and why a policy written for one direction appears to do
nothing when the traffic is flowing the other way.

## The three jobs

| Job | What it decides | Where it is set |
| --- | --- | --- |
| Permit or drop | Whether the packet continues at all | The sequence action itself |
| Steer | Which path the packet leaves on | `set local-tloc`, `set local-tloc-list`, `set tloc`, `set tloc-list`, `set service`, `set next-hop` |
| Mark | What the rest of the network sees | `set dscp`, `set forwarding-class`, `set policer`, `count`, `log`, `cflowd` |

![a packet entering the data policy and leaving by one of three doors: dropped with a counter, steered onto a chosen path, or marked and forwarded](../diagrams/19-data-policy-doors.png)

[Open the Excalidraw source](../diagrams/19-data-policy-doors.excalidraw)

## Match parameters

A sequence can carry one or more match conditions, which is different from a control policy
sequence and the reason a data policy can express an ACL in a single rule.

| Match | Note |
| --- | --- |
| Source and destination data prefix | Named prefix lists, or an individual prefix |
| Source and destination port | A single port, a space-separated list, or a range with a hyphen |
| Protocol | The IP protocol number, 0 to 255 |
| DSCP | 0 to 63 |
| Packet length | 0 to 65535 |
| PLP | Low or high; high only comes from a policer with the exceed remark option |
| TCP flag | `syn` |
| ICMP message | Available when the protocol is 1 for IPv4 or 58 for IPv6 |
| Applications, application family, DNS application list | Application-aware matching, and split DNS through the DNS request and response directions |
| Destination region, traffic to | Multi-region fabric matching from 20.9.1 and 17.9.1a |

One caveat is worth keeping because it explains a policy that appears to leak. A non-initial
fragment of a UDP or TCP datagram has no layer 4 header, so a destination-port or source-port
match is ignored for it. A rule written as "port 161, protocol 17" therefore also catches the
later fragments of that datagram only through the protocol match, and Cisco's own example shows
the pair written together for that reason.

## Action parameters

The action tree is short on the drop side and long on the accept side.

| Action | What it does |
| --- | --- |
| `drop` | Drops the packet |
| `count` | Counts matching packets into a named counter |
| `log` | Logs matching packets |
| `accept` | Continues, and applies whatever is set underneath |
| `accept` + `set dscp` | Marks the DSCP |
| `accept` + `set forwarding-class` | Assigns the forwarding class |
| `accept` + `set policer` | Applies a policer, which is also where a high PLP comes from |
| `accept` + `set local-tloc` or `local-tloc-list` | Prefers a local TLOC, with an optional `restrict` |
| `accept` + `set tloc` or `tloc-list` | Sends the traffic to a specific remote TLOC |
| `accept` + `set service` | Sends it through a service, either local or at a TLOC |
| `accept` + `set next-hop` | Sets a next hop |
| `accept` + `nat` | NAT, optionally through a pool or out VPN 0 |
| `accept` + `redirect-dns` | Redirects DNS to a host or address |
| `accept` + `cflowd` | Exports flow data, not available with deep packet inspection |
| `tcp-optimization` | TCP optimization for the flow |

The local TLOC and remote TLOC actions are the steering half of the policy, and they are
different operations: `local-tloc` keeps the flow on a local path and is how a site is told to
stay on its own internet circuit, while `tloc` hands the flow to a different site entirely. The
`restrict` option turns the preference into a requirement.

## Sequence types in the wizard

Manager builds data policy from four sequence types, and the type decides which matches and
actions are offered.

| Type | What it is for |
| --- | --- |
| Application Firewall | Application-based permit and drop |
| QoS | Marking, forwarding class and policing |
| Traffic Engineering | Path selection for the matching traffic |
| Custom | Anything the three typed sequences cannot express |

Cisco's rule is that several kinds of treatment for the same match condition need a custom
sequence, and that combining application, subnet and other matches in one sequence can push the
policy over the filter count: the error at that point reads `Filter count exceeded MAX (64)`.

## Order, default action and the edges

- Sequences run from the lowest number up, and the first match ends the evaluation for that
  packet.
- The default action for a data policy is drop. Cisco's command reference adds the nuance that
  matters: with no match-action sequences at all the default is to accept everything, and once
  at least one sequence exists the default becomes drop. A policy that is meant to filter one
  application and leave the rest alone needs its own accept rule at the end.
- A drop sequence can carry a counter and a log, which is the difference between "the policy is
  dropping it" and "something else is".
- The data policy is not where application-aware routing lives. It can steer on a static
  decision, and the SLA-driven version of steering is the AAR policy in the next topic.

## What to check

- `show sdwan policy service-path` with a source, destination and protocol, which reports the
  data policy name and sequence that matched and the drop reason when the answer is "dropped".
- The direction of the policy against the direction the traffic flows: `from-service` and
  `from-tunnel` are separate rules and a policy written for one does not cover the other.
- The counters on a drop sequence after a change, which say whether the rule is being hit at all
  before any question about why it is not working.
- The filter count before adding sequences to an existing policy, since the limit is per policy
  and the failure appears at apply time.
- The implicit ACLs on the tunnel interface, for traffic that disappears without a data policy
  counter moving: a service that is not allowed on the tunnel is dropped before the policy sees
  it.

## What I took from it

- Data policy is one object doing three jobs that used to be three: ACL, path selection and
  marking. The sequence model is what lets them share a match.
- The default is drop, and it changes meaning depending on whether the policy has any sequences.
  That single rule explains most of the "my policy blocked everything" and "my policy did
  nothing" cases.
- Local TLOC preference and remote TLOC are the two steering directions that matter: stay here,
  or go there. Everything else in steering is a variant of one of them.
- The 64 filter limit is a design constraint, not a bug to work around: a data policy that needs
  more is a policy that needs splitting by VPN list or by direction.

## Sources

Cisco, December 2026:

- [Cisco Catalyst SD-WAN Command Reference, "Configuration Commands" - the centralized data
 policy hierarchy with the action tree: count, drop, log, cflowd, tcp-optimization, and the
 accept branch with nat, redirect-dns, and the set options for dscp, forwarding-class,
 local-tloc, local-tloc-list, next-hop, policer, service, tloc, tloc-list and vpn; also the
 default action behavior with and without sequences](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/sdwan-cr-book/config-cmd.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Configure
 centralized policies" - the data policy sequence types (Application Firewall, QoS, Traffic
 Engineering, Custom), the match condition list as the wizard presents it, the note that
 several treatments for one match need a custom policy, the 64 filter limit and its error
 message, and the fragment caveat for port matching](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/sd-wan-centralized-policy/config-centralized-policies.html)
- [Policies Configuration Guide for vEdge Routers, Cisco SD-WAN Release 20, "Centralized
 Policy" - the match parameter table including destination region, packet length, PLP, TCP
 flag and ICMP message, and the from-service direction in the CLI form](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/vedge-20-x/policies-book/centralized-policy.html)
- [Policies Configuration Guide for vEdge Routers, Cisco SD-WAN Releases 19.1 to 19.3, "Data
 Policy" - the structural components of a centralized data policy, the policer parameters, the
 sequence and VPN list relationship, and the match and action tables](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/vedge/policies-book/data-policies.html)
