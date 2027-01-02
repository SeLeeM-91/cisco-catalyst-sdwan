# Cisco Catalyst SD-WAN notes

Notes on Cisco Catalyst SD-WAN: how each piece works, the commands that show it, and the
Cisco pages behind it. Sources are listed at the end of every note.

## Repository layout

| Path | What goes in it |
| --- | --- |
| `notes/` | One file per topic: how a piece works, what to check, and the Cisco documentation behind it. |
| `troubleshooting/` | One file per real problem: the symptom, what each command showed, the cause, and the Cisco pages behind it. |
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
| 12 | Service-side routing with OSPF | OSPF between the edge and the LAN, the template's areas, interfaces and timers, which OSPF routes OMP takes automatically and which need `advertise ospf external`, and how the LAN gets remote prefixes back | [notes/12-service-side-routing-with-ospf.md](notes/12-service-side-routing-with-ospf.md) |
| 13 | Service-side routing with BGP | BGP between the edge and the LAN routers, the three distances and why they decide whether a LAN route or an overlay route wins, the address family and neighbor fields, and the two lines that move a prefix in each direction | [notes/13-service-side-routing-with-bgp.md](notes/13-service-side-routing-with-bgp.md) |
| 14 | Device variables and attaching a device to templates | What a variable is and where its key comes from, the variables file with its three fixed columns, the Attach Devices workflow with preview and rollback, changing values after a push, optional rows, and the same idea on an Associated Devices page | [notes/14-device-variables-and-attaching.md](notes/14-device-variables-and-attaching.md) |
| 15 | Bootstrap files and Plug and Play onboarding | What a device has at power-on, the three onboarding paths, the PnP portal steps and the provisioning file, mode discovery and automatic IP address detection, the bootstrap file names and where they load from, generic bootstrap, and the file each mode change needs | [notes/15-bootstrap-and-plug-and-play.md](notes/15-bootstrap-and-plug-and-play.md) |
| 16 | CLI templates and CLI add-on templates, and where they stop | The three containers CLI text can live in, device configuration against intent mode, variables in a CLI template, the CLI add-on feature template and the CLI add-on profile, and the restrictions that decide what each one can carry | [notes/16-cli-templates-and-add-ons.md](notes/16-cli-templates-and-add-ons.md) |
| 17 | Policy framework: centralized vs local, control vs data | The two axes and the four combinations, the three building blocks of a centralized policy, control policy in and out on the Controller, centralized data policy and VPN membership, and localized route policy, ACLs and QoS | [notes/17-policy-framework.md](notes/17-policy-framework.md) |
| 18 | Control policy: TLOC lists, topology, preferred path | What a control policy may touch, the sequence and default-action rules, the match parameters on a route against on a TLOC, TLOC list preference as the preferred-path mechanism, the three wizard topologies, and a redirect through an intermediate site | [notes/18-control-policy.md](notes/18-control-policy.md) |
| 19 | Data policy: matching traffic, steering, dropping | Where a data policy runs and how it is scoped by VPN list and direction, the match conditions, the action tree with drop, counters, marking, local and remote TLOC steering and service insertion, the wizard sequence types, the 64 filter limit, and the default drop rule | [notes/19-data-policy.md](notes/19-data-policy.md) |
| 20 | Application-aware routing and SLA classes | The three parts of AAR, what BFD measures and how often, the SLA class parameters and the default thresholds, app probe classes, the action options including preferred color, strict and backup color, the positive-policy default, and how it interacts with a data policy | [notes/20-aar-and-sla.md](notes/20-aar-and-sla.md) |
| 21 | Direct Internet Access and security service insertion | The three exits from a branch, the two steps that make DIA work, the data policy form with nat use-vpn 0, the tracker and nat fallback, service chains with the hairpin and exit models and the restrict flag, and SIG tunnels built automatically or manually | [notes/21-dia-and-service-insertion.md](notes/21-dia-and-service-insertion.md) |

Status: started 2026, 21 of 35 topics written.

## Troubleshooting

Problems worth writing down: the symptom, the commands and what they showed, the cause,
and the Cisco documentation that explains it.

| # | Symptom | What it covers | Note |
| --- | --- | --- | --- |
| 1 | TLOC state up, BFD state down | Why the TLOC column stays up while the path is dead: local state against an end to end test, what does take a TLOC down, and the four commands to check in order | [troubleshooting/01-tloc-up-bfd-down.md](troubleshooting/01-tloc-up-bfd-down.md) |
| 2 | Port offset and port hopping confused | Why a port of 12366 cannot be an offset, the scope difference between a per-device offset and a per-TLOC hop, where both show in the output, and the symmetric NAT case that needs both | [troubleshooting/02-port-offset-vs-port-hopping.md](troubleshooting/02-port-offset-vs-port-hopping.md) |
| 3 | A complete ARP entry on a dead path | Why a resolved ARP entry and an attached CEF prefix survive a dead path, the four hour cache timer, what ping and BFD do that they do not, and why clearing the entry beats waiting for it to age out | [troubleshooting/03-arp-entry-not-proof-of-path.md](troubleshooting/03-arp-entry-not-proof-of-path.md) |
| 4 | A color change moves the BFD count, allow-service does not | Why removing bfd from allow-service changed nothing, why a color no other site shares took the sessions away, and why the device list stayed green through both | [troubleshooting/04-color-change-vs-allow-service.md](troubleshooting/04-color-change-vs-allow-service.md) |
