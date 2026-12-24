# Topic 8: Overlay topologies: hub-and-spoke, full mesh, partial mesh, regional hub

**Source for this note:** Cisco documentation.

## The short version

A topology decides which sites may talk to which other sites directly. In SD-WAN it is not
a cabling decision, it is a routing decision: the Controller advertises routes, and a site
cannot send traffic to a destination it was never given a route for.

- **Full mesh** is the default. Every edge tries to build a tunnel to every other TLOC in
  the overlay.
- **Hub-and-spoke** sends everything through the hub sites. Spokes do not talk to each
  other.
- **Partial mesh** is anything in between: some sites meshed, others only through a hub.
- **Regional hub** is partial mesh with a name: sites mesh inside their region, and border
  routers carry traffic between regions.

The last three are enforced with a centralized control policy on the Controller. Nothing on
the edge changes.

## What a topology actually controls

Cisco's own wording for the default: WAN Edge routers attempt to build IPsec tunnels to all
other TLOCs in the overlay, which creates a full mesh. That is what an overlay does with no
policy at all: OMP advertises every reachable TLOC, and every edge builds a session to
every one of them.

So a topology is a filter on route advertisement. If a spoke never receives the route for
another spoke's prefix, it has no next hop to send traffic to, and the tunnel between them
is never used. That is the whole mechanism, and it is why changing the topology is a policy
change on the Controller rather than a change on any router.

The cost of leaving it at full mesh is arithmetic. Every edge builds a session to every
remote TLOC, so a site with two transports and 50 peers that also have two transports each
is 2 x 2 x 50 = 200 sessions on that one device. That is the same multiplication that
produced the BFD count in the earlier notes, and it is why Cisco points to hub-and-spoke or
partial mesh as the way to limit tunnel scale at branch sites.

## Full mesh

What it is: every edge reaches every other edge directly, one IPsec tunnel per TLOC pair.

What it buys:

- The shortest path between any two sites, which matters for east-west traffic between
  branches, voice between them, and anything that cannot afford a detour.
- No dependence on a hub's capacity or availability for site-to-site traffic.
- No policy to design and maintain.

What it costs:

- The session count above, on every device, which is what limits how many branches a
  platform can carry.
- Every device needs to hold every prefix in the overlay in its routing table.

It is the right default for a small or medium deployment, and the wrong one for a network
with hundreds of branches.

## Hub-and-spoke

What it is, in Cisco's words: devices at the branches and remote offices connect directly to
specific devices and do not create tunnels to other devices, and communication happens
through the configured hubs.

The hub is not a special protocol role. It is a site list in a control policy: the policy
says which sites are hubs and which are spokes, and the Controller then advertises hub
routes to the spokes but not spoke routes to other spokes. A spoke that has two hubs gets
both hubs' routes and can fail over between them, which is why hub redundancy is a design
question rather than a protocol one.

What it buys:

- Tunnel scale. A spoke with 2 TLOCs builds sessions to the hub TLOCs only, not to every
  other branch, so the branch platform size stops being a function of how many branches
  exist.
- A natural place for centralized services and inspection: everything passes the hub, so
  the firewall, the proxy and the DIA policy all live in one place.
- A smaller routing table on the branch.

What it costs:

- Trombone. Spoke to spoke traffic goes spoke, hub, spoke, which adds latency and puts load
  on the hub's data path.
- The hub becomes a capacity and failure point for all inter-spoke traffic, so it needs
  bandwidth planning and a redundant second hub.
- Traffic that could have gone straight across the internet now crosses the hub's
  transports, which can double the transport cost on those flows.

## Partial mesh and mesh regions

Partial mesh is the practical middle: mesh the sites that genuinely talk to each other, and
send everything else through a hub. The usual shape is regional, a full mesh inside each
region and hubs between them.

In Manager this is the **Mesh** topology, which is built out of mesh regions: you name a
region, pick the site list that belongs to it, and pick the VPN list the topology applies to.
A site that is not in any mesh region still reaches the mesh through the hub sites.

Anything that the hub-and-spoke and mesh forms cannot express is done with a **Custom
Control** topology, which is a route or TLOC policy: inbound and outbound site lists, a
level of Sites or Regions, a role of Border or Edge, and numbered match and action rules. The
inbound list is what the Controller accepts from those sites, the outbound list is what it
sends to them, which is the same filtering idea as above but expressed as explicit rules.

## Regional hubs and multi-region

Once a network is large enough, the region becomes the unit. Cisco's description: a
multi-regional design groups WAN Edge routers within regions, border routers connect to
other regions, and intra-region TLOCs are not advertised across regional boundaries. A
branch in one region therefore never builds a tunnel to a branch in another region, and the
border routers are the only devices that carry inter-region traffic.

That is the same idea as hub-and-spoke, applied at two levels at once: border routers are
the hubs between regions, and the region itself can be fully meshed inside. It is what the
Multi-Region Fabric feature formalizes.

Two release facts that belong with it: the Topology feature arrived in Cisco IOS XE Catalyst
SD-WAN Release 17.12.1a and Manager 20.12.1, region support in a topology policy arrived in
17.15.1a and 20.15.1, and adding devices to a topology by tag arrived in 17.18.1a and
20.18.1. On a release before 17.12.1a, hub-and-spoke is built by hand as a control policy
rather than through the topology wizard.

## Where it is configured

Two places in Manager, depending on the release:

- **Configuration > Policies > Centralized Policy**, then through the wizard to the
  **Configure Topology and VPN Membership** step. There are three choices: Hub-and-Spoke,
  Mesh, and Custom Control. Hub-and-Spoke takes hub site lists and spoke site lists and a
  VPN. Mesh takes mesh regions, each with a site list, plus a VPN list. Custom Control takes
  the inbound and outbound site or region lists and the rules.
- **Configuration > Topology** (Policy Groups, from 17.12.1a): create a topology, then add a
  Hub and Spoke, Mesh or Custom topology to it, then activate it.

Both end up as a policy on the Controller, which is the device that decides what each edge
is told.

## What I would check

- On the Controller, the policy itself: it is the Controller's configuration that carries
  the topology, so that is where a missing or unactivated policy shows.
- On a spoke, `show sdwan omp routes` for a prefix that lives behind another spoke. If the
  topology is working, that prefix is not there at all; if it is there, the policy is not
  doing what it says it should.
- On a spoke, `show sdwan bfd sessions` for the peer count. In hub-and-spoke it should be
  the hub TLOCs and nothing else, and a branch that still has sessions to every other branch
  is still in full mesh whatever the policy says.
- On the hub, the same two commands the other way round, plus the interface counters, since
  every inter-spoke flow now crosses it.

## What I took from it

- Topology is routing, not cabling. Nothing about the underlay changes; what changes is
  which routes the Controller hands out.
- Full mesh is the absence of a decision, and it is a decision with a session count attached
  to it.
- Hub-and-spoke is a scale tool first and a security tool second. The inspection argument is
  real, but the reason it exists in most designs is that branch platforms cannot hold
  sessions to every other branch.
- Partial mesh is not a third protocol. It is the same site lists and rules, arranged so that
  the sites that talk stay direct and the rest go through a hub.
- A regional design is hub-and-spoke applied twice, and the border routers are the hubs.

## Sources

Cisco documentation, December 2026:

- [Cisco Catalyst SD-WAN Getting Started Guide, "Define network topology, transport circuits,
 and controller hosting model" - the default full mesh, hub-and-spoke and partial mesh
 enforced by centralized control policies or tunnel groups to limit tunnel scale, and the
 multi-regional design with border routers](https://www.cisco.com/c/en/us/customer-success/cisco-catalyst-sd-wan/getting-started-guide/define-network-topology-transport-circuits-and-controller-hosting-model.html)
- [Policy Groups Configuration Guide, Cisco IOS XE Catalyst SD-WAN Release 17.x, "Topology" -
 the three topology types, the hub-and-spoke definition, the mesh definition, the custom
 topology attributes, the feature history and the Configuration > Topology path](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/Policy-Groups/policy-groups/m-topology.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Release 26.x and Later, "Configure
 centralized policies" - the Configure Topology and VPN Membership step, the hub and spoke
 site lists, the mesh regions and the VPN list](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/sd-wan-centralized-policy/config-centralized-policies.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Cisco IOS XE Release 17.x,
 "Centralized Policy" - the same wizard steps for the 17.x Manager, including the Custom
 Control (Route & TLOC) topology](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/centralized-policy.html)
