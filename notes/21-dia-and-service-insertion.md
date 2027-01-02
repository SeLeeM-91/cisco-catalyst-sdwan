# Topic 21: Direct Internet Access and security service insertion

**Source for this note:** Cisco documentation.

## The short version

By default, internet traffic from a branch goes back through the overlay to a central site and
out from there. Direct Internet Access changes that: the branch breaks the traffic out locally,
through its own WAN link, with NAT.

- DIA is two steps, not one: NAT on the transport interface, and something that sends service
  VPN traffic into it. That something is either a static NAT route in the service VPN or a
  centralized data policy with `nat use-vpn 0`.
- DIA by itself is a routing and translation change. It is not a security control, which is why
  the second half of the topic exists.
- Security service insertion puts a service in the path: a local firewall in a service chain, or
  a tunnel to a Secure Internet Gateway where the inspection happens off-box.
- A service chain is steered to by policy, and `restrict` is what decides whether traffic falls
  back to normal routing or is dropped when the chain is down.
- A SIG tunnel is built either automatically from a template with provider credentials, or
  manually with a tracker for failover.

## Three ways out of a branch

| Path | What carries it | Where the decision is made |
| --- | --- | --- |
| Backhaul | The overlay, to a central site, and out from there | Normal routing: there is no internet route at the branch |
| DIA | The branch's own WAN interface, translated by NAT | A static NAT route in the service VPN, or a data policy with `nat use-vpn 0` |
| SIG tunnel | An IPsec or GRE tunnel from the branch to the provider, over the internet | A service route to the SIG in the VPN template, plus the tunnel template |

![the three exits from a branch service VPN, with the data center path, the DIA breakout and the SIG tunnel, and the internet at the end of the last two](../diagrams/21-branch-exits.png)

[Open the Excalidraw source](../diagrams/21-branch-exits.excalidraw)

DIA and a SIG tunnel are not alternatives to each other. DIA is what gives the branch an
internet exit at all; a SIG tunnel is what that exit is pointed at when the traffic has to be
inspected before it reaches the internet.

## Making DIA work

**Step one, NAT on the transport interface.** The WAN interface becomes the NAT outside, and a
route map or access list decides what gets translated:

```
ip nat inside source list nat-dia-vpn-hop-access-list interface GigabitEthernet2 overload
ip nat translation tcp-timeout 3600
ip nat translation udp-timeout 60
interface GigabitEthernet2
 ip nat outside
```

In the template this is the NAT option on the VPN interface template, which is what produces
those lines.

**Step two, send service VPN traffic into it.** Two ways, and they are alternatives:

- A static NAT route in the service VPN, which pushes `ip nat route vrf 1 0.0.0.0 0.0.0.0 global`
  and sends everything without a more specific route out to the internet.
- A centralized data policy that matches a source prefix list in a VPN list and accepts it with
  NAT into VPN 0, in the from-service direction:

```
data-policy _DIA_VPN_DIA
 vpn-list DIA_VPN
  sequence 1
   match
    source-data-prefix-list DIA_Prefix_Allow
   action accept
    nat use-vpn 0
    count DIA_1164863292
```

The data policy version is the one that scales: the same VPN can have some prefixes breaking out
locally and the rest still backhauled, which is the usual design where guest traffic goes direct
and corporate traffic does not.

The NAT side has grown well past overload. NAT pools, static NAT and NAT on a loopback arrived
in 17.2.1r; port forwarding on DIA in 17.9.1a; destination NAT in 17.11.1a; ALG support for
zone-based firewalls in 17.9.1a; high-speed logging of translations in 17.9.1a.

## The tracker, and what happens when the link dies

A DIA breakout with no fallback is an outage waiting for the internet circuit to fail, so the
tracker is part of the design rather than an extra.

- A tracker is attached to the DIA interface, and only one tracker or tracker group can be
  applied to an interface.
- A tracker group needs at least two single-endpoint trackers and takes at most two.
- `nat fallback` in the data policy is what sends the traffic out an alternate path, typically
  back through the data center, when the DIA interface is not available. Without it, traffic
  that is set to use VPN 0 is dropped when that interface is down.
- NAT fallback needs 17.3.2 or later. Trackers work on Ethernet, PPPoE, subinterfaces, cellular
  and DSL dialers, with the cellular caveat that negotiated addresses are not supported.

## Service insertion

Service insertion, also called service chaining, puts one or more services into the path of
specific traffic. The building blocks are a chain and a steering decision.

**The chain.** A chain is defined on the device, and the CLI shows its parts:

```
service-chain 10
 service-chain-description firewall-and-ips
 service firewall ...
 service-chain-vrf 10
 track-enable
```

`service-chain-vrf` names the VPN that hosts the services, and `track-enable`, which is on by
default, is what tracks whether the service endpoints are alive. From 20.14.1 a service can also
carry a trust posture, trusted or untrusted, for the high-availability pair.

**The models.** In the hairpin model the traffic goes to the service and comes back to the same
router, which then forwards it to the next service or to the destination. In the exit model the
service forwards it onward itself. Deployments are single-arm, single-arm with several
interfaces, or bump-in-the-wire.

**The steering.** Before 20.13.1 a service chain could only be steered to from a control policy.
From 20.13.1 there are three ways: control policy, data policy, and interface ACL. The data
policy way is the one that looks like a firewall insertion: a sequence of type Service Chaining
whose Service action names the service type, the VPN, the TLOC or TLOC list that hosts it, and
whether it is local or remote.

Two flags on that action decide the failure behavior:

- **Local** means the chain is hosted on this device; leaving it unchecked means it is remote.
- **Restrict** means packets are dropped if the chain is down. Without it, traffic falls back to
  normal routing, which is the safer default and the one that quietly bypasses the firewall.

Multiple services in one chain, IPv6 and dual-stack traffic, and active-backup pairs across
service instances all arrive with 20.13.1. Load balancing across the four addresses that serve
as service endpoints is what existed before that.

## Security service insertion with a SIG

A Secure Internet Gateway is the other answer to the same problem: instead of inspecting at the
branch, send the internet traffic to a provider that inspects it. Cisco's reason for using one
is stated plainly: lower-end devices cannot run every security feature at once without losing
performance, so the processing moves off the box.

| Method | How the tunnel is built | What it needs |
| --- | --- | --- |
| Automatic | From the SIG feature template, using provider credentials | Umbrella IPSec from 17.2.1r; Zscaler IPSec from 17.5.1a and GRE from 17.9.1a; a Cisco SIG Credentials template per provider |
| Manual | GRE or IPsec configured by hand | A tracker on the tunnel for failover, from 17.8.1a |

The prerequisites for an automatic tunnel are the part that goes wrong: DNS servers have to be
configured, `ip domain lookup` has to be enabled, the DNS has to be reachable in VRF 65528, and
the DNS and the internet have to be reachable through the same interface, because automatic
tunnels use the first NAT outside WAN interface.

The rest is templates and one route:

1. Credentials for the provider, in the SIG credentials template.
2. Tunnel parameters, in the SIG feature template.
3. A service route to the SIG added to the VPN feature template.
4. The templates added to the device template, then attached.

From 17.10.1a the same thing can be configured as a Security feature profile inside a
configuration group instead of a feature template. Tunnels can be weighted for ECMP across
several SIG endpoints from 17.4.1a, and from 17.8.1a traffic from one source IP can be pinned to
a single tunnel rather than spread. Status is in Monitor > Security for the tunnels and Monitor >
Tunnels for the dashboards.

## What to check

- `show sdwan running-config` for the NAT lines on the WAN interface and for the `ip nat route`
  in the service VPN, which is where a DIA that "does nothing" usually turns out to be missing
  its second step.
- The data policy direction on the DIA rule: it has to be from-service, or the traffic never
  reaches it.
- The NAT translations while testing, since a breakout that routes but does not translate shows
  up there and nowhere else.
- The tracker state on the DIA interface, and whether `nat fallback` is configured, before
  trusting the design to survive an internet failure.
- For a service chain, whether `restrict` is set: without it a dead firewall means the traffic
  is routed around it.
- For a SIG, the tunnel status and the service route: a tunnel that is up but has no route
  pointing at it carries nothing.

## What I took from it

- DIA is a NAT problem with a routing decision attached, and the routing decision is the part
  people forget. The NAT is easy to see; the missing route or policy is not.
- DIA and security are separate concerns, and the design question is where the inspection
  happens: on the branch, in a service chain next to it, or at a provider. Each of the three has
  a different failure mode.
- `restrict` on a service chain is the same kind of switch as `strict` on an SLA class: the
  default falls back, and the fallback is exactly what a security design does not want.
- The SIG prerequisites are almost all DNS and interface reachability, which says what the
  feature really depends on: the tunnel is built by name resolution and comes up on whichever
  interface has the NAT outside.

## Sources

Cisco, December 2026:

- [Cisco Support, "Implement Direct Internet Access for SDWAN" - the two-step DIA configuration,
  the NAT lines on the transport interface, the static NAT route in the service VPN, and the
  centralized data policy with `nat use-vpn 0` in the from-service direction](https://www.cisco.com/c/en/us/support/docs/routers/xe-sd-wan-routers/220613-implement-direct-internet-access-dia-f.html)
- [Cisco Catalyst SD-WAN NAT Configuration Guide, Release 26.x and Later, "NAT fundamentals and
 DIA" - the DIA feature history: NAT pool, static NAT and loopback NAT from 17.2.1r, port
 forwarding on DIA from 17.9.1a, destination NAT from 17.11.1a, ALG support for zone-based
 firewalls, and high-speed logging](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/nat/nat-configuration-guide/dia-nat.pdf)
- [Cisco Support, "Configure and Verify DIA NAT Tracker and Fallback" - the tracker restrictions,
 the supported interfaces, the one tracker per interface rule, tracker groups of two endpoints,
 and NAT fallback from 17.3.2](https://www.cisco.com/c/en/us/support/docs/routers/xe-sd-wan-routers/222299-configure-and-verify-dia-nat-tracker-and.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Service
 insertion" - the capabilities, the hairpin and exit models, the deployment types, and the
 capability differences before and after 20.13.1](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/sd-wan-service-insertion/information-about-service-insertion.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Service
 insertion configuration methods" - the service-chain CLI, the service-chain-vrf, track-enable,
 and the trust posture from 20.14.1](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/sd-wan-service-insertion/sdwan-onfigure-service-insertion.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Configure
 service chain actions in a data policy" - the Service Chaining sequence type from 20.13.1, the
 service action fields including TLOC, TLOC list, Local and Restrict, and the drop behavior when
 the chain is down](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/sd-wan-service-insertion/configure-service-chain-actions-in-a-data-policy.html)
- [Cisco Catalyst SD-WAN Security Configuration Guide, Releases 26.x and Later, "Integrate Your
 Devices With Secure Internet Gateways" - automatic against manual tunnels, the Umbrella and
 Zscaler release history, the DNS and VRF 65528 prerequisites, the credentials and SIG
 templates, the service route, the Security feature profile from 17.10.1a, and the monitoring
 pages](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/security/security-configuration-guide/secure-internet-gateway.html)
