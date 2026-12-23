# Roadmap

Each topic is a single file in `notes/`, written from
Cisco documentation first, then corrected from a sandbox or a lab. I tick
a box only when the note is actually written, and I add its row to the README in the same
commit.

Starting point: I know nothing about Cisco Catalyst SD-WAN beyond the general idea.

## Part 1 - What SD-WAN is, and the control plane

- [x] 1. What SD-WAN is and why it appeared
- [x] 2. Architecture and the onboarding flow
- [x] 3. Certificates: root CA chain, controller certificates, device certificates
- [x] 4. Control connections in detail: DTLS vs TLS, ports, port hopping, NAT offsets
- [x] 5. OMP: TLOC routes, OMP routes, service routes
- [x] 6. Identity on the fabric: system IP, site ID, organization name, domain ID, colors
- [x] 7. VPNs and segmentation: VPN 0 as transport, service VPNs, VRF
- [x] 8. Overlay topologies: hub-and-spoke, full mesh, partial mesh, regional hub

## Part 2 - Provisioning and templates

- [x] 9. Configuration Groups vs feature templates vs CLI templates
- [x] 10. System settings in a template: system IP, site ID, org name, ports
- [x] 11. Transport and VPN interface templates: TLOC, color, allow-service
- [ ] 12. Service-side routing with OSPF
- [ ] 13. Service-side routing with BGP
- [ ] 14. Device variables and attaching a device to templates
- [ ] 15. Bootstrap files and Plug and Play onboarding
- [ ] 16. CLI templates and CLI add-on templates, and where they stop

## Part 3 - Policy

- [ ] 17. Policy framework: centralized vs local, control policy vs data policy
- [ ] 18. Control policy: TLOC lists, topology, preferred path
- [ ] 19. Data policy: matching traffic, steering, dropping
- [ ] 20. Application-aware routing and SLA classes
- [ ] 21. Direct Internet Access and security service insertion
- [ ] 22. QoS and adaptive QoS with the scheduler
- [ ] 23. Zone-based firewall and segmentation policy

## Part 4 - Data plane and security

- [ ] 24. IPsec tunnels: keys from OMP, rekey, why there is no IKE
- [ ] 25. BFD: sessions, timers, what it measures, what it does not
- [ ] 26. Sites behind NAT: traversal, port offsets, what breaks

## Part 5 - Troubleshooting

- [ ] 27. Troubleshooting order: certificates, then control connections, then OMP, then BFD, then data
- [ ] 28. Reading the show commands: control connections, local-properties, OMP peers
- [ ] 29. Alarms, events and logs in SD-WAN Manager
- [ ] 30. Common failures: wrong org name, clock skew, expired certificate, blocked ports
- [ ] 31. Reading a broken data path: OMP route present but no BFD session

## Part 6 - Automation

- [ ] 32. SD-WAN Manager API: authentication, token, and which API to use for what
- [ ] 33. Python with the catalystwan SDK: read devices and templates
- [ ] 34. Python: change a device variable and re-attach a template
- [ ] 35. Ansible with cisco.catalystwan: inventory, facts, template attach

## Troubleshooting notes

Written from lab sessions rather than from the reading plan, so they are numbered on their
own and indexed in the README.

- [x] 1. TLOC state up, BFD state down
- [x] 2. Port offset and port hopping are not the same thing
- [x] 3. A complete ARP entry is not proof the path is up
- [x] 4. A color change moves the BFD count, allow-service does not
