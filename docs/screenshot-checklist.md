# Screenshot Checklist

Use this for future labs so that every fault has a before-image, a diagnostic image, a fix and an after-image.

Naming pattern: `NN-device-command.png`, numbered in the order captured, in `evidence/<phase>/`.

## Per-fault checklist

- [ ] Intended design (topology + IP plan)
- [ ] Command used to inject the fault (screenshot of config mode)
- [ ] Symptom (failed ping, VPCS `show ip`, lack of lease)
- [ ] Diagnostic command output (before)
- [ ] The fix command(s)
- [ ] Same diagnostic command output (after)
- [ ] End-to-end test that proves recovery

## Status for this lab

| Item | Have? | File / note |
|---|---|---|
| Topology / IP plan | Yes | `topology/topology-design.png` |
| `show ip interface brief` before, IOU1/2/3 | Yes | E01, E02, E04 |
| `show ip interface brief` after, IOU1/2/3 | Yes | E08, E10, E13 |
| `show vlan brief` before | **No** | – |
| `show vlan brief` after, IOU1/2/3 | Yes | E07, E09, E12 |
| `show interface trunk` before (IOU3) | Yes | E06 |
| `show interface trunk` after | **No** | – |
| DHCP section before, IOU2/IOU3 | Yes | E03, E05 |
| DHCP section after, IOU2/IOU3 | Yes | E11, E14 |
| DHCP on IOU1 | **No** | – |
| Fault-injection commands | **No** | – |
| Fix commands | **No** | – |
| OSPF neighbours, R1–R3 | Yes | E15–E17 (no before) |
| `show ip route` | **No** | – |
| `show ip ospf interface brief` | **No** | – |
| IOU uplink configuration | **No** | – |
| VPCS `show ip` / DHCP lease | **No** | – |
| Ping host → gateway | **No** | – |
| Ping across VLANs | **No** | – |
| Traceroute across the core | **No** | – |

## Commands to capture next time

```text
show vlan brief
show interfaces trunk
show ip interface brief
show running-config interface <int>
show running-config | section dhcp
show ip dhcp binding
show ip route
show ip ospf neighbor
show ip ospf interface brief
ping <gateway>
traceroute <remote host>
```
VPCS: `ip dhcp`, `show ip`, `ping <gateway>`
