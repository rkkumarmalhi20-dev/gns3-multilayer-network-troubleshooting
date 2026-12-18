# Multi-VLAN GNS3 Network Troubleshooting Case Study

Evidence-based troubleshooting of a deliberately misconfigured GNS3 network: three IOU Layer-3 switches with
five VLAN gateways and DHCP pools, behind a three-router OSPF core.

> Student/lab project. Not production experience. Every claim is labelled **CONFIRMED**, **HIGH CONFIDENCE**,
> **INFERENCE** or **UNKNOWN** and linked to a screenshot.

## Overview

I built a multi-VLAN network in GNS3, deliberately introduced configuration faults on the three IOU
switches, and then diagnosed and corrected them using CLI evidence. The repository documents the
before state, the diagnostic reasoning, the root causes, and the after state. Full write-up:
[`docs/troubleshooting-report.md`](docs/troubleshooting-report.md).

## Objectives

- Find every gateway/SVI, VLAN, trunk and DHCP fault by comparing CLI output with the design
- Separate symptoms from root causes, and proven facts from inference
- Show before/after CLI evidence for each fix
- Be explicit about what is *not* proven

## Network Topology

![Topology](topology/topology-design.png)

```text
VLAN 23 ── Switch4 ── [IOU2] ──┐
                               [R3]
                             /      \
VLAN 4  ─ Switch1 ┐         /        \         ┌─ Switch3 ─ VLAN 29
                  [IOU1] ── [R1] ──── [R2] ── [IOU3]
VLAN 10 ─ Switch2 ┘                              └─ Switch5 ─ VLAN 37
```

## Technologies

VLANs · access ports · 802.1Q trunking · SVIs · IPv4 VLSM subnetting · DHCP pools · OSPF (neighbour state)

Not evidenced, not claimed: ACLs, NAT, DNS, NTP, static routes.

## Network Design

Parent network `201.68.57.0/24`; router links `13.34.49.0/30` – `13.34.54.0/30`.

| Switch | VLAN | Subnet | Gateway (SVI) | Access port |
|---|---|---|---|---|
| IOU1 | 4 | 201.68.57.96/27 | 201.68.57.126 | Et0/0 |
| IOU1 | 10 | 201.68.57.128/28 | 201.68.57.142 | Et0/1 |
| IOU2 | 23 | 201.68.57.144/28 | 201.68.57.158 | Et0/1 |
| IOU3 | 29 | 201.68.57.64/27 | 201.68.57.94 | Et0/1 |
| IOU3 | 37 | 201.68.57.0/26 | 201.68.57.62 | Et0/2 |

## Initial Faults

| ID | Device | Fault (from "before" evidence) |
|---|---|---|
| F1 | IOU1 | Vlan10 = `201.86.57.142` (digits swapped) |
| F2 | IOU1 | Vlan4, Vlan10 administratively down |
| F3 | IOU2 | Vlan23 = `201.68.57.114` (belongs to VLAN 4's range) |
| F4 | IOU2 | Vlan23 `down/down` (VLAN/port membership – high confidence) |
| F5 | IOU2 | No DHCP pool |
| F6 | IOU3 | Vlan37 had no IP address |
| F7 | IOU3 | Vlan29, Vlan37 administratively down |
| F8 | IOU3 | `Pool_vlan29` network `201.57.68.64` (second and third octets swapped) |
| F9 | IOU3 | Et0/2 was an 802.1Q trunk; only VLANs 1 and 29 active |

How the faults were injected is documented separately (and honestly): [`docs/fault-injection.md`](docs/fault-injection.md).

## Troubleshooting Process

1. SVI / interface state – `show ip interface brief`
2. VLAN and port membership – `show vlan brief`, `show interface trunk`
3. Addressing vs. design – subnet arithmetic against the topology labels
4. Services – `show running-config | sec dhcp`
5. Core health – `show ip ospf neighbor`

Bottom-up order matters because the layers depend on each other: a shutdown SVI can hide addressing errors,
and addressing must be right before a DHCP pool can be judged. (The screenshots do not record the order in which
the checks were actually run.)

## Root Causes

| # | Root cause | Confidence |
|---|---|---|
| RC1 | Swapped digits (`86` for `68`) on IOU1 Vlan10 | CONFIRMED |
| RC2 | Shutdown SVIs (IOU1, IOU3) | CONFIRMED |
| RC3 | Wrong-subnet address on IOU2 Vlan23 | CONFIRMED |
| RC4 | VLAN 23 not active on IOU2's port | HIGH CONFIDENCE |
| RC5 | Missing DHCP pool on IOU2 | CONFIRMED |
| RC6 | No IP on IOU3 Vlan37 | CONFIRMED |
| RC8 | `Pool_vlan29` network typo | CONFIRMED |
| RC9 | IOU3 Et0/2 trunk / VLAN 37 inactive | CONFIRMED (state) |

## Corrective Actions

The fix commands were not captured in screenshots. Reconstructed examples (clearly labelled) are in
[`configs/reconstructed-fix-commands.txt`](configs/reconstructed-fix-commands.txt). The resulting state
is proven by the "after" screenshots.

## Verification

| Check | Result | Evidence |
|---|---|---|
| All 5 SVIs up/up with design gateways | Verified | [IOU1](evidence/02-after-troubleshooting/08-iou1-show-ip-interface-brief.png), [IOU2](evidence/02-after-troubleshooting/10-iou2-show-ip-interface-brief.png), [IOU3](evidence/02-after-troubleshooting/13-iou3-show-ip-interface-brief.png) |
| VLAN → port mapping | Verified | [IOU1](evidence/02-after-troubleshooting/07-iou1-show-vlan-brief.png), [IOU2](evidence/02-after-troubleshooting/09-iou2-show-vlan-brief.png), [IOU3](evidence/02-after-troubleshooting/12-iou3-show-vlan-brief.png) |
| DHCP pools match subnets | Verified (config only) | [IOU2](evidence/02-after-troubleshooting/11-iou2-show-running-config-sec-dhcp.png), [IOU3](evidence/02-after-troubleshooting/14-iou3-show-running-config-sec-dhcp.png) |
| OSPF neighbours FULL | Verified | [R1](evidence/03-ospf-neighbors/15-r1-show-ip-ospf-neighbor.png), [R2](evidence/03-ospf-neighbors/16-r2-show-ip-ospf-neighbor.png), [R3](evidence/03-ospf-neighbors/17-r3-show-ip-ospf-neighbor.png) |
| Ping, DHCP leases, routing tables | **Not captured** | – |

### Before / after example – IOU1 Vlan10

| Before | After |
|---|---|
| ![before](evidence/01-before-troubleshooting/01-iou1-show-ip-interface-brief.png) | ![after](evidence/02-after-troubleshooting/08-iou1-show-ip-interface-brief.png) |

## Lessons Learned

- `administratively down` (configuration) and `down/down` (VLAN/port state) point to different causes
- `show ip interface brief` hides masks; check the running config as well
- Compare every address with the subnet plan; swapped digits look plausible
- An SVI needs its VLAN to exist and an up port in it
- Fix lower layers first; judge services (DHCP) last
- Capture ping and routing-table output to prove recovery, not just configuration

## Skills Demonstrated

VLAN and trunk troubleshooting · IPv4 subnetting · SVI/gateway configuration · DHCP pool review ·
OSPF neighbour verification · CLI comparison · root-cause analysis

## Evidence

- [`evidence/`](evidence/) – 17 numbered CLI screenshots (before / after / OSPF)
- [`docs/evidence-index.md`](docs/evidence-index.md) – ID → file → command mapping
- [`docs/troubleshooting-report.md`](docs/troubleshooting-report.md) – full case study
- [`docs/screenshot-checklist.md`](docs/screenshot-checklist.md) – what was captured and what is missing

## Limitations

- No ping, traceroute, DHCP-lease or `show ip route` output: **end-to-end connectivity is unproven**
- No "before" `show vlan brief` for any switch; IOU2's VLAN fault is therefore high-confidence, not confirmed
- No OSPF before-state: no OSPF fault is claimed
- IOU uplink ports (IOU1 Et0/2, IOU2 Et0/0, IOU3 Et0/0) show `unassigned` and sit in VLAN 1; the Layer-3 link to the routers is not evidenced
- Fault-injection and fix commands were not recorded; fixes in this repo are reconstructed and labelled
- Downstream switches, PCs and IOU1 DHCP are not covered
- VLAN 29's design (30 hosts plus a gateway in a /27) is tight (inference from the topology labels)

## Repository Structure

```text
.
├── README.md
├── topology/topology-design.png
├── evidence/{01-before-troubleshooting,02-after-troubleshooting,03-ospf-neighbors}/
├── docs/{troubleshooting-report,fault-injection,screenshot-checklist,evidence-index}.md
└── configs/{observed-dhcp-pools,reconstructed-fix-commands}.txt
```
# gns3-multilayer-network-troubleshooting
