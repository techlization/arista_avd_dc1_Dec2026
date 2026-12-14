# DC1-Leaf4

## Table of Contents

- [Management](#management)
  - [Management Interfaces](#management-interfaces)
  - [Management API HTTP](#management-api-http)
- [Authentication](#authentication)
  - [Local Users](#local-users)
  - [Enable Password](#enable-password)
- [Spanning Tree](#spanning-tree)
  - [Spanning Tree Summary](#spanning-tree-summary)
  - [Spanning Tree Device Configuration](#spanning-tree-device-configuration)
- [Internal VLAN Allocation Policy](#internal-vlan-allocation-policy)
  - [Internal VLAN Allocation Policy Summary](#internal-vlan-allocation-policy-summary)
  - [Internal VLAN Allocation Policy Device Configuration](#internal-vlan-allocation-policy-device-configuration)
- [VLANs](#vlans)
  - [VLANs Summary](#vlans-summary)
  - [VLANs Device Configuration](#vlans-device-configuration)
- [Interfaces](#interfaces)
  - [Ethernet Interfaces](#ethernet-interfaces)
  - [Loopback Interfaces](#loopback-interfaces)
  - [VLAN Interfaces](#vlan-interfaces)
  - [VXLAN Interface](#vxlan-interface)
- [Routing](#routing)
  - [Service Routing Protocols Model](#service-routing-protocols-model)
  - [Virtual Router MAC Address](#virtual-router-mac-address)
  - [IP Routing](#ip-routing)
  - [IPv6 Routing](#ipv6-routing)
  - [Router BGP](#router-bgp)
- [BFD](#bfd)
  - [Router BFD](#router-bfd)
- [Multicast](#multicast)
  - [IP IGMP Snooping](#ip-igmp-snooping)
- [Filters](#filters)
  - [Prefix-lists](#prefix-lists)
  - [Route-maps](#route-maps)
- [VRF Instances](#vrf-instances)
  - [VRF Instances Summary](#vrf-instances-summary)
  - [VRF Instances Device Configuration](#vrf-instances-device-configuration)

## Management

### Management Interfaces

#### Management Interfaces Summary

##### IPv4

| Management Interface | Description | Type | VRF | IP Address | Gateway |
| -------------------- | ----------- | ---- | --- | ---------- | ------- |
| Management1 | OOB_MANAGEMENT | oob | MGMT | 192.168.99.14/24 | - |

##### IPv6

| Management Interface | Description | Type | VRF | IPv6 Address | IPv6 Gateway | ND RA Disabled | ND RA RX Accept | ND Managed Config Flag | ND Other Config Flag | ND Cache | ND RA DNS Servers |
| -------------------- | ----------- | ---- | --- | ------------ | ------------ | -------------- | --------------- | ---------------------- | -------------------- | -------- | ----------------- |
| Management1 | OOB_MANAGEMENT | oob | MGMT | - | - | - | - | - | - | - | - |

#### Management Interfaces Device Configuration

```eos
!
interface Management1
   description OOB_MANAGEMENT
   no shutdown
   vrf MGMT
   ip address 192.168.99.14/24
```

### Management API HTTP

#### Management API HTTP Summary

| HTTP | HTTPS | UNIX-Socket | Default Services | Session Timeout |
| ---- | ----- | ----------- | ---------------- | --------------- |
| False | True | - | - | 1440 minutes |

#### Management API VRF Access

| VRF Name | IPv4 ACL | IPv6 ACL |
| -------- | -------- | -------- |
| MGMT | - | - |

#### Management API HTTP Device Configuration

```eos
!
management api http-commands
   protocol https
   no shutdown
   !
   vrf MGMT
      no shutdown
```

## Authentication

### Local Users

#### Local Users Summary

| User | Privilege | Role | Disabled | Shell |
| ---- | --------- | ---- | -------- | ----- |
| arista | 15 | network-admin | False | - |

#### Local Users Device Configuration

```eos
!
username arista privilege 15 role network-admin secret sha512 <removed>
```

### Enable Password

Enable password has been disabled

## Spanning Tree

### Spanning Tree Summary

STP mode: **mstp**

#### MSTP Instance and Priority

| Instance(s) | Priority |
| -------- | -------- |
| 0 | 4096 |

### Spanning Tree Device Configuration

```eos
!
spanning-tree mode mstp
spanning-tree mst 0 priority 4096
```

## Internal VLAN Allocation Policy

### Internal VLAN Allocation Policy Summary

| Policy Allocation | Range Beginning | Range Ending |
| ----------------- | --------------- | ------------ |
| ascending | 1006 | 1199 |

### Internal VLAN Allocation Policy Device Configuration

```eos
!
vlan internal order ascending range 1006 1199
```

## VLANs

### VLANs Summary

| VLAN ID | Name | Trunk Groups |
| ------- | ---- | ------------ |
| 110 | USERS_T1_VR1_VLAN110 | - |
| 120 | USERS_T1_VR2_VLAN120 | - |
| 130 | USERS_T1_VR1_VLAN130 | - |

### VLANs Device Configuration

```eos
!
vlan 110
   name USERS_T1_VR1_VLAN110
!
vlan 120
   name USERS_T1_VR2_VLAN120
!
vlan 130
   name USERS_T1_VR1_VLAN130
```

## Interfaces

### Ethernet Interfaces

#### Ethernet Interfaces Summary

##### L2

| Interface | Description | Mode | VLANs | Native VLAN | Trunk Group | Channel-Group |
| --------- | ----------- | ---- | ----- | ----------- | ----------- | ------------- |
| Ethernet5 | SERVER_PC5_T1_VR2_VLAN120 10.20.120.10_eth0 | access | 120 | - | - | - |
| Ethernet6 | SERVER_Temp-Linux-Machine-vlan130_eth1 | access | 130 | - | - | - |
| Ethernet7 | SERVER_Test_Jenkins-File9_eth0 | access | 120 | - | - | - |
| Ethernet8 | SERVER_PC4_T1-VRF1-VL110-10.10.110.20_eth0 | access | 110 | - | - | - |

*Inherited from Port-Channel Interface

##### IPv4

| Interface | Description | Channel Group | IP Address | VRF | MTU | Shutdown | ACL In | ACL Out |
| --------- | ----------- | ------------- | ---------- | --- | --- | -------- | ------ | ------- |
| Ethernet1 | P2P_DC1-Spine1_Ethernet4 | - | 192.168.250.53/31 | default | 1500 | False | - | - |
| Ethernet2 | P2P_DC1-Spine2_Ethernet4 | - | 192.168.250.55/31 | default | 1500 | False | - | - |

#### Ethernet Interfaces Device Configuration

```eos
!
interface Ethernet1
   description P2P_DC1-Spine1_Ethernet4
   no shutdown
   mtu 1500
   no switchport
   ip address 192.168.250.53/31
!
interface Ethernet2
   description P2P_DC1-Spine2_Ethernet4
   no shutdown
   mtu 1500
   no switchport
   ip address 192.168.250.55/31
!
interface Ethernet5
   description SERVER_PC5_T1_VR2_VLAN120 10.20.120.10_eth0
   no shutdown
   switchport access vlan 120
   switchport mode access
   switchport
   spanning-tree portfast
!
interface Ethernet6
   description SERVER_Temp-Linux-Machine-vlan130_eth1
   no shutdown
   switchport access vlan 130
   switchport mode access
   switchport
   spanning-tree portfast
!
interface Ethernet7
   description SERVER_Test_Jenkins-File9_eth0
   no shutdown
   switchport access vlan 120
   switchport mode access
   switchport
   spanning-tree portfast
!
interface Ethernet8
   description SERVER_PC4_T1-VRF1-VL110-10.10.110.20_eth0
   no shutdown
   switchport access vlan 110
   switchport mode access
   switchport
   spanning-tree portfast
```

### Loopback Interfaces

#### Loopback Interfaces Summary

##### IPv4

| Interface | Description | VRF | IP Address |
| --------- | ----------- | --- | ---------- |
| Loopback0 | ROUTER_ID | default | 51.0.0.14/32 |
| Loopback1 | VXLAN_TUNNEL_SOURCE | default | 172.16.0.14/32 |

##### IPv6

| Interface | Description | VRF | IPv6 Addresses |
| --------- | ----------- | --- | -------------- |
| Loopback0 | ROUTER_ID | default | - |
| Loopback1 | VXLAN_TUNNEL_SOURCE | default | - |

#### Loopback Interfaces Device Configuration

```eos
!
interface Loopback0
   description ROUTER_ID
   no shutdown
   ip address 51.0.0.14/32
!
interface Loopback1
   description VXLAN_TUNNEL_SOURCE
   no shutdown
   ip address 172.16.0.14/32
```

### VLAN Interfaces

#### VLAN Interfaces Summary

| Interface | Description | VRF | MTU | Shutdown |
| --------- | ----------- | --- | --- | -------- |
| Vlan110 | USERS_T1_VR1_VLAN110 | Tenant1_VRF1 | - | False |
| Vlan120 | USERS_T1_VR2_VLAN120 | Tenant1_VRF2 | - | False |
| Vlan130 | USERS_T1_VR1_VLAN130 | Tenant1_VRF1 | - | False |

##### IPv4

| Interface | VRF | IP Address | IP Address Virtual | IP Router Virtual Address | ACL In | ACL Out |
| --------- | --- | ---------- | ------------------ | ------------------------- | ------ | ------- |
| Vlan110 | Tenant1_VRF1 | - | 10.10.110.1/24 | - | - | - |
| Vlan120 | Tenant1_VRF2 | - | 10.20.120.1/24 | - | - | - |
| Vlan130 | Tenant1_VRF1 | - | 10.10.130.1/24 | - | - | - |

#### VLAN Interfaces Device Configuration

```eos
!
interface Vlan110
   description USERS_T1_VR1_VLAN110
   no shutdown
   vrf Tenant1_VRF1
   ip address virtual 10.10.110.1/24
!
interface Vlan120
   description USERS_T1_VR2_VLAN120
   no shutdown
   vrf Tenant1_VRF2
   ip address virtual 10.20.120.1/24
!
interface Vlan130
   description USERS_T1_VR1_VLAN130
   no shutdown
   vrf Tenant1_VRF1
   ip address virtual 10.10.130.1/24
```

### VXLAN Interface

#### VXLAN Interface Summary

| Setting | Value |
| ------- | ----- |
| Source Interface | Loopback1 |
| UDP port | 4789 |

##### VLAN to VNI, Flood List and Multicast Group Mappings

| VLAN | VNI | Flood List | Multicast Group |
| ---- | --- | ---------- | --------------- |
| 110 | 10110 | - | - |
| 120 | 10120 | - | - |
| 130 | 10130 | - | - |

##### VRF to VNI and Multicast Group Mappings

| VRF | VNI | Overlay Multicast Group to Encap Mappings |
| --- | --- | ----------------------------------------- |
| Tenant1_VRF1 | 50111 | - |
| Tenant1_VRF2 | 50112 | - |

#### VXLAN Interface Device Configuration

```eos
!
interface Vxlan1
   description DC1-Leaf4_VTEP
   vxlan source-interface Loopback1
   vxlan udp-port 4789
   vxlan vlan 110 vni 10110
   vxlan vlan 120 vni 10120
   vxlan vlan 130 vni 10130
   vxlan vrf Tenant1_VRF1 vni 50111
   vxlan vrf Tenant1_VRF2 vni 50112
```

## Routing

### Service Routing Protocols Model

Multi agent routing protocol model enabled

```eos
!
service routing protocols model multi-agent
```

### Virtual Router MAC Address

#### Virtual Router MAC Address Summary

Virtual Router MAC Address: 00:1c:73:00:00:99

#### Virtual Router MAC Address Device Configuration

```eos
!
ip virtual-router mac-address 00:1c:73:00:00:99
```

### IP Routing

#### IP Routing Summary

| VRF | Routing Enabled |
| --- | --------------- |
| default | True |
| MGMT | False |
| Tenant1_VRF1 | True |
| Tenant1_VRF2 | True |

#### IP Routing Device Configuration

```eos
!
ip routing
no ip routing vrf MGMT
ip routing vrf Tenant1_VRF1
ip routing vrf Tenant1_VRF2
```

### IPv6 Routing

#### IPv6 Routing Summary

| VRF | Routing Enabled |
| --- | --------------- |
| default | False |
| MGMT | false |
| Tenant1_VRF1 | false |
| Tenant1_VRF2 | false |

### Router BGP

ASN Notation: asdot

#### Router BGP Summary

| BGP AS | Router ID |
| ------ | --------- |
| 63524.14 | 51.0.0.14 |

| BGP Tuning |
| ---------- |
| no bgp default ipv4-unicast |
| maximum-paths 4 |

#### Router BGP Peer Groups

##### EVPN-OVERLAY-PEERS

| Settings | Value |
| -------- | ----- |
| Address Family | evpn |
| Source | Loopback0 |
| BFD | True |
| Ebgp multihop | 3 |
| Send community | all |
| Maximum routes | 0 (no limit) |

##### IPv4-UNDERLAY-PEERS

| Settings | Value |
| -------- | ----- |
| Address Family | ipv4 |
| Send community | all |
| Maximum routes | 256000 |

#### BGP Neighbors

| Neighbor | Remote AS | VRF | Shutdown | Send-community | Maximum-routes | Allowas-in | BFD | RIB Pre-Policy Retain | Route-Reflector Client | Passive | TTL Max Hops |
| -------- | --------- | --- | -------- | -------------- | -------------- | ---------- | --- | --------------------- | ---------------------- | ------- | ------------ |
| 51.0.0.1 | 64524.0 | default | - | Inherited from peer group EVPN-OVERLAY-PEERS | Inherited from peer group EVPN-OVERLAY-PEERS | - | Inherited from peer group EVPN-OVERLAY-PEERS | - | - | - | - |
| 51.0.0.2 | 64524.0 | default | - | Inherited from peer group EVPN-OVERLAY-PEERS | Inherited from peer group EVPN-OVERLAY-PEERS | - | Inherited from peer group EVPN-OVERLAY-PEERS | - | - | - | - |
| 192.168.250.52 | 64524.0 | default | - | Inherited from peer group IPv4-UNDERLAY-PEERS | Inherited from peer group IPv4-UNDERLAY-PEERS | - | - | - | - | - | - |
| 192.168.250.54 | 64524.0 | default | - | Inherited from peer group IPv4-UNDERLAY-PEERS | Inherited from peer group IPv4-UNDERLAY-PEERS | - | - | - | - | - | - |

#### Router BGP EVPN Address Family

##### EVPN Peer Groups

| Peer Group | Activate | Route-map In | Route-map Out | Peer-tag In | Peer-tag Out | Encapsulation | Next-hop-self Source Interface |
| ---------- | -------- | ------------ | ------------- | ----------- | ------------ | ------------- | ------------------------------ |
| EVPN-OVERLAY-PEERS | True | - | - | - | - | default | - |

#### Router BGP VLANs

| VLAN | Route-Distinguisher | Both Route-Target | Import Route Target | Export Route-Target | Redistribute |
| ---- | ------------------- | ----------------- | ------------------- | ------------------- | ------------ |
| 110 | 51.0.0.14:10110 | 10110:10110 | - | - | learned |
| 120 | 51.0.0.14:10120 | 10120:10120 | - | - | learned |
| 130 | 51.0.0.14:10130 | 10130:10130 | - | - | learned |

#### Router BGP VRFs

| VRF | Route-Distinguisher | Redistribute | Graceful Restart |
| --- | ------------------- | ------------ | ---------------- |
| Tenant1_VRF1 | 51.0.0.14:50111 | connected | - |
| Tenant1_VRF2 | 51.0.0.14:50112 | connected | - |

#### Router BGP Device Configuration

```eos
!
router bgp 63524.14
   bgp asn notation asdot
   router-id 51.0.0.14
   no bgp default ipv4-unicast
   maximum-paths 4
   neighbor EVPN-OVERLAY-PEERS peer group
   neighbor EVPN-OVERLAY-PEERS update-source Loopback0
   neighbor EVPN-OVERLAY-PEERS bfd
   neighbor EVPN-OVERLAY-PEERS ebgp-multihop 3
   neighbor EVPN-OVERLAY-PEERS send-community
   neighbor EVPN-OVERLAY-PEERS maximum-routes 0
   neighbor IPv4-UNDERLAY-PEERS peer group
   neighbor IPv4-UNDERLAY-PEERS send-community
   neighbor IPv4-UNDERLAY-PEERS maximum-routes 256000
   neighbor 51.0.0.1 peer group EVPN-OVERLAY-PEERS
   neighbor 51.0.0.1 remote-as 64524.0
   neighbor 51.0.0.1 description DC1-Spine1_Loopback0
   neighbor 51.0.0.2 peer group EVPN-OVERLAY-PEERS
   neighbor 51.0.0.2 remote-as 64524.0
   neighbor 51.0.0.2 description DC1-Spine2_Loopback0
   neighbor 192.168.250.52 peer group IPv4-UNDERLAY-PEERS
   neighbor 192.168.250.52 remote-as 64524.0
   neighbor 192.168.250.52 description DC1-Spine1_Ethernet4
   neighbor 192.168.250.54 peer group IPv4-UNDERLAY-PEERS
   neighbor 192.168.250.54 remote-as 64524.0
   neighbor 192.168.250.54 description DC1-Spine2_Ethernet4
   redistribute connected route-map RM-CONN-2-BGP
   !
   vlan 110
      rd 51.0.0.14:10110
      route-target both 10110:10110
      redistribute learned
   !
   vlan 120
      rd 51.0.0.14:10120
      route-target both 10120:10120
      redistribute learned
   !
   vlan 130
      rd 51.0.0.14:10130
      route-target both 10130:10130
      redistribute learned
   !
   address-family evpn
      neighbor EVPN-OVERLAY-PEERS activate
   !
   address-family ipv4
      no neighbor EVPN-OVERLAY-PEERS activate
      neighbor IPv4-UNDERLAY-PEERS activate
   !
   vrf Tenant1_VRF1
      rd 51.0.0.14:50111
      route-target import evpn 50111:50111
      route-target export evpn 50111:50111
      router-id 51.0.0.14
      redistribute connected
   !
   vrf Tenant1_VRF2
      rd 51.0.0.14:50112
      route-target import evpn 50112:50112
      route-target export evpn 50112:50112
      router-id 51.0.0.14
      redistribute connected
```

## BFD

### Router BFD

#### Router BFD Multihop Summary

| Interval | Minimum RX | Multiplier |
| -------- | ---------- | ---------- |
| 300 | 300 | 3 |

#### Router BFD Device Configuration

```eos
!
router bfd
   multihop interval 300 min-rx 300 multiplier 3
```

## Multicast

### IP IGMP Snooping

#### IP IGMP Snooping Summary

| IGMP Snooping | Fast Leave | Interface Restart Query | Proxy | Restart Query Interval | Robustness Variable |
| ------------- | ---------- | ----------------------- | ----- | ---------------------- | ------------------- |
| Enabled | - | - | - | - | - |

#### IP IGMP Snooping Device Configuration

```eos
```

## Filters

### Prefix-lists

#### Prefix-lists Summary

##### PL-LOOPBACKS-EVPN-OVERLAY

| Sequence | Action |
| -------- | ------ |
| 10 | permit 51.0.0.0/24 eq 32 |
| 20 | permit 172.16.0.0/24 eq 32 |

#### Prefix-lists Device Configuration

```eos
!
ip prefix-list PL-LOOPBACKS-EVPN-OVERLAY
   seq 10 permit 51.0.0.0/24 eq 32
   seq 20 permit 172.16.0.0/24 eq 32
```

### Route-maps

#### Route-maps Summary

##### RM-CONN-2-BGP

| Sequence | Type | Match | Set | Sub-Route-Map | Continue |
| -------- | ---- | ----- | --- | ------------- | -------- |
| 10 | permit | ip address prefix-list PL-LOOPBACKS-EVPN-OVERLAY | - | - | - |

#### Route-maps Device Configuration

```eos
!
route-map RM-CONN-2-BGP permit 10
   match ip address prefix-list PL-LOOPBACKS-EVPN-OVERLAY
```

## VRF Instances

### VRF Instances Summary

| VRF Name | IP Routing |
| -------- | ---------- |
| MGMT | disabled |
| Tenant1_VRF1 | enabled |
| Tenant1_VRF2 | enabled |

### VRF Instances Device Configuration

```eos
!
vrf instance MGMT
!
vrf instance Tenant1_VRF1
!
vrf instance Tenant1_VRF2
```
