# Evidence Index

The screenshots have no timestamps. **Before/after order is CONFIRMED** (stated in the original filenames).
The order *within* each phase is a logical grouping by device, not a capture time.

Two screenshots were uploaded twice (identical SHA/MD5 content) and are stored once:
`Before_troubleshooting_SW1_Interfaces.png` and `After_troubleshooting_SW3_VLANS.png`.

Switch names in the original filenames (SW1/SW2/SW3) correspond to **IOU1/IOU2/IOU3**, as shown by the CLI prompts.

| ID | Phase | Device | Command shown | File | Original filename |
|---|---|---|---|---|---|
| T0 | Design | – | GNS3 topology with design labels | [`topology/topology-design.png`](../topology/topology-design.png) | `Screenshot_from_2026-09-16_13-32-33.png` |
| E01 | Before | IOU1 | `do show ip interface brief` | [`01-iou1-show-ip-interface-brief.png`](../evidence/01-before-troubleshooting/01-iou1-show-ip-interface-brief.png) | `Before_troubleshooting_SW1_Interfaces.png` |
| E02 | Before | IOU2 | `show ip interface brief` | [`02-iou2-show-ip-interface-brief.png`](../evidence/01-before-troubleshooting/02-iou2-show-ip-interface-brief.png) | `Before_troubleshooting_SW2_VLANS_interfaces.png` |
| E03 | Before | IOU2 | `show running-config \| sec dhcp` (empty) | [`03-iou2-show-running-config-sec-dhcp.png`](../evidence/01-before-troubleshooting/03-iou2-show-running-config-sec-dhcp.png) | `Before_Troubleshooting_DHCP_SW2.png` |
| E04 | Before | IOU3 | `show ip interface brief` | [`04-iou3-show-ip-interface-brief.png`](../evidence/01-before-troubleshooting/04-iou3-show-ip-interface-brief.png) | `Before_troubleshooting_SW3_interfaces.png` |
| E05 | Before | IOU3 | `show running-config \| sec dhcp` | [`05-iou3-show-running-config-sec-dhcp.png`](../evidence/01-before-troubleshooting/05-iou3-show-running-config-sec-dhcp.png) | `Before_troubleshooting_SW3_DHCP.png` |
| E06 | Before | IOU3 | `show interface trunk` | [`06-iou3-show-interface-trunk.png`](../evidence/01-before-troubleshooting/06-iou3-show-interface-trunk.png) | `Before_troubleshooting_SW3_VLANS_interfaces.png` |
| E07 | After | IOU1 | `do sh vlan brief` | [`07-iou1-show-vlan-brief.png`](../evidence/02-after-troubleshooting/07-iou1-show-vlan-brief.png) | `After_troubleshooting_SW1_VLANS.png` |
| E08 | After | IOU1 | `do show ip interface brief` | [`08-iou1-show-ip-interface-brief.png`](../evidence/02-after-troubleshooting/08-iou1-show-ip-interface-brief.png) | `After_troubleshooting_SW1_Interfaces.png` |
| E09 | After | IOU2 | `do sho vlan brief` | [`09-iou2-show-vlan-brief.png`](../evidence/02-after-troubleshooting/09-iou2-show-vlan-brief.png) | `After_troubleshooting_SW2_VLANS.png` |
| E10 | After | IOU2 | `do sho ip inte brief` | [`10-iou2-show-ip-interface-brief.png`](../evidence/02-after-troubleshooting/10-iou2-show-ip-interface-brief.png) | `After_troubleshooting_SW2_VLANS_interfaces.png` |
| E11 | After | IOU2 | `do show running-config \| sec dhcp` | [`11-iou2-show-running-config-sec-dhcp.png`](../evidence/02-after-troubleshooting/11-iou2-show-running-config-sec-dhcp.png) | `After_Troubleshooting_DHCP_SW2.png` |
| E12 | After | IOU3 | `do show vlan brief` | [`12-iou3-show-vlan-brief.png`](../evidence/02-after-troubleshooting/12-iou3-show-vlan-brief.png) | `After_troubleshooting_SW3_VLANS.png` |
| E13 | After | IOU3 | `do sho ip interfac brief` | [`13-iou3-show-ip-interface-brief.png`](../evidence/02-after-troubleshooting/13-iou3-show-ip-interface-brief.png) | `After_troubleshooting_SW3_VLANS_interfaces.png` |
| E14 | After | IOU3 | `do sh running-config \| sec dhcp` | [`14-iou3-show-running-config-sec-dhcp.png`](../evidence/02-after-troubleshooting/14-iou3-show-running-config-sec-dhcp.png) | `After_troubleshooting_SW3_DHCP.png` |
| E15 | OSPF (no before/after label) | R1 | `do show ip ospf neig` | [`15-r1-show-ip-ospf-neighbor.png`](../evidence/03-ospf-neighbors/15-r1-show-ip-ospf-neighbor.png) | `R1_OSPF_Config.png` |
| E16 | OSPF | R2 | `do show ip ospf nei` | [`16-r2-show-ip-ospf-neighbor.png`](../evidence/03-ospf-neighbors/16-r2-show-ip-ospf-neighbor.png) | `R2_OSPF_Config.png` |
| E17 | OSPF | R3 | `do show ip ospf neigh` | [`17-r3-show-ip-ospf-neighbor.png`](../evidence/03-ospf-neighbors/17-r3-show-ip-ospf-neighbor.png) | `R3_OSPF_Config.png` |

## Known evidence limitations

- E01 and E08 have cropped lines above or below the output. In E08 the text `...ged 201.68.57.97.` is partly cut off and **unreadable**; it is not used.
- The OSPF screenshots are named `*_OSPF_Config.png` but show `show ip ospf neighbor` output, not configuration, and carry no before/after label. They are presented as post-fix state (INFERENCE, based on the `config-if` prompt).
- Interface labels in the topology are small and overlap in places.
