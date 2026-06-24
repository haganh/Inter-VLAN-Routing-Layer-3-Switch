# Lab: Inter-VLAN Routing via Layer 3 Switching

## Overview & Background

I will show the capabilities of a multilayer switch (Cisco Catalyst 3560) executing both Layer 2 switching and Layer 3 routing simultaneously. Utilizing a single multilayer switch rather than separate devices reduces hardware overhead and operational complexity for small- to medium-sized business networks.

Capabilities of a multilayer switch include:
- Route from one VLAN to another using multiple **Switched Virtual Interfaces (SVIs)**
- Convert a Layer 2 switchport to a Layer 3 interface

---

## Topology

<img width="652" height="321" alt="Screenshot 2026-06-23 164645" src="https://github.com/user-attachments/assets/e4cad6fc-1c88-4437-9c71-0de3b966c8fb" />



> **Devices:** CYS (Multilayer Switch), S1 (Access Switch), PC0–PC5, ISP Cloud

---

## Addressing Table

| Device | Interface | IP Address       | Subnet Mask     |
|:-------|:----------|:-----------------|:----------------|
| CYS    | VLAN 10   | 192.168.10.254   | 255.255.255.0   |
| CYS    | VLAN 20   | 192.168.20.254   | 255.255.255.0   |
| CYS    | VLAN 30   | 192.168.30.254   | 255.255.255.0   |
| CYS    | VLAN 99   | 192.168.99.254   | 255.255.255.0   |
| CYS    | G0/2      | 209.165.200.225  | 255.255.255.252 |
| PC0    | NIC       | 192.168.10.1     | 255.255.255.0   |
| PC1    | NIC       | 192.168.20.1     | 255.255.255.0   |
| PC2    | NIC       | 192.168.30.1     | 255.255.255.0   |
| PC3    | NIC       | 192.168.10.2     | 255.255.255.0   |
| PC4    | NIC       | 192.168.20.2     | 255.255.255.0   |
| PC5    | NIC       | 192.168.30.2     | 255.255.255.0   |
| S1     | VLAN 99   | 192.168.99.1     | 255.255.255.0   |

---

## VLAN Table

| VLAN Number | VLAN Name  |
|:------------|:-----------|
| 10          | Staff      |
| 20          | Student    |
| 30          | Faculty    |
| 99          | Management |

---

## Configuration Steps

### Step 1 — Configure G0/2 as a Routed Port

Convert the physical Layer 2 interface `G0/2` on CYS into a Layer 3 routed port and assign an IP address according to the Addressing Table.

```
CYS> enable
CYS# configure terminal
CYS(config)# interface g0/2
CYS(config-if)# no switchport
CYS(config-if)# ip address 209.165.200.225 255.255.255.252
CYS(config-if)# no shutdown
CYS(config-if)# exit
```

---

### Step 2 — Verify Connectivity to Cloud

Ping `209.165.200.226` to verify point-to-point connectivity to the ISP edge router.

```
CYS# ping 209.165.200.226
```

---

### Step 3 — Add VLANs to CYS

Provision the VLAN database on the CYS switch according to the VLAN table above.

```
CYS(config)# vlan 10
CYS(config-vlan)# name Staff
CYS(config-vlan)# vlan 20
CYS(config-vlan)# name Student
CYS(config-vlan)# vlan 30
CYS(config-vlan)# name Faculty
CYS(config-vlan)# vlan 99
CYS(config-vlan)# name Management
CYS(config-vlan)# exit
```

---

### Step 4 — Configure Switched Virtual Interfaces (SVIs)

Configure and activate SVIs for VLANs 10, 20, 30, and 99 according to the Addressing Table. These act as the default gateways for their respective subnets.

```
CYS(config)# interface vlan 10
CYS(config-if)# ip address 192.168.10.254 255.255.255.0
CYS(config-if)# no shutdown

CYS(config)# interface vlan 20
CYS(config-if)# ip address 192.168.20.254 255.255.255.0
CYS(config-if)# no shutdown

CYS(config)# interface vlan 30
CYS(config-if)# ip address 192.168.30.254 255.255.255.0
CYS(config-if)# no shutdown

CYS(config)# interface vlan 99
CYS(config-if)# ip address 192.168.99.254 255.255.255.0
CYS(config-if)# no shutdown
CYS(config-if)# exit
```

---

### Step 5 — Enable IP Routing

Activate the Layer 3 forwarding engine to allow packet exchange across different subnets.

```
CYS(config)# ip routing
```

---

### Step 6 — Verify the Routing Table

Use `show ip route` on CYS and note the directly connected routes (marked with **C**).

```
CYS# show ip route
```

---

### Step 7 — Verify End-to-End Connectivity
```
| Test | Command | Purpose |
|:-----|:--------|:--------|
| VLAN 10 intra-VLAN | ping 192.168.10.2 (from PC0) | PC0 -> PC3 |
| VLAN 20 intra-VLAN | ping 192.168.20.2 (from PC1) | PC1 -> PC4 |
| VLAN 30 intra-VLAN | ping 192.168.30.2 (from PC2) | PC2 -> PC5 |
| VLAN 99 management | ping 192.168.10.1 (from S1) | S1 -> PC0 |
| Inter-VLAN routing | Ping a device outside your VLAN | e.g. PC0 -> PC1 |
| ISP connectivity | ping 209.165.200.226 (from any device) | Any -> Cloud |
```
