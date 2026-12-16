# Topic 2: Architecture and the onboarding flow

**Source for this note:** Cisco documentation only.


## What I want to be able to answer after this

- What each of the four components does, and what it does not do.
- How a new router gets into the fabric, in order, from power-on to passing traffic.
- Which protocol and port carries the control plane, and which carries the user traffic.
- Where to look first when a device will not join.

## 1. Four planes instead of one

In a normal routed WAN every router holds its own routing and policy decisions, so the
control plane is spread over every device. Cisco's own comparison says the legacy model
is a distributed control plane: every node is configured with routing and security
rules, and policy decisions sit at every hop. That is what makes a big WAN slow to
change.

Catalyst SD-WAN splits it:

| Plane | What it does | Where it lives |
| --- | --- | --- |
| Management | Templates, policies, software upgrades, monitoring | SD-WAN Manager |
| Orchestration | Authenticates a device, then points it at the Manager and the Controllers | SD-WAN Validator |
| Control | Learns routes from edges, applies policy, tells edges what to reach | SD-WAN Controller, using OMP |
| Data | Carries the actual packets, encrypted, edge to edge | WAN Edge devices |

The point that took me a minute: the Controller never carries user traffic. It only
tells the edges how to reach each other. After that, the two edges build their own
tunnel and send packets directly. So a site-to-site flow does not pass through the
Controller, and a Controller failure does not stop existing tunnels from forwarding.

```mermaid
flowchart LR
 subgraph MGMT["Management plane"]
 M["SD-WAN<br/>Manager:<br/>templates,<br/>policy authoring,<br/>upgrades,<br/>monitoring"]
 end
 subgraph ORCH["Orchestration plane"]
 V["SD-WAN<br/>Validator:<br/>authentication<br/>and redirection<br/>only"]
 end
 subgraph CTRL["Control plane"]
 C["SD-WAN<br/>Controller:<br/>OMP, overlay<br/>routes, policy<br/>distribution"]
 end
 subgraph DATA["Data plane"]
 A["WAN Edge A<br/>Site A"]
 B["WAN Edge B<br/>Site B"]
 A <-.->|"IPsec tunnel, user traffic; BFD measures it"| B
 end
 M -->|"configuration"| A
 M -->|"configuration"| B
 C <-->|"OMP routes, TLOCs, keys, policy"| A
 C <-->|"OMP routes, TLOCs, keys, policy"| B
 V -.->|"authenticate, then redirect"| A
 V -.->|"authenticate, then redirect"| B
```

Cisco describes these as separate planes rather than one plane split up: the Validator
makes up the orchestration plane, the Manager makes up the management plane, the
Controllers make up the control plane, and the edges sit in the data plane. The Solution
Overview takes the shorter view and talks about two planes, data and control, then notes
that some discussions divide the control plane into a management plane and an
orchestration plane. Either way the components sit where the table says. Putting the
Validator in the control plane is the mistake to avoid, because onboarding is a different
job from routing.

*(Cisco docs - Control Components Certificates and Authorized Serial Number File
Prescriptive Deployment Guide, "Define: About the Solution"; Solution Overview, "Network
planes in Cisco Catalyst SD-WAN")*

## 2. The four components

### SD-WAN Manager (was vManage)

The central management system. Dashboards, provisioning, configuration templates,
policy authoring, license management, software upgrade. It talks to devices and
Controllers over secure connections.

What it does **not** do: it is not in the data path, and it is not the routing brain.
A Manager outage costs me configuration and visibility, not forwarding.

### SD-WAN Controller (was vSmart)

The control plane. It forms secure control connections with edge routers, exchanges
routes, next hops, keys and policy over OMP, and sends reachability back to the edges.
It is what makes a hub-and-spoke, a full mesh, or a per-VPN topology possible without
configuring every edge-to-edge relationship by hand.

What it does **not** do: no user traffic. Also, it does not push configuration - that is
Manager's job.

### SD-WAN Validator (was vBond)

The front door. It authenticates a device that is trying to join, and then tells it the
addresses of the Controllers and the Manager. It also announces the new device to the
Controllers.

What it does **not** do: it is not in the data path and it is not a permanent peer. An
edge connects to the Validator, gets authenticated and redirected, and then tears that
connection down. Manager and Controllers, on the other hand, keep a permanent control
connection to the Validator.

### WAN Edge (cEdge / vEdge)

The routers at branches, campuses, data centers and clouds. They build the IPsec
tunnels, forward the traffic, run OSPF or BGP on the service side, and apply the policy
they were given. This is where the real work happens.

```mermaid
flowchart LR
    subgraph SITE["One branch site"]
        direction TB
        WAN["VPN 0, transport side<br/>transport interfaces, TLOCs,<br/>control connections, tunnels"]
        EDGE["WAN Edge router"]
        LAN["Service VPN<br/>LAN interfaces, OSPF or BGP,<br/>user traffic"]
        LAN --- EDGE --- WAN
    end
    WAN -->|"underlay: internet, MPLS, LTE"| UP(("WAN"))
```

| Component | Old name | Plane | In the data path? | Permanent peer of an edge? |
| --- | --- | --- | --- | --- |
| SD-WAN Manager | vManage | Management | No | Yes (control connection) |
| SD-WAN Controller | vSmart | Control | No | Yes (control connection) |
| SD-WAN Validator | vBond | Orchestration | No | No, transient |
| WAN Edge | vEdge / cEdge | Data | Yes | It is the edge |


## 3. Underlay, overlay, transport side, service side

Four words that get mixed up:

- **Underlay** - the real transports: internet, MPLS, broadband, LTE, cloud
 connectivity. Whatever the provider sells me.
- **Overlay** - the tunnels I build on top of the underlay. In Catalyst SD-WAN these are
 normally IPsec, with GRE also supported. The overlay hides which transport a packet
 actually used.
- **Transport side** - the WAN-facing side of an edge router. It lives in **VPN 0**,
 also called the transport VPN. Control connections and the tunnels themselves are
 built from here.
- **Service side** - the LAN-facing side, where users and servers are. This uses VPNs
 1 to 65527.

That VPN 0 / service VPN split is the thing I need to remember for troubleshooting:
if a device cannot join the fabric, I am looking at VPN 0, not at a service VPN. If a
user cannot reach a server at another site, I am looking at a service VPN, the OMP
routes for that VPN, and the BFD sessions carrying it.

```mermaid
flowchart LR
    subgraph EDGE["WAN Edge"]
        T["VPN 0<br/>transport VPN<br/>TLOCs, control connections"]
        S1["Service VPN 10<br/>users"]
        S2["Service VPN 20<br/>servers"]
    end
    T --- INET(("Internet"))
    T --- MPLS(("MPLS"))
    S1 --- SW1["LAN switch, users"]
    S2 --- SW2["LAN switch, servers"]
```

*(Cisco docs - Solution Overview, "Underlay and overlay networks" and "Transport side and
service side")*

## 4. The control connections

An edge router talks to the three controllers over encrypted control connections. On
these connections it learns where the Controllers are, receives its configuration from
Manager, and receives policy and routes from the Controllers.

Who connects to whom:

- Manager and Controller each keep a **permanent** control connection to the Validator.
 Every core (up to 8) on Manager and Controller makes its own connection.
- An edge makes a **transient** connection to the Validator, then drops it.
- An edge keeps control connections to **every** Controller, and to Manager. It connects
 to only one core of each Manager and Controller device.
- Only one control connection exists between Controllers, and one between Managers.

```mermaid
flowchart TB
 VB["Validator<br/>UDP 12346"]
 VM["Manager<br/>cores 0-7"]
 VS1["Controller 1"]
 VS2["Controller 2"]
 subgraph SA["Site A"]
 EA["WAN Edge A<br/>2 transports"]
 end
 subgraph SB["Site B"]
 EB["WAN Edge B<br/>2 transports"]
 end
 VM -->|"permanent, per core"| VB
 VS1 -->|"permanent, per core"| VB
 VS2 -->|"permanent, per core"| VB
 VS1 ---|"one control connection between the two controllers"| VS2
 EA -.->|"1. transient, authenticate"| VB
 EB -.->|"1. transient, authenticate"| VB
 EA -->|"2. control connection"| VM
 EB -->|"2. control connection"| VM
 EA -->|"2. control connection"| VS1
 EB -->|"2. control connection"| VS1
 EA -->|"2. control connection"| VS2
 EB -->|"2. control connection"| VS2
```

So the count I should expect on an edge is roughly: number of TLOCs x (number of
Controllers + 1 Manager). With two transports and two Controllers that is 6, plus
whatever the Validator handshake briefly added.

### Ports

By default the control connections are **DTLS over UDP**. TLS over TCP is possible for
Manager and Controller, but **Validator connections are always DTLS**.

| Connection | Port |
| --- | --- |
| Anything to Validator | UDP 12346 |
| Edge to Manager/Controller, DTLS | dest UDP 12346 for core0, then 12446, 12546, 12646 ... 13046 for cores 1-7 |
| Edge to Manager/Controller, TLS | dest TCP 23456 for core0, then 23556 ... 24156 for cores 1-7 |
| Edge source port, DTLS | 12346, port-hopping to 12366, 12386, 12406, 12426, all shifted by the configured offset |
| Edge to edge, IPsec | same UDP ports as DTLS |

Two details that matter in the field:

- **Port hopping.** The edge tries 12346, then 12366, 12386, 12406, 12426, then back to
 12346. It is on by default on edges and off by default on controllers, and Cisco says
 keep it off on controllers.
- **Port offset.** If several edges sit behind the same NAT device and share a public
 IP, they will collide on the same source port. Setting a different offset per edge
 (0-19) makes the source ports different and deterministic. Default offset is 0.

*(Cisco docs - Design Guide, "Control Connections" and "Firewall Port Considerations";
Onboarding Guide, "Ports used by Cisco vEdge Devices")*

## 5. What OMP actually carries

OMP runs over the control connection between an edge and a Controller. It carries four
kinds of information:

1. **OMP routes [vRoutes]** - the prefixes the edge learned locally from connected, static, BGP
 and OSPF, with the attributes that go with them.
2. **TLOC routes** - where each transport endpoint is. A TLOC is identified by three
 things: **system IP + color + encapsulation**. The system IP is a loopback-style
 identity for the device, the color says which transport it is (`biz-internet`,
 `public-internet`, `mpls`, `lte` and so on), and the encapsulation is normally IPsec or GRE.
3. **Service routes** - services reachable in the fabric, such as a firewall or a
 service node.
4. **Keys and policy** - each edge generates encryption keys per transport, sends them to
 the Controllers, and the Controllers hand them to the right peers according to
 policy. That is why there is no per-pair IKE negotiation between every edge in the
 fabric.

```mermaid
flowchart LR
    subgraph A["Site A"]
        EA["Edge A<br/>system IP 10.0.0.1<br/>TLOC: 10.0.0.1, biz-internet, ipsec"]
        PA["Prefix 192.168.10.0/24<br/>in VPN 10"]
        PA --- EA
    end
    subgraph B["Site B"]
        EB["Edge B<br/>system IP 10.0.0.2"]
    end
    VS["Controller"]
    EA -->|"1. advertises OMP route<br/>plus its TLOC"| VS
    VS -->|"2. applies policy,<br/>advertises to B"| EB
    EA <==>|"3. IPsec tunnel built from<br/>the TLOC information"| EB
```

OMP is also how a topology gets built. The Controller takes the routes and TLOCs it
received, applies centralized policy, and advertises the result back out. Hub-and-spoke
is not a design of physical links; it is OMP routes being filtered so spokes only see
the hub.

*(Cisco docs - Solution Overview, "Overlay Management Protocol" and "Security";
Terminology page for TLOC)*

## 6. The onboarding flow, step by step

This is the part I most wanted written down, because "it will not come up" is the most
common first problem and the sequence tells me where to look.

### What has to exist before a device can join

1. A **root CA chain** on the controllers and on the device. Cisco's own chain, or my
 enterprise CA.
2. An **authorized device list** (the serial number file) installed on the Validator and
 on the Controllers. This is what lets them recognize a device as mine.
3. A matching **organization name** everywhere. It is inside the certificates, and it is
 compared.
4. On the device: an initial configuration with at least the **Validator's IP address or
 DNS name**, its own system IP, site ID, organization name, and a transport interface
 in VPN 0 that can reach the Validator.

### The sequence

```mermaid
sequenceDiagram
    autonumber
    participant E as WAN Edge
    participant V as Validator
    participant C as Controller
    participant M as Manager
    E->>V: DTLS to UDP 12346
    Note over E,V: mutual authentication in parallel
    V->>E: certificate with organization name
    E->>E: compare org name, verify signature against root CA
    V->>E: 256-bit random challenge
    E->>V: serial, chassis, board ID cert, signed challenge
    V->>V: check serial file, verify signature and board ID cert
    V->>E: Controller IPs and serial numbers
    V->>C: announce the new device
    Note over E,V: if the edge is behind NAT, each side is asked to start the session
    E->>V: tear down the connection
    E->>M: control connection, receives full configuration
    E->>C: control connection, OMP routes and policy
    Note over E: builds IPsec tunnels to peers, BFD starts measuring
```

In words:

1. The device boots, applies its initial configuration, and opens an encrypted **DTLS
 connection to the Validator** on UDP 12346. RSA secures the connection; each side
 generated an RSA key pair at boot.
2. Both sides authenticate **in parallel**.
 - The device authenticates the Validator: it reads the organization name out of the
 Validator's certificate and compares it with its own. If they differ, the
 connection is torn down. It then checks the certificate signature against the root
 CA chain. If that fails, the connection is torn down.
 - The Validator authenticates the device: it sends a 256-bit random challenge. The
 device answers with its serial number, chassis number, board ID certificate, and the
 signed challenge. The Validator checks the serial and chassis against its authorized
 device list, verifies the signature with the device's public key, and validates the
 board ID certificate against the root CA.
3. The Validator sends the device the **Controller IP addresses** (public, or NAT-mapped
 private and public with ports) and the **authorized Controller serial numbers**. If
 the device is behind NAT, it also asks it to start the session with the Controller.
4. The Validator tells the **Controller** about the new device, and, if the device is
 behind NAT, asks the Controller to start a session with it.
5. The device **tears down** the connection to the Validator. From here on the Validator
 is out of the picture.
6. The device builds **control connections to Manager and to the Controllers**. It
 receives its full configuration from Manager, and its policy and routes from the
 Controllers over OMP.
7. With the routes, TLOCs and keys in hand, the device builds **IPsec tunnels** to the
 other edges that policy says it may reach, and **BFD** starts measuring those tunnels
 for loss, latency and jitter.

The one-liner: **Validator authenticates and redirects, Manager configures, Controller
routes, edges forward.**

*(Cisco docs - Onboarding Guide, "Automated Bring-Up Sequence" and "Authentication
between Cisco SD-WAN Validator and a WAN edge device"; Solution Overview, "Data plane")*

## 7. What I can check on a device

These are the commands I expect to use first.

| Command | What I want from it |
| --- | --- |

**Source for this note:** Cisco documentation only.


## What I want to be able to answer after this

- What each of the four components does, and what it does not do.
- How a new router gets into the fabric, in order, from power-on to passing traffic.
- Which protocol and port carries the control plane, and which carries the user traffic.
- Where to look first when a device will not join.

## 1. Four planes instead of one

In a normal routed WAN every router holds its own routing and policy decisions, so the
control plane is spread over every device. Cisco's own comparison says the legacy model
is a distributed control plane: every node is configured with routing and security
rules, and policy decisions sit at every hop. That is what makes a big WAN slow to
change.

Catalyst SD-WAN splits it:

| Plane | What it does | Where it lives |
| --- | --- | --- |
| Management | Templates, policies, software upgrades, monitoring | SD-WAN Manager |
| Orchestration | Authenticates a device, then points it at the Manager and the Controllers | SD-WAN Validator |
| Control | Learns routes from edges, applies policy, tells edges what to reach | SD-WAN Controller, using OMP |
| Data | Carries the actual packets, encrypted, edge to edge | WAN Edge devices |

The point that took me a minute: the Controller never carries user traffic. It only
tells the edges how to reach each other. After that, the two edges build their own
tunnel and send packets directly. So a site-to-site flow does not pass through the
Controller, and a Controller failure does not stop existing tunnels from forwarding.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 400
---
flowchart TB
 subgraph CTRL["Control plane"]
 C["SD-WAN Controller<br/>OMP, overlay routes<br/>policy distribution"]
 end
 subgraph ORCH["Orchestration plane"]
 V["SD-WAN Validator<br/>authentication and<br/>redirection only"]
 end
 subgraph MGMT["Management plane"]
 M["SD-WAN Manager<br/>templates, policy authoring<br/>upgrades, monitoring"]
 end
 subgraph DATA["Data plane"]
 direction LR
 A["WAN Edge A<br/>Site A"]
 B["WAN Edge B<br/>Site B"]
 A <-.->|"IPsec tunnel, user traffic; BFD measures it"| B
 end
 M -->|"configuration"| A
 M -->|"configuration"| B
 C <-->|"OMP routes, TLOCs, keys, policy"| A
 C <-->|"OMP routes, TLOCs, keys, policy"| B
 V -.->|"authenticate, then redirect"| A
 V -.->|"authenticate, then redirect"| B
```

Cisco describes these as separate planes rather than one plane split up: the Validator
makes up the orchestration plane, the Manager makes up the management plane, the
Controllers make up the control plane, and the edges sit in the data plane. The Solution
Overview takes the shorter view and talks about two planes, data and control, then notes
that some discussions divide the control plane into a management plane and an
orchestration plane. Either way the components sit where the table says. Putting the
Validator in the control plane is the mistake to avoid, because onboarding is a different
job from routing.

*(Cisco docs - Control Components Certificates and Authorized Serial Number File
Prescriptive Deployment Guide, "Define: About the Solution"; Solution Overview, "Network
planes in Cisco Catalyst SD-WAN")*

## 2. The four components

### SD-WAN Manager (was vManage)

The central management system. Dashboards, provisioning, configuration templates,
policy authoring, license management, software upgrade. It talks to devices and
Controllers over secure connections.

What it does **not** do: it is not in the data path, and it is not the routing brain.
A Manager outage costs me configuration and visibility, not forwarding.

### SD-WAN Controller (was vSmart)

The control plane. It forms secure control connections with edge routers, exchanges
routes, next hops, keys and policy over OMP, and sends reachability back to the edges.
It is what makes a hub-and-spoke, a full mesh, or a per-VPN topology possible without
configuring every edge-to-edge relationship by hand.

What it does **not** do: no user traffic. Also, it does not push configuration - that is
Manager's job.

### SD-WAN Validator (was vBond)

The front door. It authenticates a device that is trying to join, and then tells it the
addresses of the Controllers and the Manager. It also announces the new device to the
Controllers.

What it does **not** do: it is not in the data path and it is not a permanent peer. An
edge connects to the Validator, gets authenticated and redirected, and then tears that
connection down. Manager and Controllers, on the other hand, keep a permanent control
connection to the Validator.

### WAN Edge (cEdge / vEdge)

The routers at branches, campuses, data centers and clouds. They build the IPsec
tunnels, forward the traffic, run OSPF or BGP on the service side, and apply the policy
they were given. This is where the real work happens.

```mermaid
flowchart LR
    subgraph SITE["One branch site"]
        direction TB
        WAN["VPN 0, transport side<br/>transport interfaces, TLOCs,<br/>control connections, tunnels"]
        EDGE["WAN Edge router"]
        LAN["Service VPN<br/>LAN interfaces, OSPF or BGP,<br/>user traffic"]
        LAN --- EDGE --- WAN
    end
    WAN -->|"underlay: internet, MPLS, LTE"| UP(("WAN"))
```

| Component | Old name | Plane | In the data path? | Permanent peer of an edge? |
| --- | --- | --- | --- | --- |
| SD-WAN Manager | vManage | Management | No | Yes (control connection) |
| SD-WAN Controller | vSmart | Control | No | Yes (control connection) |
| SD-WAN Validator | vBond | Orchestration | No | No, transient |
| WAN Edge | vEdge / cEdge | Data | Yes | It is the edge |


## 3. Underlay, overlay, transport side, service side

Four words that get mixed up:

- **Underlay** - the real transports: internet, MPLS, broadband, LTE, cloud
 connectivity. Whatever the provider sells me.
- **Overlay** - the tunnels I build on top of the underlay. In Catalyst SD-WAN these are
 normally IPsec, with GRE also supported. The overlay hides which transport a packet
 actually used.
- **Transport side** - the WAN-facing side of an edge router. It lives in **VPN 0**,
 also called the transport VPN. Control connections and the tunnels themselves are
 built from here.
- **Service side** - the LAN-facing side, where users and servers are. This uses VPNs
 1 to 65527.

That VPN 0 / service VPN split is the thing I need to remember for troubleshooting:
if a device cannot join the fabric, I am looking at VPN 0, not at a service VPN. If a
user cannot reach a server at another site, I am looking at a service VPN, the OMP
routes for that VPN, and the BFD sessions carrying it.

```mermaid
flowchart LR
    subgraph EDGE["WAN Edge"]
        T["VPN 0<br/>transport VPN<br/>TLOCs, control connections"]
        S1["Service VPN 10<br/>users"]
        S2["Service VPN 20<br/>servers"]
    end
    T --- INET(("Internet"))
    T --- MPLS(("MPLS"))
    S1 --- SW1["LAN switch, users"]
    S2 --- SW2["LAN switch, servers"]
```

*(Cisco docs - Solution Overview, "Underlay and overlay networks" and "Transport side and
service side")*

## 4. The control connections

An edge router talks to the three controllers over encrypted control connections. On
these connections it learns where the Controllers are, receives its configuration from
Manager, and receives policy and routes from the Controllers.

Who connects to whom:

- Manager and Controller each keep a **permanent** control connection to the Validator.
 Every core (up to 8) on Manager and Controller makes its own connection.
- An edge makes a **transient** connection to the Validator, then drops it.
- An edge keeps control connections to **every** Controller, and to Manager. It connects
 to only one core of each Manager and Controller device.
- Only one control connection exists between Controllers, and one between Managers.

```mermaid
flowchart TB
 VB["Validator<br/>UDP 12346"]
 VM["Manager<br/>cores 0-7"]
 VS1["Controller 1"]
 VS2["Controller 2"]
 subgraph SA["Site A"]
 EA["WAN Edge A<br/>2 transports"]
 end
 subgraph SB["Site B"]
 EB["WAN Edge B<br/>2 transports"]
 end
 VM -->|"permanent, per core"| VB
 VS1 -->|"permanent, per core"| VB
 VS2 -->|"permanent, per core"| VB
 VS1 ---|"one control connection between the two controllers"| VS2
 EA -.->|"1. transient, authenticate"| VB
 EB -.->|"1. transient, authenticate"| VB
 EA -->|"2. control connection"| VM
 EB -->|"2. control connection"| VM
 EA -->|"2. control connection"| VS1
 EB -->|"2. control connection"| VS1
 EA -->|"2. control connection"| VS2
 EB -->|"2. control connection"| VS2
```

So the count I should expect on an edge is roughly: number of TLOCs x (number of
Controllers + 1 Manager). With two transports and two Controllers that is 6, plus
whatever the Validator handshake briefly added.

### Ports

By default the control connections are **DTLS over UDP**. TLS over TCP is possible for
Manager and Controller, but **Validator connections are always DTLS**.

| Connection | Port |
| --- | --- |
| Anything to Validator | UDP 12346 |
| Edge to Manager/Controller, DTLS | dest UDP 12346 for core0, then 12446, 12546, 12646 ... 13046 for cores 1-7 |
| Edge to Manager/Controller, TLS | dest TCP 23456 for core0, then 23556 ... 24156 for cores 1-7 |
| Edge source port, DTLS | 12346, port-hopping to 12366, 12386, 12406, 12426, all shifted by the configured offset |
| Edge to edge, IPsec | same UDP ports as DTLS |

Two details that matter in the field:

- **Port hopping.** The edge tries 12346, then 12366, 12386, 12406, 12426, then back to
 12346. It is on by default on edges and off by default on controllers, and Cisco says
 keep it off on controllers.
- **Port offset.** If several edges sit behind the same NAT device and share a public
 IP, they will collide on the same source port. Setting a different offset per edge
 (0-19) makes the source ports different and deterministic. Default offset is 0.

*(Cisco docs - Design Guide, "Control Connections" and "Firewall Port Considerations";
Onboarding Guide, "Ports used by Cisco vEdge Devices")*

## 5. What OMP actually carries

OMP runs over the control connection between an edge and a Controller. It carries four
kinds of information:

1. **OMP routes [vRoutes]** - the prefixes the edge learned locally from connected, static, BGP
 and OSPF, with the attributes that go with them.
2. **TLOC routes** - where each transport endpoint is. A TLOC is identified by three
 things: **system IP + color + encapsulation**. The system IP is a loopback-style
 identity for the device, the color says which transport it is (`biz-internet`,
 `public-internet`, `mpls`, `lte` and so on), and the encapsulation is normally IPsec or GRE.
3. **Service routes** - services reachable in the fabric, such as a firewall or a
 service node.
4. **Keys and policy** - each edge generates encryption keys per transport, sends them to
 the Controllers, and the Controllers hand them to the right peers according to
 policy. That is why there is no per-pair IKE negotiation between every edge in the
 fabric.

```mermaid
flowchart LR
    subgraph A["Site A"]
        EA["Edge A<br/>system IP 10.0.0.1<br/>TLOC: 10.0.0.1, biz-internet, ipsec"]
        PA["Prefix 192.168.10.0/24<br/>in VPN 10"]
        PA --- EA
    end
    subgraph B["Site B"]
        EB["Edge B<br/>system IP 10.0.0.2"]
    end
    VS["Controller"]
    EA -->|"1. advertises OMP route<br/>plus its TLOC"| VS
    VS -->|"2. applies policy,<br/>advertises to B"| EB
    EA <==>|"3. IPsec tunnel built from<br/>the TLOC information"| EB
```

OMP is also how a topology gets built. The Controller takes the routes and TLOCs it
received, applies centralized policy, and advertises the result back out. Hub-and-spoke
is not a design of physical links; it is OMP routes being filtered so spokes only see
the hub.

*(Cisco docs - Solution Overview, "Overlay Management Protocol" and "Security";
Terminology page for TLOC)*

## 6. The onboarding flow, step by step

This is the part I most wanted written down, because "it will not come up" is the most
common first problem and the sequence tells me where to look.

### What has to exist before a device can join

1. A **root CA chain** on the controllers and on the device. Cisco's own chain, or my
 enterprise CA.
2. An **authorized device list** (the serial number file) installed on the Validator and
 on the Controllers. This is what lets them recognize a device as mine.
3. A matching **organization name** everywhere. It is inside the certificates, and it is
 compared.
4. On the device: an initial configuration with at least the **Validator's IP address or
 DNS name**, its own system IP, site ID, organization name, and a transport interface
 in VPN 0 that can reach the Validator.

### The sequence

```mermaid
sequenceDiagram
    autonumber
    participant E as WAN Edge
    participant V as Validator
    participant C as Controller
    participant M as Manager
    E->>V: DTLS to UDP 12346
    Note over E,V: mutual authentication in parallel
    V->>E: certificate with organization name
    E->>E: compare org name, verify signature against root CA
    V->>E: 256-bit random challenge
    E->>V: serial, chassis, board ID cert, signed challenge
    V->>V: check serial file, verify signature and board ID cert
    V->>E: Controller IPs and serial numbers
    V->>C: announce the new device
    Note over E,V: if the edge is behind NAT, each side is asked to start the session
    E->>V: tear down the connection
    E->>M: control connection, receives full configuration
    E->>C: control connection, OMP routes and policy
    Note over E: builds IPsec tunnels to peers, BFD starts measuring
```

In words:

1. The device boots, applies its initial configuration, and opens an encrypted **DTLS
 connection to the Validator** on UDP 12346. RSA secures the connection; each side
 generated an RSA key pair at boot.
2. Both sides authenticate **in parallel**.
 - The device authenticates the Validator: it reads the organization name out of the
 Validator's certificate and compares it with its own. If they differ, the
 connection is torn down. It then checks the certificate signature against the root
 CA chain. If that fails, the connection is torn down.
 - The Validator authenticates the device: it sends a 256-bit random challenge. The
 device answers with its serial number, chassis number, board ID certificate, and the
 signed challenge. The Validator checks the serial and chassis against its authorized
 device list, verifies the signature with the device's public key, and validates the
 board ID certificate against the root CA.
3. The Validator sends the device the **Controller IP addresses** (public, or NAT-mapped
 private and public with ports) and the **authorized Controller serial numbers**. If
 the device is behind NAT, it also asks it to start the session with the Controller.
4. The Validator tells the **Controller** about the new device, and, if the device is
 behind NAT, asks the Controller to start a session with it.
5. The device **tears down** the connection to the Validator. From here on the Validator
 is out of the picture.
6. The device builds **control connections to Manager and to the Controllers**. It
 receives its full configuration from Manager, and its policy and routes from the
 Controllers over OMP.
7. With the routes, TLOCs and keys in hand, the device builds **IPsec tunnels** to the
 other edges that policy says it may reach, and **BFD** starts measuring those tunnels
 for loss, latency and jitter.

The one-liner: **Validator authenticates and redirects, Manager configures, Controller
routes, edges forward.**

*(Cisco docs - Onboarding Guide, "Automated Bring-Up Sequence" and "Authentication
between Cisco SD-WAN Validator and a WAN edge device"; Solution Overview, "Data plane")*

## 7. What I can check on a device

These are the commands I expect to use first.

| Command | What I want from it |
| --- | --- |
| `show sdwan control connections` | Which controllers are up, on which local color, with what uptime |
| `show sdwan control connections detail` | Per-connection state, local and remote error codes, peer personality |
| `show sdwan control local-properties` | System IP, site ID, org name, certificate status, private and public ports used by DTLS and BFD |
| `show sdwan control valid-vsmarts` | The serial numbers of the Controllers I am allowed to talk to |
| `show sdwan control summary` | How many devices this device is aware of |
| `show sdwan omp peers` | OMP sessions, state, and route counts sent/received/installed |
| `show sdwan omp summary` | OMP uptime and whether the session is up |

Two things I already know to look for in the output of
`show sdwan control local-properties`: the **private port** and **public port** columns.
If the site is behind NAT, the public port is the one BFD is really using, and it is the
one remote sites must be able to reach. That is exactly the field I will need when a
tunnel comes up one way and not the other.

*(Cisco docs - IOS XE Catalyst SD-WAN Qualified Command Reference, "Troubleshooting
Commands")*

## Sources

All from Cisco's official documentation, read 14 December 2026:

- Cisco Catalyst SD-WAN Solution Overview - components, planes, underlay and overlay,
 transport and service side, OMP, security, deployment options:
 https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/solution/cisco-catalyst-sd-wan-solution-overview/solution.html
- Cisco Catalyst SD-WAN Terminology - fabric, TLOC, control components, OMP terms:
 https://www.cisco.com/c/en/us/td/docs/routers/sdwan/terminology/sdwan-terminology.html
- Catalyst SD-WAN Onboarding Guide, Release 26.x and Later - automated bring-up and
 Validator-to-edge authentication:
 https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/automated-bring-up/automated-bring-up-sequence-intro.html
 https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/automated-bring-up/authentication-between-validator-and-wan-edge.html
- Ports used by Cisco vEdge devices:
 https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/onboarding/sdwan-onboarding-guide/firewall-ports-for-deployments/ports-used-by-edge-devices.html
- Cisco Catalyst SD-WAN Design Guide - control connections, port hopping, port offsets,
 firewall considerations:
 https://www.cisco.com/c/en/us/td/docs/solutions/CVD/SDWAN/cisco-sdwan-design-guide.html
- Cisco IOS XE Catalyst SD-WAN Qualified Command Reference - troubleshooting commands:
 https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-troubleshooting-commands.html
- Catalyst SD-WAN Getting Started Guide - the four deployment phases:
 https://www.cisco.com/c/en/us/customer-success/cisco-catalyst-sd-wan/getting-started-guide/index.html

Where I plan to practice, when I get access:

- Cisco DevNet sandbox, Catalyst SD-WAN Release 20.12 (reservable, gives router access
 as well as Manager): https://developer.cisco.com/sandbox/detail/sd-wan-20-12-sandbox
- Cisco DevNet sandbox, SD-WAN Always-On (Manager access only):
 https://developer.cisco.com/sandbox/detail/SD-WAN-Always-On
