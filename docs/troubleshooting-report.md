# Network Troubleshooting Case Study

> Evidence-based report. Every claim is tied to a screenshot ID (`E01`–`E17`, `T0`) and labelled
> **CONFIRMED**, **HIGH CONFIDENCE**, **INFERENCE** or **UNKNOWN**. See [`evidence-index.md`](evidence-index.md)
> for the ID → file mapping.

**Confidence labels**

| Label | Meaning |
|---|---|
| CONFIRMED | A screenshot directly shows it |
| HIGH CONFIDENCE | Several screenshots point to it; not directly shown |
| INFERENCE | Reasonable reading; the evidence does not settle it |
| UNKNOWN | Not enough evidence |

---

## 1. Lab Title

**Layer-2/Layer-3 Edge Fault Troubleshooting in a Multi-VLAN GNS3 Network: SVI Addressing, Shutdown SVIs, VLAN/Trunk Misconfiguration and DHCP Pool Errors, with OSPF Core Check**

---

## 2. Executive Summary

The lab is a GNS3 network built around three Cisco IOU Layer-3 switches (IOU1, IOU2, IOU3), each serving
one or two VLAN subnets carved from `201.68.57.0/24`, and a three-router OSPF core (R1, R2, R3) using
`13.34.x.x/30` links (T0). The intended behaviour is that each VLAN has a working gateway SVI and, on IOU2
and IOU3, a working DHCP pool, with the routers exchanging routes over OSPF.

The "before" screenshots show several faults at the access/edge layer: an IP with swapped digits on IOU1 Vlan10
(`201.86.57.142`), a wrong IP on IOU2 Vlan23 (`201.68.57.114`, which belongs to VLAN 4's range), no IP on
IOU3 Vlan37, SVIs administratively shut down on IOU1 and IOU3, a mistyped DHCP network on IOU3
(`201.57.68.64`), no DHCP configuration on IOU2, and an IOU3 `Et0/2` port that was an 802.1Q trunk where
VLAN 37 was not active. The "after" screenshots show each of these corrected: SVIs up/up with the
topology's gateway addresses, access ports in the right VLANs, and DHCP pools matching their subnets. All
three routers show OSPF neighbours in `FULL` state. **End-to-end reachability (ping, routing table, DHCP
leases) is not shown in any screenshot and is therefore not claimed.**

---

## 3. Scenario and Objective

**Intended behaviour (taken from the design labels in T0):**

| Item | Value | Source |
|---|---|---|
| Parent network | `201.68.57.0/24` | T0 (CONFIRMED) |
| One gateway (DG) per VLAN, last usable host of each subnet | see §4 | T0 (CONFIRMED) |
| Router core links | `13.34.49.0/30` – `13.34.54.0/30` | T0 (CONFIRMED) |
| OSPF between R1, R2, R3 | neighbours FULL | E15–E17 (CONFIRMED) |

**Objective:** make every VLAN gateway reachable and correctly addressed, make DHCP pools match their
subnets, and confirm the router core is converged.

**Assumptions (not proven by screenshots):**

- T0 is the *intended* design, not a snapshot of the working end state (INFERENCE; it carries design
  annotations such as `HOSTS: 24`).
- The faults were deliberately injected by the author (stated by the author; the injection commands are not
  in the screenshots).
- Hosts in each VLAN are meant to reach hosts in other VLANs through the routed core. No screenshot tests this.

---

## 4. Network Topology

### 4.1 Description (from T0)

- 3 × IOU Layer-3 switches: **IOU1**, **IOU2**, **IOU3**
- 3 × routers: **R1**, **R2**, **R3** (FastEthernet interfaces)
- 5 × downstream Ethernet switches: Switch1–Switch5 (GNS3 switches; their VLAN configuration is not visible)
- 9 × VPCS hosts: PC1, PC4 (VLAN 4); PC6, PC3 (VLAN 10); PC9, PC7 (VLAN 23); PC2, PC8 (VLAN 29); PC5 (VLAN 37).
  The design labels give much larger "HOSTS" counts (e.g. 60 for VLAN 37), so the drawn PCs are samples (INFERENCE).

### 4.2 ASCII topology (relationships supported by T0 and the interface-count evidence)

```text
                          VLAN 23  201.68.57.144/28   DG .158
                           PC9  PC7
                             \  /
                            Switch4
                               |
                            [IOU2] e0/1 (VLAN 23)
                               | e0/0   13.34.54.0/30  (IOU2 .1 / R3 .2)
                              [R3]
              13.34.51.0/30 /      \ 13.34.52.0/30
                   (R1 .1 / R3 .2)  (R3 .1 / R2 .2)
                          /          \
 13.34.49.0/30         [R1] ------- [R2]         13.34.53.0/30
 (IOU1 .1 / R1 .2)           13.34.50.0/30      (IOU3 .1 / R2 .2)
        |                    (R1 .1 / R2 .2)           |
     e0/2 [IOU1]                                  [IOU3] e0/0
   e0/0 /      \ e0/1                          e0/1 /      \ e0/2
   Switch1    Switch2                        Switch3      Switch5
   PC1 PC4    PC6 PC3                        PC2 PC8       PC5
   VLAN 4     VLAN 10                        VLAN 29       VLAN 37
```

Port-to-VLAN assignments on the IOU switches come from E07, E09, E12 (CONFIRMED). The mapping of IOU
ports to the drawn links (e.g. IOU3 `e0/1` → Switch3) is HIGH CONFIDENCE: the port labels in T0 are small
and partly overlapping, but they agree with the `show vlan brief` port lists.

### 4.3 IP / VLAN table

| Device | Interface | VLAN | IP Address | Subnet | Gateway | Evidence |
|---|---|---|---|---|---|---|
| IOU1 | Vlan4 | 4 | 201.68.57.126 | 201.68.57.96/27 | – (is the gateway) | T0, E08 |
| IOU1 | Vlan10 | 10 | 201.68.57.142 | 201.68.57.128/28 | – (is the gateway) | T0, E08 |
| IOU2 | Vlan23 | 23 | 201.68.57.158 | 201.68.57.144/28 | – (is the gateway) | T0, E10 |
| IOU3 | Vlan29 | 29 | 201.68.57.94 | 201.68.57.64/27 | – (is the gateway) | T0, E13 |
| IOU3 | Vlan37 | 37 | 201.68.57.62 | 201.68.57.0/26 | – (is the gateway) | T0, E13 |
| IOU1/2/3 | Vlan1 | 1 | unassigned (admin down) | – | – | E01, E02, E04 |
| IOU1/2/3 | Ethernet physical ports | – | unassigned | – | – | E01–E13 |
| R1–R3 | Fa/Gi interfaces | – | `13.34.49–54.x/30` per T0; **no router interface output in screenshots** | /30 | – | T0 only |
| Switch1–5 / PCs | – | – | Not visible | – | – | T0 labels only |

Subnet masks are taken from the design labels and DHCP pools; `show ip interface brief` does not display
masks, so SVI masks are **UNKNOWN** from CLI evidence.

### 4.4 Address plan sanity check (arithmetic done by the author of this report)

| VLAN | Network | Usable range | Design gateway | Design hosts | Fits? |
|---|---|---|---|---|---|
| 37 | 201.68.57.0/26 | .1–.62 | .62 | 60 | Yes (60 + gateway = 61 ≤ 62) |
| 29 | 201.68.57.64/27 | .65–.94 | .94 | 30 | **Tight: 30 hosts + gateway = 31 > 30 usable** unless the gateway is counted inside the 30 (INFERENCE) |
| 4 | 201.68.57.96/27 | .97–.126 | .126 | 24 | Yes |
| 10 | 201.68.57.128/28 | .129–.142 | .142 | 13 | Yes (13 + gateway = 14 = 14 usable, no spare) |
| 23 | 201.68.57.144/28 | .145–.158 | .158 | 9 | Yes |

No ranges overlap (HIGH CONFIDENCE, from arithmetic on the T0 labels).

---

## 5. Technologies Used

| Technology | Where Used | Evidence | Confidence |
|---|---|---|---|
| VLANs | IOU1 (4, 10), IOU2 (23), IOU3 (29, 37) | E07, E09, E12 | CONFIRMED |
| Access ports | IOU1 Et0/0, Et0/1; IOU2 Et0/1; IOU3 Et0/1, Et0/2 (after) | E07, E09, E12 | CONFIRMED (they appear in `show vlan brief`, which lists non-trunk ports) |
| 802.1Q trunking | IOU3 Et0/2 (before) | E06 | CONFIRMED |
| SVIs / inter-VLAN gateways | Vlan4, 10, 23, 29, 37 | E08, E10, E13 | CONFIRMED |
| IPv4 subnetting (VLSM) | Whole design | T0 | CONFIRMED |
| DHCP server pools | IOU2 `Pool_23`; IOU3 `Pool_vlan29`, `Pool_vlan37` | E11, E14, E05 | CONFIRMED |
| OSPF | R1, R2, R3 | E15–E17 | CONFIRMED (neighbours FULL; area, network statements and config not visible) |
| Routed IOU↔router links | – | Physical ports show `unassigned` | **Not evidenced** |
| ACL, NAT, DNS, NTP, static routes | – | none | **Not evidenced – not claimed** |

---

## 6. Initial Faulty State

All "before" evidence is CLI output taken on the three IOU switches. `Method NVRAM` on an SVI address means
the address was loaded from the startup configuration at boot (CONFIRMED for those addresses). That the whole
"before" state was a saved, reloaded configuration is INFERENCE: IOU3 Vlan37 shows `Method unset`, and the
trunk output has no method column.

**What was expected:** each SVI up/up with its T0 gateway; DHCP pools matching their VLAN subnets; every
VLAN a correct access port.

**What was observed:**

- IOU1: `Vlan4` `201.68.57.126` and `Vlan10` `201.86.57.142`, both **administratively down** (E01).
- IOU2: `Vlan23` `201.68.57.114`, **down/down** (E02); **no DHCP configuration lines at all** (E03).
- IOU3: `Vlan29` `201.68.57.94` and `Vlan37` unassigned, both **administratively down** (E04); DHCP pool
  `Pool_vlan29` with network `201.57.68.64` (E05); `Et0/2` is an 802.1Q trunk and only VLANs 1 and 29 are
  active (E06).

**What could not be determined:** which hosts could or could not ping, because there is no ping,
traceroute or VPCS output in the evidence.

### Initial Evidence

| Evidence | Observation | Confidence |
|---|---|---|
| E01 | IOU1 `Vlan10` = `201.86.57.142` (T0 says `201.68.57.142`); Vlan4/Vlan10 `administratively down` | CONFIRMED |
| E02 | IOU2 `Vlan23` = `201.68.57.114`, `down/down`, method NVRAM | CONFIRMED |
| E03 | `show running-config \| sec dhcp` on IOU2 returns nothing | CONFIRMED (no DHCP lines; whether the DHCP service is otherwise disabled is not shown) |
| E04 | IOU3 `Vlan37` unassigned; `Vlan29` and `Vlan37` administratively down | CONFIRMED |
| E05 | IOU3 `Pool_vlan29`: network `201.57.68.64 255.255.255.224`, router `201.68.57.94`. `Pool_vlan37`: network `201.68.57.0 255.255.255.192`, router `201.68.57.62` (matches T0) | CONFIRMED – only `Pool_vlan29` is wrong |
| E06 | IOU3 `show interface trunk`: Et0/2 mode `on`, 802.1q, trunking, native VLAN 1; active VLANs `1,29` | CONFIRMED |

---

## 7. Observed Symptoms

| # | Symptom | Evidence | Affected Area | Confidence |
|---|---|---|---|---|
| S1 | IOU1 Vlan4 and Vlan10 SVIs are administratively down | E01 | VLAN 4 and 10 gateways | CONFIRMED |
| S2 | IOU1 Vlan10 holds an address that is not in VLAN 10's subnet / differs from the design gateway | E01 vs T0 | VLAN 10 | CONFIRMED |
| S3 | IOU2 Vlan23 is down/down (not admin down) | E02 | VLAN 23 gateway | CONFIRMED |
| S4 | IOU2 Vlan23 address falls inside VLAN 4's `/27` (`.96–.127`), not VLAN 23's `/28` (`.144–.159`) | E02 + T0 arithmetic | VLAN 23 | CONFIRMED |
| S5 | IOU2 has no DHCP configuration | E03 | VLAN 23 clients | CONFIRMED |
| S6 | IOU3 Vlan37 has no IP address | E04 | VLAN 37 gateway | CONFIRMED |
| S7 | IOU3 Vlan29 and Vlan37 are administratively down | E04 | VLAN 29/37 gateways | CONFIRMED |
| S8 | IOU3 `Pool_vlan29` network does not match the VLAN 29 subnet | E05 vs E04/T0 | VLAN 29 DHCP clients | CONFIRMED |
| S9 | IOU3 Et0/2 is an 802.1Q trunk; VLAN 37 not in the active list | E06 | VLAN 37 | CONFIRMED |

Symptoms are listed without asserting causes; causes are in §9.

---

## 8. Troubleshooting Timeline

**Chronology note:** the screenshots carry no timestamps. The order below is reconstructed from
before/after pairs and the CLI prompt state (INFERENCE for the exact order within a phase; CONFIRMED for
before-vs-after order, which is stated in the original filenames).

### Step 1 — Review the design (reference)

**Test/Command:** none (visual reference)

**Observed Output:** T0 lists each VLAN's subnet, host count and default gateway.

**Interpretation:** it gives the "known-good" values to compare CLI output against.

**Next Investigation:** compare SVI addresses with the design.

**Finding:** the design is internally consistent (§4.4). **HIGH CONFIDENCE**

**Evidence:** `T0` – `topology/topology-design.png`

### Step 2 — Check SVI state and addressing on IOU1

**Test/Command:**

```text
IOU1(config)#do show ip interface brief
```

**Observed Output:** `Vlan4 201.68.57.126 YES NVRAM administratively down down`; `Vlan10 201.86.57.142 YES NVRAM administratively down down` (E01).

**Interpretation:** two separate problems on one device. (a) Both SVIs are shut. (b) Vlan10's address has
the digits of the second octet swapped compared with T0 (`86` instead of `68`).

**Next Investigation:** check VLAN membership of the switch ports.

**Finding:** shutdown SVIs and Vlan10 address error. **CONFIRMED**

**Evidence:** E01

### Step 3 — Check SVI state and DHCP on IOU2

**Test/Command:**

```text
IOU2#show ip interface brief
IOU2#show running-config | sec dhcp
```

**Observed Output:** `Vlan23 201.68.57.114 YES NVRAM down down` (E02); the DHCP section is empty (E03).

**Interpretation:** `down/down` differs from `administratively down`. An SVI shows line-protocol down
when its VLAN is missing from the VLAN database or when no up port is in that VLAN. All physical ports show
`up/up`, so the port was up but evidently was not an active member of VLAN 23 (HIGH CONFIDENCE; no *before*
`show vlan brief` for IOU2 exists to prove it). The address `.114` is a valid host address in VLAN 4's range
and would conflict with that subnet's plan.

**Next Investigation:** inspect `show vlan brief` for VLAN 23, then fix the address, then build the DHCP pool.

**Finding:** wrong SVI address (**CONFIRMED**); VLAN 23 not active on its port (**HIGH CONFIDENCE**); no DHCP pool (**CONFIRMED** that no DHCP lines exist).

**Evidence:** E02, E03, T0

### Step 4 — Check SVI state, DHCP and trunking on IOU3

**Test/Command:**

```text
IOU3#show ip interface brief
IOU3#show running-config | sec dhcp
IOU3#show interface trunk
```

**Observed Output:**

- Vlan29 `201.68.57.94` NVRAM admin down; Vlan37 unassigned, admin down (E04)
- `Pool_vlan29 network 201.57.68.64 255.255.255.224`, `default-router 201.68.57.94`;
  `Pool_vlan37 network 201.68.57.0 255.255.255.192`, `default-router 201.68.57.62` (E05)
- `Et0/2 on 802.1q trunking 1`; allowed `1-4094`; allowed and active `1,29`; forwarding `1,29` (E06)

**Interpretation:**

- VLAN 29's pool serves `201.57.68.64/27`, a subnet that does not contain the gateway `201.68.57.94`, so
  clients on VLAN 29 would not get a lease in the right subnet.
- The trunk on Et0/2 reports only VLANs 1 and 29 as active, so **VLAN 37 did not exist/was not active** on
  IOU3 at that point. Et0/2 is the port that, after the fix, carries VLAN 37 as an access port (E12).

**Next Investigation:** fix VLAN/port membership, then bring the SVIs up, then correct the pool.

**Finding:** pool typo (**CONFIRMED**); Et0/2 misconfigured as a trunk (**CONFIRMED** that it was a trunk; **HIGH CONFIDENCE** that this was a fault because the port serves a single-VLAN segment per T0 and later shows as an access port).

**Evidence:** E04, E05, E06

### Step 5 — Corrections applied (not shown as commands)

The screenshots do not show the typed fix commands. Only the post-fix state is visible. See §10 for
**reconstructed** commands, clearly labelled.

### Step 6 — Verify VLAN membership after the fix

**Test/Command:**

```text
IOU1(config-if)#do sh vlan brief
IOU2(config)#do sho vlan brief
IOU3(dhcp-config)#do show vlan brief
```

**Observed Output:**

| Switch | VLAN → port | Evidence |
|---|---|---|
| IOU1 | VLAN 4 → Et0/0; VLAN 10 → Et0/1 | E07 |
| IOU2 | VLAN 23 → Et0/1 | E09 |
| IOU3 | VLAN 29 → Et0/1; VLAN 37 → Et0/2 | E12 |

All other ports, including each IOU's uplink (IOU1 Et0/2, IOU2 Et0/0, IOU3 Et0/0), are in VLAN 1.

**Interpretation:** VLAN names are the auto-generated `VLAN00xx` style (INFERENCE that the VLANs were
created implicitly). IOU3 Et0/2 is now listed under VLAN 37, which means it is no longer a trunk (a trunk
port is not listed in `show vlan brief`). **CONFIRMED** (by E06 vs E12).

**Next Investigation:** SVI state.

**Finding:** VLAN/port membership matches T0. **CONFIRMED**

**Evidence:** E07, E09, E12

### Step 7 — Verify SVI state after the fix

**Test/Command:**

```text
IOU1(config-if)#do show ip interface brief
IOU2(config)#do sho ip inte brief
IOU3(dhcp-config)#do sho ip interfac brief
```

**Observed Output:**

| SVI | Before | After |
|---|---|---|
| IOU1 Vlan4 | `.126` NVRAM, admin down/down | `.126` **manual**, up/up (E08) |
| IOU1 Vlan10 | `201.86.57.142` NVRAM, admin down/down | `201.68.57.142` manual, up/up (E08) |
| IOU2 Vlan23 | `201.68.57.114` NVRAM, down/down | `201.68.57.158` manual, up/up (E10) |
| IOU3 Vlan29 | `.94` NVRAM, admin down/down | `.94` NVRAM, up/up (E13) |
| IOU3 Vlan37 | unassigned, admin down/down | `201.68.57.62` manual, up/up (E13) |

**Interpretation:** `manual` marks addresses entered since the last boot. IOU1 Vlan4's address is the same
value but now `manual`, which suggests it was re-entered (INFERENCE). A cropped, unreadable line
(`...ged 201.68.57.97.`) sits above the output in E08; it is not used as evidence.

**Next Investigation:** DHCP.

**Finding:** all five SVIs up/up with the T0 gateways. **CONFIRMED**

**Evidence:** E01/E08, E02/E10, E04/E13

### Step 8 — Verify DHCP pools after the fix

**Test/Command:**

```text
IOU2(config)#do show running-config | sec dhcp
IOU3(dhcp-config)#do sh running-config | sec dhcp
```

**Observed Output:**

- IOU2: `ip dhcp pool Pool_23` / `network 201.68.57.144 255.255.255.240` / `default-router 201.68.57.158` (E11)
- IOU3: `Pool_vlan29` `network 201.68.57.64 255.255.255.224`, router `201.68.57.94`;
  `Pool_vlan37` `network 201.68.57.0 255.255.255.192`, router `201.68.57.62` (E14)

**Interpretation:** pools now match their subnets and gateways. The IOU3 prompt `(dhcp-config)#` shows the
pool was being edited when the "after" screenshots were taken.

**Next Investigation:** that clients actually obtain leases (`show ip dhcp binding`, VPCS `ip dhcp`) – **not captured**.

**Finding:** pool definitions are correct. **CONFIRMED**. DHCP *operation* is **UNKNOWN**.

**Evidence:** E11, E14 (vs E03, E05)

### Step 9 — Check the OSPF core

**Test/Command:**

```text
R1(config-if)#do show ip ospf neig
R2(config-if)#do show ip ospf nei
R3(config-if)#do show ip ospf neigh
```

**Observed Output:**

| Router | Neighbour ID | State | Address | Interface |
|---|---|---|---|---|
| R1 | 13.34.53.2 | FULL/BDR | 13.34.50.2 | FastEthernet0/1 |
| R1 | 13.34.54.2 | FULL/BDR | 13.34.51.2 | FastEthernet0/0 |
| R2 | 13.34.49.2 | FULL/DR | 13.34.50.1 | FastEthernet0/1 |
| R2 | 13.34.54.2 | FULL/BDR | 13.34.52.1 | FastEthernet0/0 |
| R3 | 13.34.53.2 | FULL/DR | 13.34.52.2 | FastEthernet0/1 |
| R3 | 13.34.49.2 | FULL/DR | 13.34.51.1 | FastEthernet0/0 |

**Interpretation:** each router has two FULL neighbours, forming the R1–R2–R3 triangle and matching the
`/30` links in T0 (`13.34.50.0`, `13.34.51.0`, `13.34.52.0`). Router IDs appear to be R1 = `13.34.49.2`,
R2 = `13.34.53.2`, R3 = `13.34.54.2` (HIGH CONFIDENCE from the neighbour/address cross-reference). How
those IDs were set is not visible.

**Next Investigation:** `show ip route` / `show ip ospf interface` to see what networks are advertised, and
whether the IOU subnets reach the core.

**Finding:** OSPF adjacencies up. **CONFIRMED**. No before-state exists, so **no OSPF fault is claimed**.

**Evidence:** E15, E16, E17

### Recommended Additional Evidence (not performed)

`show ip route`, `show ip ospf interface brief`, `ping`/`traceroute` between VLAN hosts, `show ip dhcp binding`,
and the IOU uplink configuration. See §20.

---

## 9. Root Cause Analysis

| # | Root Cause | Technology | Symptom Caused | Evidence | Confidence |
|---|---|---|---|---|---|
| RC1 | Vlan10 configured with `201.86.57.142` (digits `86`/`68` swapped) | IPv4 addressing | S2 | E01, E08, T0 | CONFIRMED |
| RC2 | IOU1 Vlan4 / Vlan10 SVIs shut down | SVI / interface state | S1 | E01, E08 | CONFIRMED |
| RC3 | IOU2 Vlan23 given `201.68.57.114` (another subnet's range) | IPv4 addressing | S4 | E02, E10, T0 | CONFIRMED |
| RC4 | VLAN 23 not active on IOU2's access port | VLAN | S3 | E02 (indirect), E09 | HIGH CONFIDENCE |
| RC5 | No DHCP pool on IOU2 | DHCP | S5 | E03, E11 | CONFIRMED |
| RC6 | IOU3 Vlan37 had no IP address | IPv4 / SVI | S6 | E04, E13 | CONFIRMED |
| RC7 | IOU3 Vlan29 / Vlan37 SVIs shut down | SVI / interface state | S7 | E04, E13 | CONFIRMED |
| RC8 | `Pool_vlan29` network `201.57.68.64` (second and third octets swapped: `57.68` for `68.57`) | DHCP / IPv4 | S8 | E05, E14 | CONFIRMED |
| RC9 | IOU3 Et0/2 configured as trunk; VLAN 37 absent/inactive | VLAN / trunking | S9 | E06, E12 | CONFIRMED (state) / HIGH CONFIDENCE (that it was a fault) |

### Root Cause #1 — IOU1 Vlan10 address with swapped digits

- **Problem:** `201.86.57.142` instead of `201.68.57.142`.
- **Evidence:** E01 (before) vs E08 (after) vs T0 (DG label for VLAN 10).
- **Impact:** hosts in VLAN 10 would be pointed at a gateway that is not in their subnet; the SVI is also not
  in the `201.68.57.0/24` plan.
- **Why it caused the symptom:** a gateway outside the host subnet cannot be reached at Layer 2/3 by hosts using the T0 gateway `201.68.57.142`.
- **Confidence:** CONFIRMED

### Root Cause #2 — Shutdown SVIs (IOU1 and IOU3)

- **Problem:** `administratively down` on Vlan4, Vlan10 (IOU1) and Vlan29, Vlan37 (IOU3).
- **Evidence:** E01, E04; cleared in E08, E13.
- **Impact:** an SVI that is shut does not route or answer for its subnet, so even correct addressing gives no gateway.
- **Why:** `administratively down` is a configured shutdown, not a link failure.
- **Confidence:** CONFIRMED
- **Interaction:** this fault would *mask* RC1, RC6 and RC8 at test time; a ping to the gateway fails regardless of whether its address is right.

### Root Cause #3/#4 — IOU2 Vlan23 address and state

- **Problem:** wrong address (`.114`) and `down/down` state.
- **Evidence:** E02, E10, E09, T0.
- **Impact:** VLAN 23 clients would have no valid gateway at `201.68.57.158`.
- **Why:** `.114` is in VLAN 4's `201.68.57.96/27`; `down/down` means no active member port for the VLAN.
- **Confidence:** address CONFIRMED; port/VLAN membership cause HIGH CONFIDENCE.

### Root Cause #5 — Missing DHCP pool on IOU2

- **Problem:** nothing in `sec dhcp`.
- **Evidence:** E03 vs E11.
- **Impact:** VLAN 23 hosts would receive no DHCP lease from IOU2 (if relying on DHCP; whether the PCs used static or DHCP addressing is not shown).
- **Confidence:** CONFIRMED (absence of configuration); impact INFERENCE.

### Root Cause #6/#7 — IOU3 Vlan37 and shutdown SVIs

- Covered above. Vlan37 unassigned and admin down (E04) → `201.68.57.62` up/up (E13). **CONFIRMED**

### Root Cause #8 — DHCP pool network typo (IOU3 VLAN 29)

- **Problem:** `network 201.57.68.64 255.255.255.224`.
- **Evidence:** E05; corrected in E14.
- **Impact:** leases, if issued, would be from a subnet that does not contain the `default-router`.
- **Confidence:** CONFIRMED

### Root Cause #9 — IOU3 Et0/2 trunk / VLAN 37 inactive

- **Problem:** Et0/2 trunking `on` with 802.1q; only VLANs 1 and 29 active.
- **Evidence:** E06 vs E12 (Et0/2 listed in VLAN 37).
- **Impact (INFERENCE):** with VLAN 37 absent from the active list, the VLAN 37 segment had no active VLAN to belong to and the SVI would have had no VLAN to bind to.
- **Why:** an SVI needs its VLAN to exist and at least one up port in it.
- **Confidence:** CONFIRMED / HIGH CONFIDENCE (see table).

**How the faults interacted (INFERENCE – reasoning about dependencies; no screenshot shows the order in which
they were found or fixed):** (1) shutdown SVIs would make every gateway test fail alike, hiding the addressing
errors; (2) the VLAN 37 absence would make an IP on Vlan37 pointless until the VLAN existed; (3) the DHCP pool
typo would only matter once the SVI was up and a client requested an address.

---

## 10. Corrective Actions

> The fix commands are **not visible** in any screenshot. The snippets below are **reconstructed examples —
> not directly visible in the evidence** and are not claimed as commands you executed. The *resulting
> state* is what the "after" screenshots prove.

### Fix #1 — IOU1 Vlan10 address and shutdown

- **Incorrect State:** `201.86.57.142`, admin down (E01).
- **Correction (reconstructed):**

```text
interface Vlan10
 ip address 201.68.57.142 255.255.255.240
 no shutdown
```

- **Expected Effect / Proof:** `Vlan10 201.68.57.142 manual up up` (E08). Mask `/28` comes from T0.

### Fix #2 — IOU1 Vlan4 shutdown

```text
interface Vlan4
 no shutdown
```

- Proof: `Vlan4 201.68.57.126 manual up up` (E08). Mask `/27` from T0.
- Note: the method changed from NVRAM to `manual` with the same address, which suggests the address was re-entered (INFERENCE); the reconstruction therefore also includes the `ip address` line in `configs/reconstructed-fix-commands.txt`.

### Fix #3 — IOU2 Vlan23 address, VLAN membership

```text
interface Vlan23
 ip address 201.68.57.158 255.255.255.240
 no shutdown
!
interface Ethernet0/1
 switchport mode access
 switchport access vlan 23
```

- Proof: E09 (VLAN 23 on Et0/1), E10 (`Vlan23 201.68.57.158 manual up up`). Whether `switchport mode access` was typed is not visible.

### Fix #4 — IOU2 DHCP pool

- **Directly visible result (E11):**

```text
ip dhcp pool Pool_23
 network 201.68.57.144 255.255.255.240
 default-router 201.68.57.158
```

- This block is the *observed result*, not a reconstruction.

### Fix #5 — IOU3 Vlan37 address, shutdowns, Et0/2

```text
interface Vlan37
 ip address 201.68.57.62 255.255.255.192
 no shutdown
interface Vlan29
 no shutdown
interface Ethernet0/2
 switchport mode access
 switchport access vlan 37
```

- Proof: E12 (VLAN 37 on Et0/2), E13 (`Vlan29 up up`, `Vlan37 .62 manual up up`).

### Fix #6 — IOU3 Pool_vlan29 network

- **Observed result (E14):**

```text
ip dhcp pool Pool_vlan29
 network 201.68.57.64 255.255.255.224
 default-router 201.68.57.94
```

---

## 11. Before vs After Evidence

| Area | Before | After | Evidence |
|---|---|---|---|
| VLAN membership (IOU3) | Et0/2 trunk; active VLANs `1,29` | Et0/1 → VLAN 29, Et0/2 → VLAN 37 | E06 → E12 |
| VLAN membership (IOU1/IOU2) | Not captured | IOU1 VLAN 4/10; IOU2 VLAN 23 | E07, E09 (no before) |
| SVI state IOU1 | Vlan4, Vlan10 admin down | up/up | E01 → E08 |
| SVI addressing IOU1 | Vlan10 `201.86.57.142` | `201.68.57.142` | E01 → E08 |
| SVI IOU2 | `201.68.57.114` down/down | `201.68.57.158` up/up | E02 → E10 |
| SVI IOU3 | Vlan29 admin down; Vlan37 unassigned | Vlan29 up/up; Vlan37 `.62` up/up | E04 → E13 |
| DHCP IOU2 | none | `Pool_23` | E03 → E11 |
| DHCP IOU3 | `Pool_vlan29` `201.57.68.64` | `201.68.57.64` | E05 → E14 |
| Trunk | Et0/2 trunking | Et0/2 access VLAN 37 (not in trunk listing; no post-fix `show interface trunk`) | E06, E12 |
| OSPF | Not captured | 6 neighbour entries, all FULL (3 adjacencies seen from both ends) | E15–E17 |
| Routing table | Not captured | Not captured | – |
| Connectivity | Not captured | Not captured | – |

The evidence demonstrates that **configuration-level state** moved from faulty to correct on every pair
that has a "before". It does not demonstrate traffic flow.

---

## 12. Verification

| Test | Expected Result | Actual Result | Status | Evidence |
|---|---|---|---|---|
| IOU1 SVIs | Vlan4 `.126`, Vlan10 `.142`, up/up | as expected | **Verified (state)** | E08 |
| IOU2 SVI | Vlan23 `.158`, up/up | as expected | **Verified (state)** | E10 |
| IOU3 SVIs | Vlan29 `.94`, Vlan37 `.62`, up/up | as expected | **Verified (state)** | E13 |
| VLAN → port | per T0 | as expected | **Verified** | E07, E09, E12 |
| IOU2 DHCP pool | `201.68.57.144/28`, router `.158` | as expected | **Verified (config)** | E11 |
| IOU3 DHCP pools | `.64/27` router `.94`; `.0/26` router `.62` | as expected | **Verified (config)** | E14 |
| OSPF neighbours | FULL | 6 neighbour entries all FULL (R1–R2, R1–R3, R2–R3) | **Verified** | E15–E17 |
| DHCP lease to a client | lease in correct subnet | no output | **Not verified** | – |
| Host → gateway ping | success | no output | **Not verified** | – |
| Inter-VLAN ping | success | no output | **Not verified** | – |
| OSPF routes / `show ip route` | IOU subnets learned | no output | **Not verified** | – |
| IOU↔router link | `13.34.x.x` addresses on IOU uplinks | physical ports `unassigned`; uplink ports in VLAN 1 | **Open issue** – see §14 | E07–E13 |
| Trunk after fix | – | no output | **Not verified** | – |

---

## 13. Troubleshooting Methodology

The evidence is consistent with a bottom-up approach (the order in which checks were actually run is not recorded, so this is the recommended method, not a claimed sequence):

1. **Interface / SVI state** (`show ip interface brief`) – exposes admin-down, down/down and missing addresses at a glance.
2. **VLAN and port membership** (`show vlan brief`, `show interface trunk`) – explains why an SVI is down/down and shows trunk/access mistakes.
3. **IP addressing vs. design** – compare each SVI with the subnet plan; use subnet arithmetic to spot an address from the wrong range.
4. **Services on top** (`show running-config | sec dhcp`) – a DHCP pool is only meaningful if the SVI and subnet underneath are right.
5. **Core routing** (`show ip ospf neighbor`) – confirm the core is converged before blaming it for edge issues.
6. **End-to-end verification** (ping/traceroute/routing table) – the step the evidence is missing.

Working bottom-up matters because each layer depends on the one below: a DHCP pool cannot be judged while
its SVI is shut, and an SVI cannot come up until its VLAN is active.

---

## 14. What Made This Troubleshooting Difficult?

- **Masking (INFERENCE):** administratively-down SVIs on IOU1 and IOU3 would make every gateway test fail identically, hiding the address errors and the missing Vlan37 IP.
- **Two different "down" states:** IOU2's `down/down` pointed to a VLAN/port problem, while IOU1/IOU3's `administratively down` pointed to configuration. Treating them the same would have missed the VLAN issue.
- **Look-alike digits:** `201.86.57.142`, `201.57.68.64` – both are plausible-looking addresses. Only comparison with the design reveals them.
- **Symptom with several causes:** a missing lease on VLAN 29 could come from the pool typo, the shutdown SVI or the lack of a path to the DHCP server.
- **Layered dependencies (INFERENCE):** the shutdown SVIs, then address errors, then pool errors sit on top of each other, so each layer can only be tested after the one beneath is fixed. The screenshots do not record the order in which they were actually found.
- **Unresolved at the end of the evidence:** the IOU uplinks (IOU1 Et0/2, IOU2 Et0/0, IOU3 Et0/0) appear in VLAN 1 as switch ports, every physical port is `unassigned`, and Vlan1 is shut. No screenshot shows the `13.34.49/53/54.x` addresses shown on T0 being configured on the IOU side. Whether the IOU switches are connected to the routers at Layer 3 is **UNKNOWN**; this is the biggest gap in the proof of end-to-end function.

---

## 15. Lessons Learned

1. **`administratively down` and `down/down` mean different things** – one is configuration, the other is the Layer-1/2 state or VLAN membership.
2. **`show ip interface brief` does not show masks**; pair it with `show running-config` before trusting an address.
3. **Check addresses against the subnet plan, not just against "looks right"** – swapped digits and octets pass a visual check.
4. **An SVI depends on its VLAN existing and having an up port**; check `show vlan brief` before changing the SVI.
5. **A trunk port is not listed in `show vlan brief`** – use `show interface trunk` for it, and treat a trunk toward a single-VLAN host segment with suspicion.
6. **Fix lower layers first**; a DHCP pool review is premature while its SVI is shut.
7. **`Method NVRAM` vs `manual`** tells you whether a value came from startup config or was entered this session – useful for knowing what a reload would restore.
8. **Capture end-to-end proof.** Configuration state shows what *should* work; ping, `show ip route` and DHCP bindings show what *does*.

---

## 16. Skills Demonstrated

| Skill | Evidence |
|---|---|
| VLAN troubleshooting | E06 → E12; E07, E09 |
| Trunk troubleshooting | E06 (before-state read and diagnosed) |
| IPv4 / subnetting (VLSM) | §4.4 arithmetic; E01 vs T0; E05 |
| SVI / gateway configuration | E01–E04 → E08, E10, E13 |
| DHCP pool configuration | E03, E05 → E11, E14 |
| OSPF neighbour verification | E15–E17 |
| CLI reading / comparison | before-vs-after pairs throughout |
| Root-cause analysis | §9 (symptoms separated from causes, interactions explained) |

Not demonstrated by the evidence: inter-VLAN routing verification, routing-table analysis, ACLs, NAT, DNS, NTP.

---

## 17. Interview Explanation

"I built a GNS3 lab with three Layer-3 IOU switches and three OSPF routers and deliberately misconfigured the
switch edge. Compared with my design, the saved configs showed several problems: SVIs that were shut down,
a VLAN 10 gateway with two digits swapped, a VLAN 23 gateway taken from VLAN 4's range, a missing IP on
VLAN 37, a DHCP pool with the wrong network, and a port on IOU3 set as a trunk where VLAN 37 wasn't active.
My method is bottom-up: interface and SVI state first, then VLAN membership, then addressing against my subnet
table, then DHCP, then the OSPF neighbours. Shutdown SVIs can hide addressing errors, so those layers have to be
checked in order. After the fixes, all SVIs were up with the
right gateways, ports were in the right VLANs, and the DHCP pools matched their subnets. What I'd do
better is capture ping, routing-table and DHCP-lease output too — my evidence proves the configuration,
not end-to-end traffic. The main lesson is to compare every address with the plan rather than trusting a
quick look."

---

## 18. GitHub README

The README is in [`../README.md`](../README.md).

---

## 19. Suggested Repository Structure

```text
gns3-multilayer-network-troubleshooting/
├── README.md
├── LICENSE                  (add via GitHub – your name)
├── .gitignore
├── topology/
│   └── topology-design.png
├── evidence/
│   ├── 01-before-troubleshooting/   (E01–E06)
│   ├── 02-after-troubleshooting/    (E07–E14)
│   └── 03-ospf-neighbors/           (E15–E17)
├── docs/
│   ├── troubleshooting-report.md
│   ├── fault-injection.md
│   ├── screenshot-checklist.md
│   └── evidence-index.md
└── configs/
    ├── observed-dhcp-pools.txt
    └── reconstructed-fix-commands.txt
```

---

## 20. Recommended Missing Evidence

### Already provided

`show ip interface brief` (before/after, all 3 IOU), `show vlan brief` (after, all 3), DHCP sections (IOU2
before/after, IOU3 before/after), `show interface trunk` (IOU3 before), `show ip ospf neighbor` (R1–R3).

### Would strengthen the study (missing)

| Command / Test | Why |
|---|---|
| `show vlan brief` **before** on IOU1/IOU2/IOU3 | proves RC4 and the IOU3 VLAN 37 state directly |
| `show running-config interface vlan 4/10/23/29/37` | shows masks |
| `show running-config interface Ethernet0/2` (IOU3) before/after | proves the trunk → access change |
| `show interface trunk` on IOU3 after | confirms no trunk remains |
| IOU1 `show running-config \| sec dhcp` | VLAN 4/10 DHCP is not covered at all |
| IOU uplink config / `show ip interface brief` for `no switchport` ports | resolves §14 gap |
| `show ip route` on R1–R3 and IOU1–3 | shows which subnets are learned |
| `show ip ospf interface brief` | OSPF area and interfaces |
| VPCS: `ip dhcp`, `show ip` | proves lease |
| `ping` / `trace` from each VPCS to its gateway and to other VLANs | proves connectivity |
| `show ip dhcp binding` | proves leases |
| The fault-injection commands | proves what was injected (see `fault-injection.md`) |

---

## 21. Final Evidence Summary

| Finding | Evidence Available? | Confidence |
|---|---|---|
| IOU1 Vlan10 address had swapped digits | Yes | CONFIRMED |
| IOU1 SVIs were admin down | Yes | CONFIRMED |
| IOU2 Vlan23 address wrong | Yes | CONFIRMED |
| IOU2 Vlan23 VLAN/port membership fault | Partial (no before `show vlan brief`) | HIGH CONFIDENCE |
| IOU2 had no DHCP pool | Yes | CONFIRMED |
| IOU3 Vlan37 had no IP | Yes | CONFIRMED |
| IOU3 Vlan29/37 SVIs admin down | Yes | CONFIRMED |
| IOU3 Pool_vlan29 network typo | Yes | CONFIRMED |
| IOU3 Et0/2 was a trunk | Yes | CONFIRMED |
| Et0/2 trunk was a fault | Partial | HIGH CONFIDENCE |
| All SVIs up/up with design gateways after fix | Yes | CONFIRMED |
| OSPF neighbours FULL on R1–R3 | Yes | CONFIRMED |
| An OSPF fault existed | No before-state | UNKNOWN |
| Hosts can reach gateways | No | UNKNOWN |
| Inter-VLAN connectivity | No | UNKNOWN |
| DHCP leases issued | No | UNKNOWN |
| IOU↔router Layer-3 links configured | No (ports unassigned) | UNKNOWN |
| VLAN 29 design fits (30 hosts + gateway in a /27) | Arithmetic from T0 | INFERENCE |
