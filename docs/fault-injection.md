# Fault Injection Record

This lab was built by deliberately introducing configuration faults, then troubleshooting them. This
document keeps that stage **separate** from the troubleshooting narrative.

**Important:** no screenshot shows the injection commands being typed. The faults below are therefore
derived from the *"before" state* in the evidence. That the faults were deliberate is the author's statement
and cannot be proven from screenshots.

## Lab stages

| Stage | Description | Evidence |
|---|---|---|
| 01 | Clean/intended design | `topology/topology-design.png` (design annotations; not a proof of a working network) |
| 02 | Faults introduced | **No screenshots** – the commands used are not recorded |
| 03 | Initial failure state (SVI addresses show `Method NVRAM`, i.e. loaded from startup config; IOU3 Vlan37 shows `unset`) | E01–E06 |
| 04 | Investigation | E01–E06 (read), E07–E14 (re-checked) |
| 05–08 | Individual root causes and fixes | see table below; fix commands not recorded |
| 09 | Final verification | E07–E17 (state only; no ping/route/lease output) |

## Faults observable in the "before" evidence

| ID | Device | Fault | Intended value (source) | Faulty value | Before | After |
|---|---|---|---|---|---|---|
| F1 | IOU1 | Vlan10 address digits swapped (`86` for `68`) | `201.68.57.142` (topology) | `201.86.57.142` | E01 | E08 |
| F2 | IOU1 | Vlan4 and Vlan10 shut down | up/up | `administratively down` | E01 | E08 |
| F3 | IOU2 | Vlan23 address from another subnet's range | `201.68.57.158` (topology) | `201.68.57.114` | E02 | E10 |
| F4 | IOU2 | Vlan23 `down/down` (VLAN/port membership, HIGH CONFIDENCE) | up/up | down/down | E02 | E09, E10 |
| F5 | IOU2 | No DHCP pool for VLAN 23 | `Pool_23` | none | E03 | E11 |
| F6 | IOU3 | Vlan37 without IP address | `201.68.57.62` (topology) | unassigned | E04 | E13 |
| F7 | IOU3 | Vlan29 and Vlan37 shut down | up/up | `administratively down` | E04 | E13 |
| F8 | IOU3 | `Pool_vlan29` network: second and third octets swapped | `201.68.57.64` | `201.57.68.64` | E05 | E14 |
| F9 | IOU3 | Et0/2 trunk; VLAN 37 not active | access VLAN 37 | trunk, active VLANs `1,29` | E06 | E12 |

## Faults the author may have injected that the evidence cannot show

The following are **not claimed**. If any were injected, add the "before" output:

- Faults in OSPF (area, network statements, hello/dead timers, authentication) – only a post-state neighbour table exists
- Faults on R1–R3 interfaces or IP addresses – no router interface output
- IOU uplink configuration (see report §14)
- DHCP configuration on IOU1
- Downstream switch (Switch1–5) VLAN settings
- Host (VPCS) addressing

## Template for recording future injections

```text
Fault ID:
Device / interface:
Command(s) entered:
Expected symptom:
Screenshot of intended state:
Screenshot of faulty state:
```
