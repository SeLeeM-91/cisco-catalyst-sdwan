# Cisco Catalyst SD-WAN study notes

My own study notes and lab work for Cisco Catalyst SD-WAN. I am learning this from
zero, and I keep it here so I can see what I actually covered and
when.

This is not production configuration and it is not a course. It is what I understood
after reading the official Cisco documentation, Where a line here is wrong, the mistake is mine, not Cisco's.

## How I label where a fact came from

Every note marks where each claim came from, because these three things are not the
same and I do not want to mix them up:

- **Cisco docs** - read in Cisco's official documentation. The exact pages are linked
  at the end of each note.
- **DevNet sandbox** - seen in a Cisco DevNet SD-WAN sandbox session.
- **Own lab** - seen on equipment I run myself.


## Repository layout

| Path | What goes in it |
| --- | --- |
| `notes/` | One file per topic: how a piece works, what I checked, and the Cisco documentation I read for it. |
| `troubleshooting/` | One file per real problem: the symptom, what each command showed, the cause, and the Cisco pages behind it. |
| `configs/` | CLI configuration with comments, once I have a lab to run it on. |
| `automation/` | Python and Ansible against SD-WAN Manager, starting read-only. |
| `diagrams/` | One exported PNG per diagram, with its `.excalidraw` source next to it, so any diagram can be reopened and edited. |
| `ROADMAP.md` | The full ordered topic list, ticked off as each one is written. |

## Topics

Same order as `ROADMAP.md`. A row is added here in the same commit that adds the note,
so this table is the index of what is actually written.

### Part 1 - What SD-WAN is, and the control plane

| # | Topic | What it covers | Note |
| --- | --- | --- | --- |
| 1 | What SD-WAN is and why it appeared | The definition, the problems in a traditional MPLS WAN, backhauling to head office for SaaS, what SD-WAN actually changed, how the idea evolved, and Cisco's own path from Viptela to Catalyst SD-WAN | [notes/01-what-sdwan-is-and-why.md](notes/01-what-sdwan-is-and-why.md) |
| 2 | Architecture and the onboarding flow | The four components and what each one does not do, the planes, underlay and overlay, transport vs service side, control connections and ports, what OMP carries, and the step-by-step path from power-on to passing traffic | [notes/02-architecture-and-onboarding.md](notes/02-architecture-and-onboarding.md) |
| 3 | Certificates | What certificates actually do (identity, not encryption), the root chain, the three ways control components get signed, the two authorized lists, where an edge's own certificate comes from, and the commands and errors to check first | [notes/03-certificates.md](notes/03-certificates.md) |
| 4 | Control connections in detail | DTLS or TLS and how to switch it, what each control connection actually carries, the ports and why there is more than one, port hopping and when to turn it off, port offset under NAT, how many connections an edge builds, and the timers | [notes/04-control-connections.md](notes/04-control-connections.md) |
| 5 | OMP: TLOC routes, OMP routes and service routes | What each of the three route types carries, how a prefix resolves to a TLOC, why service routes stop at the controller, and the exact procedure for the two path limits that both default to 4 | [notes/05-omp-routes.md](notes/05-omp-routes.md) |
| 6 | Identity on the fabric | The system IP, site ID, organization name, domain ID and colors, what each one decides, and what breaks when two devices disagree | [notes/06-identity-on-the-fabric.md](notes/06-identity-on-the-fabric.md) |
| 7 | VPNs and segmentation | VPN 0 as the transport segment, VPN 512 as out-of-band management, the service VPNs, why a VPN is a VRF on IOS XE, the identifier carried in the packet, route leaking between segments, and the CLI to build and verify one | [notes/07-vpns-and-segmentation.md](notes/07-vpns-and-segmentation.md) |
| 8 | Overlay topologies | Full mesh as the default and what it costs in sessions, hub-and-spoke as a control policy rather than a protocol role, partial mesh through mesh regions, regional hubs and border routers, and where each is configured | [notes/08-overlay-topologies.md](notes/08-overlay-topologies.md) |
| 9 | Configuration Groups vs feature templates vs CLI templates | Feature templates as the building blocks and device templates as their consolidation, configuration groups and feature profiles as the newer reusable model, the three things called a CLI template, the overwrite rule, and which one to use when | [notes/09-configuration-groups-templates-cli.md](notes/09-configuration-groups-templates-cli.md) |
| 10 | System settings in a template | System IP and site ID as per-device variables, the organization name as a Manager setting that gets appended, port hopping and the port offset, the rest of the system fields, and where each lives in a device template against a configuration group | [notes/10-system-settings-in-a-template.md](notes/10-system-settings-in-a-template.md) |
| 11 | Transport and VPN interface templates | The transport interface in VPN 0 and the tunnel interface under it, the three parts of a TLOC and where each one is set, the color values and the private colors, allow-service and what a tunnel carries by default, GRE and IPsec encapsulation, and where the tunnel block sits in a configuration group against a device template | [notes/11-transport-and-vpn-interface-templates.md](notes/11-transport-and-vpn-interface-templates.md) |

Status: started 2026, 11 of 35 topics written.

## Troubleshooting

Problems I actually hit, written up the same way as the notes: the symptom, the commands
and what they showed, the cause, and the Cisco documentation that explains it.

| # | Symptom | What it covers | Note |
| --- | --- | --- | --- |
| 1 | TLOC state up, BFD state down | Why the TLOC column stays up while the path is dead: local state against an end to end test, what does take a TLOC down, and the four commands to check in order | [troubleshooting/01-tloc-up-bfd-down.md](troubleshooting/01-tloc-up-bfd-down.md) |
| 2 | Port offset and port hopping confused | Why a port of 12366 cannot be an offset, the scope difference between a per-device offset and a per-TLOC hop, where both show in the output, and the symmetric NAT case that needs both | [troubleshooting/02-port-offset-vs-port-hopping.md](troubleshooting/02-port-offset-vs-port-hopping.md) |
| 3 | A complete ARP entry on a dead path | Why a resolved ARP entry and an attached CEF prefix survive a dead path, the four hour cache timer, what ping and BFD do that they do not, and why clearing the entry beats waiting for it to age out | [troubleshooting/03-arp-entry-not-proof-of-path.md](troubleshooting/03-arp-entry-not-proof-of-path.md) |
| 4 | A color change moves the BFD count, allow-service does not | Why removing bfd from allow-service changed nothing, why a color no other site shares took the sessions away, and why the device list stayed green through both | [troubleshooting/04-color-change-vs-allow-service.md](troubleshooting/04-color-change-vs-allow-service.md) |
