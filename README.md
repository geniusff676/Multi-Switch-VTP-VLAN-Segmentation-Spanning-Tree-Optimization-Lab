# Multi-Switch VTP, VLAN Segmentation & Spanning-Tree Optimization Lab

This project documents a three-switch VLAN and spanning-tree lab built around a redundant switched topology. The design combines VLAN segmentation, trunk links between switches, and spanning-tree tuning so that the network forwards traffic efficiently while keeping a predictable Layer 2 topology.

<img src="stp topology.jpeg" alt="Topology diagram for the lab" width="650">

## Project Overview

The topology includes three switches and four end-user devices represented in the lab diagram.

- VLAN 10 is used for the sales side of the network.
- VLAN 20 is used for the accounts side of the network.
- VLAN 100 is created as an unused VLAN and advertised across the switched network.
- Trunk links connect the switches so VLAN information can propagate across the topology.
- Spanning Tree is tuned so SW1 becomes the root bridge, and the remaining switches select the intended root and blocked ports.
- The lab diagram also defines VTP roles, with SW3 acting as the server and SW1/SW2 acting as clients.

## Topology Notes

- SW1 connects to the user-facing devices R1 and R2.
- SW2 connects to the user-facing devices R3 and R4.
- SW1, SW2, and SW3 form a redundant triangle of trunk links.
- DTP is disabled on trunk-facing ports to keep the links static and predictable.

## Key Design Goals

1. Separate users into VLAN 10 and VLAN 20.
2. Carry VLANs across the whole switching domain with static trunk links.
3. Force SW1 to act as the root bridge.
4. Make the STP path selection deterministic by adjusting bridge priority and port cost.
5. Use PortFast on access ports so end devices come online quickly.

## Switch Configuration Summary

### SW1

SW1 is the core switch in the lab and is configured to become the root bridge for the VLANs used in the topology.

```text
hostname SW1
spanning-tree mode rapid-pvst
spanning-tree vlan 1,10,20,100 priority 4096

interface GigabitEthernet1/0/1
 switchport access vlan 10
 switchport mode access
 spanning-tree portfast

interface GigabitEthernet1/0/2
 switchport access vlan 20
 switchport mode access
 spanning-tree portfast

interface GigabitEthernet1/0/19
 switchport mode trunk
 switchport nonegotiate

interface GigabitEthernet1/0/20
 switchport mode trunk
 switchport nonegotiate

interface GigabitEthernet1/0/22
 switchport mode trunk
 switchport nonegotiate

interface GigabitEthernet1/0/23
 switchport mode trunk
 switchport nonegotiate
 shutdown
```

Highlights:

- Rapid PVST is enabled.
- Priority 4096 makes SW1 the preferred root bridge.
- Access ports place end devices into VLAN 10 and VLAN 20.
- Trunk ports are statically configured and do not use DTP.

### SW2

SW2 acts as the intermediate switch between the access layer and the rest of the topology.

```text
hostname Sw2
spanning-tree mode pvst
spanning-tree uplinkfast
spanning-tree vlan 1,10,20,100 priority 8192

interface FastEthernet1/0/3
 switchport access vlan 10
 switchport mode access

interface FastEthernet1/0/4
 switchport access vlan 20
 switchport mode access

interface FastEthernet1/0/21
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 spanning-tree vlan 1,10,20,100 cost 13

interface FastEthernet1/0/22
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 spanning-tree vlan 1,10,20,100 cost 10

interface FastEthernet1/0/23
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate

interface FastEthernet1/0/24
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
```

Highlights:

- PVST is enabled and uplink fast is configured.
- VLAN 10 and VLAN 20 are assigned to the user-facing access ports.
- Two trunk links toward the uplink side are given different STP costs so the expected blocked and forwarding paths can be controlled.
- DTP is disabled on trunk ports.

### SW3

SW3 completes the redundant triangle and supports the spanning-tree path selection defined in the lab sheet.

```text
hostname Sw3
spanning-tree mode pvst
spanning-tree uplinkfast

interface FastEthernet1/0/19
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate

interface FastEthernet1/0/20
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 spanning-tree vlan 1,10,20,100 cost 10

interface FastEthernet1/0/23
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate

interface FastEthernet1/0/24
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
```

Highlights:

- PVST is enabled.
- The trunk set on SW3 matches the redundant switch-to-switch design in the diagram.
- Port cost on Fa1/0/20 is used to influence STP selection.

## Expected Spanning-Tree Behavior

The lab diagram calls for the following STP outcomes:

- SW1 should be the root bridge.
- On SW2, one uplink should become the root port, one should block, and the remaining trunk links should forward as designated ports.
- On SW3, Fa1/0/20 should become the preferred root port, while the other uplinks should block as needed to prevent loops.

## Verification Commands

Useful commands for checking the lab after configuration:

```text
show vlan brief
show interfaces trunk
show spanning-tree vlan 10
show spanning-tree vlan 20
show running-config
```

## Lab Summary

This lab demonstrates how VLAN segmentation, static trunking, and spanning-tree tuning work together in a small redundant switch design. The result is a stable Layer 2 topology where user traffic stays in the intended VLAN, trunk links carry the required VLANs, and STP prevents loops while still preserving redundancy.
