# Lab 006 - Two-Hotel Expansion with VLSM, OSPF, DHCP, and Guest Isolation

**Date:** 2026-11-16  
**Status:** Configuration and functional verification completed; Packet Tracer file attachment pending  
**Environment:** Cisco Packet Tracer simulation, not a production deployment  
**Guidance used:** Guided configuration and troubleshooting with independent subnetting practice

## Objective

Expand an existing hotel network into a second site, size its VLAN subnets with VLSM, assign client addresses through DHCP, exchange routes with OSPF, and block guest traffic from protected resources at both hotels.

## Scenario and topology

Hotel A retains its existing staff and guest networks, two switches, wired clients, and guest wireless access point. Hotel B adds one Cisco 2911 router, one Cisco 2960 switch, and four PCs representing staff, guests, cameras, and printers.

The endpoint counts below are planning requirements, not the number of devices placed in the simulation.

```mermaid
flowchart TD
    RA["Hotel A router"]
    RB["Hotel B router"]
    SA["Hotel A primary switch"]
    SA2["Hotel A second switch"]
    SB["Hotel B switch"]
    A["Staff VLAN 10 and Guests VLAN 20"]
    B["Staff VLAN 10, Guests VLAN 20, Cameras VLAN 30, Printers VLAN 40"]
    RA ---|"10.0.0.0/30 routed link"| RB
    RA ---|"802.1Q trunk"| SA
    SA ---|"802.1Q trunk"| SA2
    SA --- A
    RB ---|"802.1Q trunk"| SB
    SB --- B
```

Matching VLAN numbers at the two hotels do not extend a Layer 2 VLAN between sites. The router-to-router connection is routed, and each hotel uses different subnets.

## Address plan

### Hotel A

| VLAN | Group | Subnet | Gateway | Verified endpoints |
|---|---|---|---|---|
| 10 | Staff | 192.168.10.0/24 | 192.168.10.1 | Front Desk .21, Office .22, additional staff .23 |
| 20 | Guests | 192.168.20.0/24 | 192.168.20.1 | Wired and wireless guest clients |

### Hotel B

| VLAN | Group | Devices plus gateway | Subnet | Mask | Gateway | DHCP client range | Broadcast |
|---|---|---:|---|---|---|---|---|
| 20 | Guests | 101 | 192.168.40.0/25 | 255.255.255.128 | 192.168.40.1 | .2-.126 | .127 |
| 10 | Staff | 46 | 192.168.40.128/26 | 255.255.255.192 | 192.168.40.129 | .130-.190 | .191 |
| 30 | Cameras | 21 | 192.168.40.192/27 | 255.255.255.224 | 192.168.40.193 | .194-.222 | .223 |
| 40 | Printers | 9 | 192.168.40.224/28 | 255.255.255.240 | 192.168.40.225 | .226-.238 | .239 |

192.168.40.240/28 remains unallocated. The camera and printer PCs use DHCP for this exercise; this does not prescribe dynamic addressing for every real camera or printer deployment.

### Interhotel link

| Interface | Address |
|---|---|
| Hotel A router G0/1 | 10.0.0.1/30 |
| Hotel B router G0/1 | 10.0.0.2/30 |

Transit network: 10.0.0.0/30. Mask: 255.255.255.252. Broadcast: 10.0.0.3.

## Hotel B local configuration

### Router gateways

G0/0 is enabled without an IP address. Its subinterfaces use matching 802.1Q VLAN tags:

| Subinterface | VLAN | Gateway and prefix |
|---|---:|---|
| G0/0.10 | 10 | 192.168.40.129/26 |
| G0/0.20 | 20 | 192.168.40.1/25 |
| G0/0.30 | 30 | 192.168.40.193/27 |
| G0/0.40 | 40 | 192.168.40.225/28 |

All four gateway subinterfaces were observed up/up.

### DHCP

The router provides four pools with the corresponding subnet and default router. Gateway addresses are excluded globally:

```text
ip dhcp excluded-address 192.168.40.129
ip dhcp excluded-address 192.168.40.1
ip dhcp excluded-address 192.168.40.193
ip dhcp excluded-address 192.168.40.225

ip dhcp pool STAFF
 network 192.168.40.128 255.255.255.192
 default-router 192.168.40.129

ip dhcp pool GUESTS
 network 192.168.40.0 255.255.255.128
 default-router 192.168.40.1

ip dhcp pool CAMERAS
 network 192.168.40.192 255.255.255.224
 default-router 192.168.40.193

ip dhcp pool PRINTERS
 network 192.168.40.224 255.255.255.240
 default-router 192.168.40.225
```

### Switch ports

| Port | Mode | VLAN or allowed VLANs |
|---|---|---|
| Fa0/1 | Access | 10 STAFF |
| Fa0/2 | Access | 20 GUESTS |
| Fa0/3 | Access | 30 CAMERAS |
| Fa0/4 | Access | 40 PRINTERS |
| G0/1 | Trunk to router G0/0 | 10,20,30,40 |

The final trunk output showed all four VLANs allowed, active, and forwarding.

## OSPF configuration

### Hotel A

```text
router ospf 1
 router-id 1.1.1.1
 passive-interface default
 no passive-interface gigabitEthernet0/1
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
```

### Hotel B

```text
router ospf 1
 router-id 2.2.2.2
 passive-interface default
 no passive-interface gigabitEthernet0/1
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.40.0 0.0.0.255 area 0
```

The Hotel B /24 matching statement enables OSPF on the matching interfaces; it does not summarize its four VLSM routes into a /24. LAN interfaces are passive while their connected networks remain advertised. OSPF adjacency forms only on the transit interface.

### Observed neighbor and routes

On Hotel B:

```text
Neighbor ID     Pri   State           Address         Interface
1.1.1.1           1   FULL/DR         10.0.0.1        GigabitEthernet0/1

O    192.168.10.0 [110/2] via 10.0.0.1, GigabitEthernet0/1
O    192.168.20.0 [110/2] via 10.0.0.1, GigabitEthernet0/1
```

On Hotel A:

```text
192.168.40.0/24 is variably subnetted, 4 subnets, 4 masks
O    192.168.40.0   [110/2] via 10.0.0.2, GigabitEthernet0/1
O    192.168.40.128 [110/2] via 10.0.0.2, GigabitEthernet0/1
O    192.168.40.192 [110/2] via 10.0.0.2, GigabitEthernet0/1
O    192.168.40.224 [110/2] via 10.0.0.2, GigabitEthernet0/1
```

Dynamic age fields were omitted from these excerpts. FULL indicates synchronized OSPF databases; DR identifies the designated-router role on the Ethernet segment.

## Guest isolation

The lab policy blocks guest-sourced traffic toward staff, camera, and printer subnets at either hotel. It does not implement stateful inspection, guest-to-guest client isolation, or internet service.

### Hotel B ACL

```text
ip access-list extended B_GUEST_ISOLATION
 deny ip 192.168.40.0 0.0.0.127 192.168.10.0 0.0.0.255
 deny ip 192.168.40.0 0.0.0.127 192.168.40.128 0.0.0.63
 deny ip 192.168.40.0 0.0.0.127 192.168.40.192 0.0.0.31
 deny ip 192.168.40.0 0.0.0.127 192.168.40.224 0.0.0.15
 permit ip any any

interface gigabitEthernet0/0.20
 ip access-group B_GUEST_ISOLATION in
```

### Expanded Hotel A ACL

Hotel A's existing GUEST_ISOLATION ACL remains inbound on its guest subinterface G0/0.20. New rules were inserted before the existing broad permit:

```text
ip access-list extended GUEST_ISOLATION
 10 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 11 deny ip 192.168.20.0 0.0.0.255 192.168.40.128 0.0.0.63
 12 deny ip 192.168.20.0 0.0.0.255 192.168.40.192 0.0.0.31
 13 deny ip 192.168.20.0 0.0.0.255 192.168.40.224 0.0.0.15
 20 permit ip any any
```

These stateless rules also block replies sourced by guest networks toward protected destinations. They do not provide a general guarantee that staff-initiated guest sessions will work.

## Verification

The following results came from the user's Packet Tracer output unless explicitly labeled user-confirmed.

| Test | Observed result |
|---|---|
| B Staff DHCP | 192.168.40.130/26, gateway .129 |
| B Guest DHCP | 192.168.40.2/25, gateway .1 |
| B Camera DHCP | 192.168.40.194/27, gateway .193 |
| B Printer DHCP | 192.168.40.226/28, gateway .225 |
| Each B endpoint to its gateway | 4/4 replies |
| B Staff to B Camera and Printer | 4/4 replies to each |
| B router to A transit address | Initial 4/5, repeat 5/5 |
| OSPF adjacency | FULL/DR toward A, neighbor ID 1.1.1.1 |
| Routes exchanged | Two A LAN routes learned by B; four B LAN routes learned by A |
| B Staff to A Front Desk .10.21 | 4/4 replies |
| B Staff to A Office .10.22 | Initial 3/4, repeat 4/4 |
| B Guest to own gateway | 4/4 replies |
| B Guest to B Staff, Camera, Printer | Blocked; unreachable replies from 192.168.40.1 |
| B Guest to A Front Desk | Blocked; unreachable replies from 192.168.40.1 |
| A Guest to own gateway | 4/4 replies |
| A Guest to A Front Desk and B Staff, Camera, Printer | All blocked; unreachable replies from 192.168.20.1 |
| A Office to B Staff, Camera, Printer after ACL changes | User confirmed expected success; raw output not supplied |

The initial ping losses were consistent with ARP learning, but no packet capture was collected to prove that cause.

## Troubleshooting and lessons learned

- **Gateway interface versus DHCP option:** assigning an IP to a router subinterface creates the gateway; DHCP default-router tells a client to use it. One does not replace the other.
- **VLSM alignment:** the printer range initially overlapped the camera subnet. Corrected printer subnet to 192.168.40.224/28, usable .225-.238, broadcast .239.
- **Trunk convergence:** the trunk initially listed only VLAN 40 as forwarding. After waiting, all VLANs appeared. This was consistent with STP transition behavior, not proof of a permanent VLAN configuration fault.
- **DHCP exclusion display:** Packet Tracer displayed four exclusions in every pool. Running configuration confirmed four single-address exclusions globally, one gateway per subnet. Leases matched the intended ranges. No claim is made that this display behavior matches all IOS implementations.
- **Source validation:** an unexpectedly successful guest-isolation test was actually run on Hotel A Staff PC 192.168.10.23. ipconfig identified the wrong source. Retesting from Hotel B Guest produced the intended block.
- **Destination validation:** 192.168.40.21 was accidentally tested instead of 192.168.10.21. Correcting the destination verified interhotel isolation.
- **ACL order:** sequence numbers 11-13 inserted additional denies ahead of permit rule 20.
- **Routing versus policy:** OSPF provides reachability; ACLs determine which traffic is allowed to use it.

## Evidence and scope

Command output and endpoint tests were supplied during the guided lab session. The configuration snippets above document the implemented lab steps and observed ACL state; they are not uploaded full running-config exports.

The saved HOTEL_EXPANSION.pkt file has not yet been supplied for repository attachment. No topology image or binary file is claimed as uploaded. Internet connectivity, production deployment, encryption of the interhotel link, and stateful firewalling were outside scope.

Before closing Packet Tracer, save each router and switch configuration with copy running-config startup-config, then save the project. Persistence across a restart has not been independently verified.

## Next practice

- Attach the saved Packet Tracer project and a final two-site topology screenshot.
- Reopen the project and verify OSPF, leases, approved connectivity, and guest blocks.
- Practice wildcard-mask calculations independently.
- Add an alternate routed path and observe OSPF convergence in a separate copy.
