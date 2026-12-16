# Troubleshooting 3: A complete ARP entry is not proof the path is up

**Source for this note:** Cisco documentation, plus one session in the DevNet on-demand
Catalyst SD-WAN 20.18 sandbox.


## The short version

Two commands, two answers that disagree. `ping` to the far side fails, and `show ip arp`
for the same address still shows a resolved entry with a MAC and an age in minutes. It is
tempting to read the second one as the network still being there, and to go looking for the
problem somewhere else.

The entry is a cache, not a probe. It records what the device learned the last time it
asked, it is refreshed only by its own timer, and it survives a dead path for as long as
that timer runs, which is four hours by default. A ping needs a reply. An ARP entry needs
nothing.

```mermaid
flowchart LR
    subgraph L["Local, on the edge"]
        ARP["ARP cache entry<br/>age 6 min<br/>4 hour timer"]
    end
    GI["GigabitEthernet1<br/>up"]
    PATH["path beyond the transport<br/>down"]
    FAR["far side"]
    ARP --> GI --> PATH -.->|"nothing comes back"| FAR
```

## What I saw

The setup was the one from note 1: the biz-internet transport facing the internet, with
three BFD sessions from Edge1 to 172.16.1.2, 172.16.1.3 and 172.16.1.4. I shut the
INET-facing port on the transport, and the three biz-internet sessions went down while the
mpls sessions stayed up.

Then, with the port still shut, three commands in a row:

- `ping 172.16.1.2` failed, 0 percent, 0 out of 5.
- `show ip arp 172.16.1.2` still showed the entry, with a hardware address, type ARPA and
  an age of 6 minutes.
- `show ip cef 172.16.1.2` showed 172.16.1.2/32 attached to GigabitEthernet1.

![show sdwan bfd sessions with three biz-internet sessions down, a ping at 0 percent, and a resolved ARP entry](images/bfd-down-ping-fail-arp-complete.jpg)

*What to look at: the three biz-internet rows are down with an uptime of NA, and the ping
below them returns 0 out of 5 while the ARP entry underneath is resolved. One of these three
things is a test of the path.*

![show ip arp with an age of 6 minutes, show ip cef showing the /32 attached to the interface, and the clear](images/arp-age-cef-clear.jpg)

*What to look at: the Age column, 6 minutes, which is how long the entry has been in the
cache rather than how long the path has been broken. Then the CEF line, which follows from
the connected prefix on the interface, and the `clear ip arp` that threw the entry away.*

I cleared the entry with `clear ip arp 172.16.1.2` and brought the port back up. The ping
worked and the BFD sessions came back.

It did not reproduce. I ran the same sequence again and the stale entry did not come back,
so what is written here is an observation from one run and not a defect I can describe or
predict. The lesson below does not depend on reproducing it, which is why I am keeping the
note.

## Why the entry was still there

A dynamic ARP entry is added by the software when it resolves an address, kept for a period
of time, and then removed. The period is the ARP timeout, and the default on Cisco IOS XE
is 14400 seconds, four hours. `show interfaces` prints it as `ARP Timeout 4:00:00`.

The age column in `show ip arp` counts minutes since the entry was last updated. Six minutes
is not a fresh test of anything. It only says the mapping was learned or refreshed six
minutes before I looked, which in this case was before or during the failure.

What removes an entry is its timer running out, the entry being cleared by hand, or the
local interface it belongs to going away. In this run GigabitEthernet1 stayed up, because
the port I shut was on the transport and not on the edge. So nothing invalidated the entry,
and nothing was going to until the four hours were up.

A cached mapping answers one question: this address was at this MAC the last time I asked.
It does not answer whether the address answers now.

## Why CEF showed the /32 as attached

172.16.1.1/24 is a connected network on GigabitEthernet1, so the route to 172.16.1.2 is
directly connected and CEF lists the /32 as attached to that interface. That line comes from
the interface address and the mask, not from anything the neighbor did. It stays there with
the far side dark, for the same reason the ARP entry did: it is local state.

## What actually proves reachability

Only things that need an answer from the other end:

- `ping`, because it sends and waits for a reply, and prints the success rate when it gets
  none.
- BFD, because a session comes up only when the peer answers, and goes down within seconds
  of the peer going quiet. In the screenshot above the three biz-internet sessions are down
  with transitions counted, which is the far end failing to answer.

Everything else in this note, ARP, CEF, the interface state, the TLOC state from note 1, is
the device describing itself.

## What I would do next time

Read the age column before trusting the entry. An entry that is minutes old can easily
predate the failure, and an entry that has been sitting there for hours is not evidence of
anything at all.

Then clear it and make the device resolve again. `clear ip arp 172.16.1.2` throws away that
one entry, and the next packet forces a fresh resolution: if the entry comes back, the
neighbor is answering, and if it does not, the path is dead. On IOS the broader form is
`clear arp-cache`, which removes every nonstatic entry on the device. Either way it takes
seconds, against up to four hours of waiting for the timer.

## The same trap as note 1

This is the same class of mistake as reading TLOC state as a test of the far end. TLOC state
is local. ARP is local. Both are the device reporting what it knows, and both keep reporting
it after the path is gone. The columns and the caches that need a reply are the ones worth
trusting, which is the whole argument of the first troubleshooting note.


## Sources

Cisco, read 16 December 2026:

- [Cisco IP Addressing Configuration Guide, "Address Resolution Protocol" - the ARP timeout
 default of 14400 seconds, dynamic entries being kept for a period and then removed, the
 `show ip arp` output with its age column, and `clear arp-cache` removing all nonstatic
 entries](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_arp/configuration/xe-16-11/arp-xe-16-11-book/arp-config-arp.html)
- [Cisco Catalyst SD-WAN Network Monitoring Guide, Release 26.x and Later, "BFD protocol" -
 BFD as the test that needs a peer to answer, the hello interval and multiplier, and the
 three session states](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/network-monitoring/network-monitoring-guide/monitor-the-network/bfd-protocol-info.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference, Troubleshooting Commands -
 `show sdwan bfd sessions` and its columns, including uptime and transitions](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-troubleshooting-commands.html)
