# Cisco Catalyst SD-WAN study notes

My own study notes and lab work for Cisco Catalyst SD-WAN. I am learning this from
zero, one topic a day, and I keep it here so I can see what I actually covered and
when.

This is not production configuration and it is not a course. It is what I understood
after reading the official Cisco documentation, and later what I checked in a lab.
Where a line here is wrong, the mistake is mine, not Cisco's.

## How I label where a fact came from

Every note marks where each claim came from, because these three things are not the
same and I do not want to mix them up:

- **Cisco docs** - read in Cisco's official documentation. The exact pages are linked
  at the end of each note.
- **DevNet sandbox** - seen in a Cisco DevNet SD-WAN sandbox session.
- **Own lab** - seen on equipment I run myself.

Right now I have no lab hardware and no server. So most notes are **Cisco docs only**,
and anything I have not seen on a running system is marked as unverified. I will
update the labels as I get access.

## Repository layout

| Path | What goes in it |
| --- | --- |
| `notes/` | One file per topic: how a piece works, what I checked, and the Cisco documentation I read for it. |
| `configs/` | CLI configuration with comments, once I have a lab to run it on. |
| `automation/` | Python and Ansible against SD-WAN Manager, starting read-only. |
| `diagrams/` | PNG diagrams for anything Mermaid cannot draw well. Most diagrams live inline in the notes as Mermaid, so they stay editable as text. |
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

Status: started December 2026, 3 of 35 topics written.
