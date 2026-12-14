# FABRIC

## Table of Contents

- [Fabric Switches and Management IP](#fabric-switches-and-management-ip)
  - [Fabric Switches with inband Management IP](#fabric-switches-with-inband-management-ip)
- [Fabric Topology](#fabric-topology)
- [Fabric IP Allocation](#fabric-ip-allocation)
  - [Fabric Point-To-Point Links](#fabric-point-to-point-links)
  - [Point-To-Point Links Node Allocation](#point-to-point-links-node-allocation)
  - [Loopback Interfaces (BGP EVPN Peering)](#loopback-interfaces-bgp-evpn-peering)
  - [Loopback0 Interfaces Node Allocation](#loopback0-interfaces-node-allocation)
  - [VTEP Loopback VXLAN Tunnel Source Interfaces (VTEPs Only)](#vtep-loopback-vxlan-tunnel-source-interfaces-vteps-only)
  - [VTEP Loopback Node allocation](#vtep-loopback-node-allocation)

## Fabric Switches and Management IP

| POD | Type | Node | Management IP | Platform | Provisioned in CloudVision | Serial Number |
| --- | ---- | ---- | ------------- | -------- | -------------------------- | ------------- |
| FABRIC | l3leaf | DC1-Leaf1 | 192.168.99.11/24 | vEOS-lab | Provisioned | - |
| FABRIC | l3leaf | DC1-Leaf2 | 192.168.99.12/24 | vEOS-lab | Provisioned | - |
| FABRIC | l3leaf | DC1-Leaf3 | 192.168.99.13/24 | vEOS-lab | Provisioned | - |
| FABRIC | l3leaf | DC1-Leaf4 | 192.168.99.14/24 | vEOS-lab | Provisioned | - |
| FABRIC | spine | DC1-Spine1 | 192.168.99.100/24 | vEOS-lab | Provisioned | - |
| FABRIC | spine | DC1-Spine2 | 192.168.99.200/24 | vEOS-lab | Provisioned | - |

> Provision status is based on Ansible inventory declaration and do not represent real status from CloudVision.

### Fabric Switches with inband Management IP

| POD | Type | Node | Management IP | Inband Interface |
| --- | ---- | ---- | ------------- | ---------------- |

## Fabric Topology

| Type | Node | Node Interface | Peer Type | Peer Node | Peer Interface |
| ---- | ---- | -------------- | --------- | --------- | -------------- |
| l3leaf | DC1-Leaf1 | Ethernet1 | spine | DC1-Spine1 | Ethernet1 |
| l3leaf | DC1-Leaf1 | Ethernet2 | spine | DC1-Spine2 | Ethernet1 |
| l3leaf | DC1-Leaf2 | Ethernet1 | spine | DC1-Spine1 | Ethernet2 |
| l3leaf | DC1-Leaf2 | Ethernet2 | spine | DC1-Spine2 | Ethernet2 |
| l3leaf | DC1-Leaf3 | Ethernet1 | spine | DC1-Spine1 | Ethernet3 |
| l3leaf | DC1-Leaf3 | Ethernet2 | spine | DC1-Spine2 | Ethernet3 |
| l3leaf | DC1-Leaf4 | Ethernet1 | spine | DC1-Spine1 | Ethernet4 |
| l3leaf | DC1-Leaf4 | Ethernet2 | spine | DC1-Spine2 | Ethernet4 |

## Fabric IP Allocation

### Fabric Point-To-Point Links

| Uplink IPv4 Pool | Available Addresses | Assigned addresses | Assigned Address % |
| ---------------- | ------------------- | ------------------ | ------------------ |
| 192.168.250.0/24 | 256 | 16 | 6.25 % |

### Point-To-Point Links Node Allocation

| Node | Node Interface | Node IP Address | Peer Node | Peer Interface | Peer IP Address |
| ---- | -------------- | --------------- | --------- | -------------- | --------------- |
| DC1-Leaf1 | Ethernet1 | 192.168.250.41/31 | DC1-Spine1 | Ethernet1 | 192.168.250.40/31 |
| DC1-Leaf1 | Ethernet2 | 192.168.250.43/31 | DC1-Spine2 | Ethernet1 | 192.168.250.42/31 |
| DC1-Leaf2 | Ethernet1 | 192.168.250.45/31 | DC1-Spine1 | Ethernet2 | 192.168.250.44/31 |
| DC1-Leaf2 | Ethernet2 | 192.168.250.47/31 | DC1-Spine2 | Ethernet2 | 192.168.250.46/31 |
| DC1-Leaf3 | Ethernet1 | 192.168.250.49/31 | DC1-Spine1 | Ethernet3 | 192.168.250.48/31 |
| DC1-Leaf3 | Ethernet2 | 192.168.250.51/31 | DC1-Spine2 | Ethernet3 | 192.168.250.50/31 |
| DC1-Leaf4 | Ethernet1 | 192.168.250.53/31 | DC1-Spine1 | Ethernet4 | 192.168.250.52/31 |
| DC1-Leaf4 | Ethernet2 | 192.168.250.55/31 | DC1-Spine2 | Ethernet4 | 192.168.250.54/31 |

### Loopback Interfaces (BGP EVPN Peering)

| Loopback Pool | Available Addresses | Assigned addresses | Assigned Address % |
| ------------- | ------------------- | ------------------ | ------------------ |
| 51.0.0.0/24 | 256 | 6 | 2.35 % |

### Loopback0 Interfaces Node Allocation

| POD | Node | Loopback0 |
| --- | ---- | --------- |
| FABRIC | DC1-Leaf1 | 51.0.0.11/32 |
| FABRIC | DC1-Leaf2 | 51.0.0.12/32 |
| FABRIC | DC1-Leaf3 | 51.0.0.13/32 |
| FABRIC | DC1-Leaf4 | 51.0.0.14/32 |
| FABRIC | DC1-Spine1 | 51.0.0.1/32 |
| FABRIC | DC1-Spine2 | 51.0.0.2/32 |

### VTEP Loopback VXLAN Tunnel Source Interfaces (VTEPs Only)

| VTEP Loopback Pool | Available Addresses | Assigned addresses | Assigned Address % |
| ------------------ | ------------------- | ------------------ | ------------------ |
| 172.16.0.0/24 | 256 | 4 | 1.57 % |

### VTEP Loopback Node allocation

| POD | Node | Loopback1 |
| --- | ---- | --------- |
| FABRIC | DC1-Leaf1 | 172.16.0.11/32 |
| FABRIC | DC1-Leaf2 | 172.16.0.12/32 |
| FABRIC | DC1-Leaf3 | 172.16.0.13/32 |
| FABRIC | DC1-Leaf4 | 172.16.0.14/32 |
