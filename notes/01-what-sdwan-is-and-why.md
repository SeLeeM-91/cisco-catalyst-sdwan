# Topic 1: What SD-WAN is and why it appeared

**Source for this note:** Cisco documentation and Cisco press material for the Cisco
history; ONUG, MEF and press sources for the industry timeline. Where a date or fact is
not from a Cisco page, it is marked. Nothing here has been checked on a running system.

**Date written:** 14 December 2026

## The short version

SD-WAN is a way of running a wide area network where the decision-making is taken out of
the individual routers and centralised, and the traffic then runs over encrypted tunnels
built on whatever transport is available - internet, MPLS, LTE, anything.

Cisco's own glossary defines it as "a software-defined WAN solution that separates
network control from packet forwarding and builds a centrally managed, secure overlay
across one or more transport networks" *(Cisco docs - Terminology)*.

That sentence is the whole idea: **control separated from forwarding, overlay on top of
any transport, managed centrally.** Everything else in SD-WAN - the controllers, OMP,
templates, policies - exists to make those three things work at scale.

## The problem it was invented to fix

### 1. A traditional WAN is expensive and slow to change

Before SD-WAN, a branch was usually connected to head office with an MPLS circuit from
one carrier, and head office had the internet connection. Cisco lists the problems with
that design plainly *(Cisco docs - Solution Overview, "Legacy Network Design")*:

- **Lengthy installation.** A new circuit depends on the carrier, and can take months.
  That delays opening the branch itself.
- **Routing complexity.** The control plane is distributed: every router in the path is
  configured with its own routing and security rules. There is no separation between
  control and data, and no separation between the transport side and the service side.
- **Maintenance complexity.** Remote site management, change control and maintenance are
  logistical projects.

### 2. Every packet went to head office first

In the MPLS hub-and-spoke model, a branch user opening a SaaS application sent the
traffic to head office, and head office sent it out to the internet and back. Cisco
describes the point of SD-WAN partly as removing exactly that: it "eliminates backhauling
from branches to headquarters to access SaaS applications" *(Cisco blog, IOS XE SD-WAN
launch, August 2018)*.

Two things made that backhauling hurt:

- Applications moved out of the data centre into SaaS and public cloud, so the traffic
  that had to go to head office was now the majority of the traffic, not the minority.
- Branches got cheap, fast internet. Sending traffic across an expensive MPLS circuit to
  reach an application that is on the public internet is paying twice for the same
  packet.

### 3. Policy was per device, so the network could not answer a business question

"I want voice to prefer the MPLS circuit and everything else to use the internet" is a
policy statement. In a traditional WAN it becomes configuration on every router along the
path, with per-hop rules and no shared view. Change the requirement and you touch every
site. That is what the centralized control plane replaces: policy is written once and
distributed.

### 4. Security and segmentation were bolted on per site

Cisco's comparison makes the same point about security: in the legacy model, security
policy is implemented at every node, or through centralised servers managing group keys,
and both are heavy to run.

## What SD-WAN actually changed, in technical terms

| Problem | What SD-WAN does instead |
| --- | --- |
| Routing decisions on every router | A Controller holds the overlay routing information and tells the edges what to reach |
| One carrier, one circuit type | Any transport can carry the overlay; each transport is a TLOC with a colour |
| Traffic follows the topology | Traffic follows policy: match application, steer it over the path that meets its SLA |
| Months to turn up a site | Zero-touch onboarding: the device finds the Validator, authenticates, and pulls its configuration |
| Policy on every box | Centralised policy authored once and distributed by the Controller |
| Backhaul to head office | Local internet breakout from the branch, under policy |

The three mechanisms behind that table, which the next topics take apart one by one:

1. **An encrypted overlay.** Edges build IPsec tunnels to each other over whatever
   underlay they have. The underlay stops being something the design depends on.
2. **A centralised control plane.** Edges advertise their routes and transports to a
   Controller over OMP; the Controller applies policy and sends back what each edge is
   allowed to reach. The Controller is not in the data path.
3. **Measurement, not assumption.** BFD runs inside the tunnels and measures loss,
   latency and jitter, so path selection can be based on what the path is doing now.

## How the idea evolved

The word "SD-WAN" did not arrive with one product. The idea moved through four stages:

```mermaid
flowchart LR
    A["Traditional WAN<br/>MPLS hub-and-spoke<br/>internet only at head office<br/>policy on every router"] --> B["Hybrid WAN<br/>MPLS plus internet<br/>two links, still per-device config<br/>backhauling still the default"]
    B --> C["SD-WAN overlay<br/>control plane centralised<br/>any transport, encrypted tunnels<br/>application-aware path choice"]
    C --> D["Cloud-era SD-WAN<br/>local internet breakout<br/>cloud on-ramp to AWS/Azure/GCP<br/>converging with cloud security (SASE)"]
```

Dated markers for that evolution, from industry sources rather than Cisco:

- **May 2014:** the ONUG SD-WAN working group was formed, and its October 2014 white
  paper set out the enterprise requirements - including the demand that a branch be able
  to use public and private WANs in an active-active way *(ONUG SD-WAN Use Case white
  paper, October 2014 - not a Cisco source)*.
- **July 2019:** MEF published MEF 70, the first standard definition of an SD-WAN
  *service* - "an application-aware, policy-driven connectivity service ... that
  optimizes transport of IP packets over multiple underlay networks". Note that MEF
  standardised the behaviour of the service, not the vendor implementation *(MEF 70,
  July 2019 - not a Cisco source)*.

What that tells me: by the time standards bodies were writing definitions, the market had
already agreed on what the behaviour should be, and vendors were free to implement it
differently. That is exactly why Cisco's implementation has its own vocabulary - TLOC,
OMP, colours, templates - and why learning the Cisco names matters more than learning the
generic word.

## How Cisco got here: from Viptela to Catalyst SD-WAN

Cisco did not invent this. It bought the company that did, and then spent years folding
that product into its own routers.

```mermaid
flowchart TD
    V["2012: Viptela founded<br/>by engineers from Cisco and Juniper"] --> ST["2014: out of stealth<br/>vEdge routers, vSmart, vManage, vBond"]
    ST --> BUY["1 May 2017: Cisco agrees to acquire Viptela<br/>1 August 2017: deal closes, 610 million USD"]
    BUY --> VEDGE["2017-2018: vEdge era<br/>Viptela product sold as Cisco SD-WAN"]
    VEDGE --> XE["2018: IOS XE SD-WAN 16.9<br/>SD-WAN on ISR and ASR routers<br/>controllers on 18.3"]
    XE --> CAT8K["20 October 2020: Catalyst 8000 edge platforms<br/>8300, 8500, and the 8000V virtual router"]
    CAT8K --> REBRAND["2022: rebranded Cisco Catalyst SD-WAN<br/>component renames from 20.12.1 and 17.12.1a"]
```

### The acquisition

Cisco announced the agreement on 1 May 2017 and completed it on 1 August 2017, for
610 million US dollars in cash and assumed equity awards. Cisco's own announcement says
Viptela brought "cloud-based network management, orchestration and overlay
technologies", and that the team would join the Enterprise Routing team *(Cisco newsroom,
"Cisco Completes Acquisition of Viptela", 1 August 2017)*.

The same announcement describes the plan that actually happened: keep the Viptela
product as the standalone SD-WAN offer, and in parallel build next-generation SD-WAN into
Cisco's own routing platforms.

Viptela was founded in 2012 by engineers who came largely from Cisco, and came out of
stealth in 2014 *(press and investor sources, for example Sequoia Capital's May 2017 post
and Fortune's coverage of 1 May 2017 - not Cisco pages, so I am treating the exact dates
as reported rather than confirmed)*.

### The vEdge era

The first Cisco SD-WAN was Viptela's architecture, with Viptela's names:

| Component | Viptela name | What it was |
| --- | --- | --- |
| Management | vManage NMS | The GUI and API, templates, monitoring |
| Control plane | vSmart controller | Distributed overlay routes and policy over OMP |
| Orchestration | vBond orchestrator | Authenticated devices and told them where to connect |
| Data plane | vEdge router | The branch router that built the tunnels |

Those four names, and the fact that a vEdge router is a different animal from an IOS
router, is the source of a lot of confusion for anyone learning this now. Cisco's own
release notes of that period still talk about "vSmart controllers, vBond orchestrators,
and vManage NMSs" alongside IOS XE devices *(Cisco release notes, IOS XE SD-WAN 16.9 and
SD-WAN 18.3)*.

### IOS XE SD-WAN and the "cEdge" routers

In July and August 2018 Cisco shipped the first IOS XE SD-WAN image, 16.9, with
controllers on 18.3. The point was to put the Viptela SD-WAN functions onto the ISR and
ASR routers that customers already owned, instead of making them buy vEdge appliances.
Cisco put the installed base at over a million ISR and ASR routers *(Cisco blog, "Bringing
SD-WAN Fabric to Cisco ISR/ASR Routers", August 2018)*.

Those routers are what everyone calls **cEdge** - Cisco edge. Worth knowing: Cisco's
documentation mostly says "Cisco IOS XE Catalyst SD-WAN device" and rarely uses the word
cEdge itself. The nickname is field language, not documentation language.

The two personalities matter here, and they come from this period: an IOS XE router can
run in **autonomous mode** (a normal router, no SD-WAN) or **controller mode** (an SD-WAN
edge that joins the fabric) *(Cisco Learning Network, "Managing Cisco IOS-XE Routers
Using Catalyst SD-WAN Manager")*.

### The Catalyst 8000 platforms

On 20 October 2020 Cisco announced the Catalyst 8000 edge platforms, positioned as the
SD-WAN and cloud-edge replacement for the ISR and ASR line:

- **Catalyst 8500** for data centre, colocation and aggregation sites.
- **Catalyst 8300** for branch sites, modular.
- **Catalyst 8000V** - the same functions as software, for cloud or virtualised
  deployment. Cisco said at launch it was planned for availability in December 2020.

*(Cisco newsroom, "Cisco Accelerates Secure Cloud Adoption with Launch of New WAN Edge
Platform", 20 October 2020)*

This is why a modern Catalyst SD-WAN lab is built from 8000V instances: it is the same
software as the hardware edge, and it runs on a hypervisor.

### The renames

Cisco rebranded the whole solution, and the component names changed with it. From Cisco's
release notes: the solution "has been rebranded as Cisco Catalyst SD-WAN", and from
**Cisco IOS XE SD-WAN Release 17.12.1a and Cisco Catalyst SD-WAN Release 20.12.1** the
component names changed *(Cisco release notes, IOS XE Catalyst SD-WAN 17.9.x, Read Me
First)*:

| Old name | New name |
| --- | --- |
| Cisco SD-WAN | Cisco Catalyst SD-WAN |
| vManage | Cisco Catalyst SD-WAN Manager |
| vSmart | Cisco Catalyst SD-WAN Controller |
| vBond | Cisco Catalyst SD-WAN Validator |
| vAnalytics | Cisco Catalyst SD-WAN Analytics |
| vSmart/vManage/vBond collectively | Cisco Catalyst SD-WAN Control Components |

Two practical notes I have already run into while reading:

- The old names did not disappear from the product. The CLI, the API paths, certificate
  names and many alarm texts still use vManage, vSmart and vBond, even in current
  releases. That is not me guessing: Cisco's release notes say inconsistencies remain
  during a phased rollout of the new names in the interface.
- Job adverts and engineers still say vManage, vSmart and vBond. So I am learning both
  sets of names, and I use the old ones when the output on screen uses them.

## What I still do not know

- Where exactly the "Catalyst SD-WAN" rebrand was first announced as a marketing change,
  as opposed to the release-note wording I quoted. I have the release note, not the
  announcement.
- Whether any vEdge hardware is still supported today, and until when. I have not read
  the end-of-life notices, so I am not claiming anything about it.
- The precise first shipping date of IOS XE SD-WAN 16.9. Cisco's support pages and blogs
  point at July 2018; I have not found one page that states a single date.

## Sources

Cisco:

- Cisco Catalyst SD-WAN Terminology (definition of the solution):
  https://www.cisco.com/c/en/us/td/docs/routers/sdwan/terminology/sdwan-terminology.html
- Cisco Catalyst SD-WAN Solution Overview (legacy network problems, what SD-WAN replaces):
  https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/solution/cisco-catalyst-sd-wan-solution-overview/solution.html
- Cisco newsroom, "Cisco Completes Acquisition of Viptela", 1 August 2017:
  https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2017/m08/cisco-completes-acquisition-of-viptela.html
- Cisco blog, "Accelerating our vision with Viptela", 1 August 2017:
  https://blogs.cisco.com/news/accelerating-our-vision
- Cisco blog, "Revolutionizing WANs with Cisco IOS XE Software-Defined Architecture",
  7 August 2018:
  https://blogs.cisco.com/networking/revolutionizing-wans-with-cisco-ios-xe-software-defined-architecture
- Cisco release notes, IOS XE SD-WAN 16.9.x and SD-WAN 18.3.x:
  https://www.cisco.com/c/en/us/td/docs/routers/sdwan/release/notes/xe-16-9-18-3/sd-wan-rel-notes-16-9-18-3.pdf
- Cisco newsroom, "Cisco Accelerates Secure Cloud Adoption with Launch of New WAN Edge
  Platform" (Catalyst 8000), 20 October 2020:
  https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2020/m10/cisco-debuts-wan-edge-solution-to-enable-secure-access-to-cloud-applications.html
- Cisco release notes, IOS XE Catalyst SD-WAN 17.9.x, Read Me First (the rebrand and the
  component renames):
  https://www.cisco.com/c/en/us/td/docs/routers/sdwan/release/notes/xe-17-9/sd-wan-rel-notes-xe-17-9.html
- Cisco Learning Network, "Managing Cisco IOS-XE Routers Using Catalyst SD-WAN Manager"
  (autonomous mode vs controller mode):
  https://learningnetwork.cisco.com/s/article/managing-cisco-ios-xe-routers-using-catalyst-sd-wan-manager

Not Cisco:

- ONUG, "Software-Defined WAN Use Case", SD-WAN Working Group white paper, October 2014:
  https://onug.net/wp-content/uploads/2015/05/ONUG-SD-WAN-WG-Whitepaper_Final1.pdf
- MEF 70, "SD-WAN Service Attributes and Services", July 2019:
  https://www.mplify.net/wp-content/uploads/2019/07/MEF-70.pdf
- Sequoia Capital, "Viptela Milestone", 1 May 2017 (founding year and founders):
  https://sequoiacap.com/article/cisco-acquires-viptela
- Fortune, "Cisco to Buy Networking Startup Viptela For Roughly $600 Million", 1 May 2017:
  https://fortune.com/2017/05/01/cisco-viptela-startup-networking-deal/
