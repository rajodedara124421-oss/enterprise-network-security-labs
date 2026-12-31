# enterprise-network-security-labs
Hands-on Cisco Packet Tracer networking labs covering VLANs, Layer 3 Inter-VLAN routing, Extended ACLs, trunking, DHCP, and switch security.

# Lab 01: Enterprise Departmental Network Segmentation (Inter-VLAN Routing & Extended ACLs)

This lab simulates a segmented office network using a **Cisco Catalyst 3560-24PS** Layer 3 multilayer switch (`L3-SWITCH`) in Cisco Packet Tracer.

## Objective
- Separate three departments into isolated VLANs and `/24` subnets: **HR (VLAN 10)**, **Sales (VLAN 20)**, and **Boss (VLAN 99)**.
- Configure **Inter-VLAN routing** (`ip routing`) with Switch Virtual Interfaces (SVIs) acting as default gateways.
- Enforce **Extended Access Control Lists (ACLs)** so that **HR and Sales cannot communicate with each other**, while the **Boss VLAN has full bidirectional access** to both departments.

## Topology & Addressing Table

| Device | Department | Switch Port | VLAN | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **PC0** | HR | `Fa0/1` | 10 | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| **PC1** | Sales | `Fa0/2` | 20 | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` |
| **PC2** | Boss | `Fa0/3` | 99 | `192.168.99.10` | `255.255.255.0` | `192.168.99.1` |

## Traffic Policy Matrix

| Source → Destination | Status | Rule Applied |
| :--- | :--- | :--- |
| **Boss (VLAN 99) ↔ HR (VLAN 10)** | Allowed | `permit ip` |
| **Boss (VLAN 99) ↔ Sales (VLAN 20)** | Allowed | `permit ip` |
| **HR (VLAN 10) → Sales (VLAN 20)** | Blocked | `BLOCK_TO_SALES` (`in` on `Vlan10`) |
| **Sales (VLAN 20) → HR (VLAN 10)** | Blocked | `BLOCK_TO_HR` (`in` on `Vlan20`) |

## Key Switch Configuration (`3560-24PS`)

```cisco
enable
configure terminal
hostname L3-SWITCH
ip routing

vlan 10
 name HR
vlan 20
 name Sales
vlan 99
 name Boss
exit

interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10

interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20

interface fastEthernet 0/3
 switchport mode access
 switchport access vlan 99
exit

interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown

interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown

interface vlan 99
 ip address 192.168.99.1 255.255.255.0
 no shutdown
exit

ip access-list extended BLOCK_TO_SALES
 permit ip 192.168.10.0 0.0.0.255 192.168.99.0 0.0.0.255
 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip any any
exit

ip access-list extended BLOCK_TO_HR
 permit ip 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
exit

interface vlan 10
 ip access-group BLOCK_TO_SALES in

interface vlan 20
 ip access-group BLOCK_TO_HR in
end
write memory

