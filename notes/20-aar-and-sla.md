# Topic 20: Application-aware routing and SLA classes

**Source for this note:** Cisco documentation.

## The short version

Application-aware routing picks a tunnel by measurement rather than by configuration. BFD
already runs on every data tunnel, so the device has a live reading of loss, latency and jitter
for each one; an SLA class turns those readings into a pass or fail, and the policy steers the
matching traffic onto a tunnel that passes.

- An SLA class is three numbers: loss percentage, latency in milliseconds, jitter in
  milliseconds.
- AAR is a policy type of its own: `app-route-policy`, matched on the same traffic as a data
  policy and applied per site list.
- Measurements come from the BFD hellos on each tunnel, averaged into poll intervals called
  buckets, with six buckets kept.
- Preferred color is loose: it only reorders tunnels that already meet the SLA. `strict` is the
  only option that drops traffic when nothing meets it.
- AAR is a positive policy. Traffic that matches nothing is accepted and forwarded with no SLA
  consideration, unlike a data policy, where the default is drop.

## The three parts

| Part | What it does | Where it lives |
| --- | --- | --- |
| Identification | Matches the traffic of interest on L3 and L4 fields, or on the application | A data policy or an app-route-policy sequence |
| Measurement | Reads loss, latency and jitter per tunnel from BFD | On the device, per tunnel, no configuration needed beyond the BFD timers |
| Mapping | Compares the readings to the SLA class and chooses the tunnel | The app-route-policy action |

![the measurement feeding the SLA check and the two outcomes, with preferred color reordering the tunnels that pass and strict as the only path that drops](../diagrams/20-aar-decision.png)

[Open the Excalidraw source](../diagrams/20-aar-decision.excalidraw)

## What is measured, and how often

Every data tunnel has a BFD session, and AAR reuses those hellos rather than probing separately.

- The BFD hello interval defaults to 1 second, configurable with `bfd color interval`. Cisco
  recommends 1 second or higher, with a multiplier of 7.
- The poll interval, also called a bucket, defaults to 10 minutes, configurable with
  `bfd app-route poll-interval`. At the defaults that is roughly 600 hellos per bucket.
- Shortening the bucket without shortening the hello interval reduces the sample it averages:
  10 seconds of bucket at 1 second hello is 10 hellos.
- Six buckets are kept in a sliding window, and the count is not configurable. The buckets are
  indexed 0 to 5 in the `show app-route statistics` output.

## SLA classes

An SLA class is defined once and referenced by the policy:

| Parameter | Range |
| --- | --- |
| Loss | 0 to 100 percent |
| Latency | 1 to 1000 milliseconds |
| Jitter | 1 to 1000 milliseconds |

Four SLA classes ship as defaults, and from 17.15.1a their thresholds are these:

| Class | Loss | Latency | Jitter |
| --- | --- | --- | --- |
| Voice-And-Video | 2% | 300 ms | 60 ms |
| Transactional Data | 1% | 200 ms | 200 ms |
| Bulk data | 5% | 500 ms | 500 ms |
| Default | 5% | 500 ms | 500 ms |

From 20.12.x those default thresholds are not configurable. The default class is what a device
falls back to when no user-defined class is met, which is why it cannot be deleted.

How many classes a device can hold is platform-dependent, and the numbers are worth knowing
before designing around them: before 17.6.1a it was six user-defined classes plus the default;
from 17.6.1a it is 7 on an ISR 4431 or 4451-X and on the Catalyst 8300, 15 on the 16 GB ASR 1000
and Catalyst 8500 platforms with 16 GB of RAM, and 6 on everything else. An app-route policy
itself is limited to four unique classes in earlier releases and up to eight later.

## App probe classes

An app probe class sets the forwarding class and the DSCP a probe is marked with, per color, and
therefore which queue the BFD echo requests land in at the egress port.

```
app-probe-class real-time-video
 forwarding-class videofc
 color mpls dscp 34
 color biz-internet dscp 40
 color lte dscp 0
```

The class is attached to an SLA class, and when both are in use the probes are sent separately
for each SLA and app-probe-class pair, in round-robin. There are always at most six app probe
classes, on every platform, while the SLA class limit varies.

## The action options

The action in an app-route sequence is what decides the tunnel, and the options are not
equivalent:

| Action | Behavior when a tunnel meets the SLA | Behavior when none does |
| --- | --- | --- |
| `sla-class name` | Traffic goes out the tunnel that meets it, or is spread across them if several do | Traffic uses any available tunnel |
| `sla-class name preferred-color <colors>` | A tunnel of the preferred color is used if it also meets the SLA | Traffic still goes out any available tunnel: the color is loose matching |
| `sla-class name strict` | As above | Traffic is dropped |
| `sla-class name backup-sla-preferred-color <colors>` | As above | Traffic goes out the backup color if it is up, otherwise any available tunnel |
| `action count` and `action log` | Counts or logs the matching traffic | Same |

`strict` and `backup-sla-preferred-color` cannot both be in one action. From 17.5.1a the SLA
class itself can carry a **Fallback Best Tunnel** setting with a criteria combination
(latency, loss, jitter in any order) and optional variance values, which is how the fallback
tunnel is chosen when the class is not met.

## The policy itself

An app-route policy is applied like any other centralized policy, but with its own keyword:

```
policy
 app-route-policy test_app_route_policy
  vpn-list vpn_1_list
   sequence 1
    match protocol 6
    action sla-class test_sla_class strict
   sequence 2
    match protocol 17
    action sla-class test_sla_class
apply-policy
 site-list site_500
  app-route-policy test_app_route_policy
```

Three properties of it are easy to miss:

- It affects traffic flowing from the service side to the tunnel only. The reverse direction is
  not steered by it.
- It is a positive policy. A packet that matches no sequence is accepted and forwarded with no
  SLA consideration unless `default-action sla-class <name>` is configured, and a default action
  cannot use `strict`.
- When both an AAR policy and a data policy match the same flow, the data policy's local TLOC
  action wins and the AAR preferred color is ignored, but the SLA class and strict flag are kept.
  From 17.6.1a, if the AAR preferred colors meet the SLA and overlap with the data policy's
  colors, the overlapping colors are chosen first.

## What to check

- `show sdwan policy service-path` with a source, destination and protocol: it names the AAR
  policy and the sequence that matched, and under `strict` it shows the drop reason, which is
  how "the tunnel does not meet the SLA" is distinguished from "the policy is not applied".
- `show app-route statistics` for the per-tunnel readings and the six bucket indices, which is
  the measurement the decision was made from.
- The BFD timers on the tunnel, since a bucket built from too few hellos produces a reading that
  flaps the traffic between paths.
- The SLA class thresholds against what the transport can actually deliver: a 300 ms latency
  class on a satellite link is a policy that will drop under `strict`.
- The platform's SLA class limit before planning more than six classes, and the app probe class
  limit of six on every platform.

## What I took from it

- AAR is measurement plus a threshold, and the measurement is free because BFD was already
  running. The design work is entirely in the thresholds and in what happens when nothing passes.
- Preferred color and strict are the two halves of one decision: preferred color only reorders
  tunnels that already pass, and strict is what turns a failed check into a drop. Everything
  else is a fallback.
- The positive-policy default is the opposite of data policy, and it explains why an AAR policy
  with one bad sequence does not black-hole a site the way a data policy would.
- The bucket window is the reason AAR is slow to react and slow to settle: six buckets at ten
  minutes is an hour of history, and a change in the transport takes that long to fully show.

## Sources

Cisco, December 2026:

- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later,
 "Application-aware routing" - the three components, BFD-based measurement, the service-side to
 tunnel scope, the positive policy default, the interaction rules when AAR and data policy both
 match, and the local TLOC precedence](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/AAR/app-aware-routing.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "SLA" - the
 SLA parameters and ranges, the default class thresholds from 17.15.1a, the per-platform SLA
 class limits, the BFD hello and poll intervals, the six bucket sliding window, the preferred
 color rules from 17.6.1a, and the Fallback Best Tunnel criteria](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/AAR/sla-aar.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Application
 probe classes" - the forwarding class and per-color DSCP mapping, the round-robin probing per
 SLA and app-probe-class pair, and the limit of six app probe classes](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/AAR/application-probe-class.html)
- [Cisco Catalyst SD-WAN Policies Configuration Guide, Releases 26.x and Later, "Configure
 application-aware routing policies" - the CLI order for an app-route policy, the sla-class
 action with strict, preferred-color and backup-sla-preferred-color, the loose matching
 explanation, the default-action sla-class form, and the apply-policy app-route-policy
 statement](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/policies/policies-configuration-guide/AAR/configure-application-aware-routing-policies-using-cisco-sd-wan-manager.html)
