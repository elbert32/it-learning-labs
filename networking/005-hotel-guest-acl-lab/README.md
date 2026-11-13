# Small Hotel Network and Guest ACL Lab

Built by Elbert Fuqua in Cisco Packet Tracer on November 13, 2026.

## Objective

Build separate staff and guest networks, provide DHCP through a router, verify inter-VLAN routing, and apply an extended ACL to prevent guest traffic from reaching staff devices.

## Topology and addressing

One Cisco 2911 router, one Cisco 2960-24TT switch, and four PCs: Front Desk, Office, Guest1, and Guest2. R1 Gi0/0 connects to switch Gi0/1 using a single 802.1Q trunk.

| Group | VLAN | Subnet | Gateway |
| --- | --- | --- | --- |
| STAFF | 10 | 192.168.10.0/24 | 192.168.10.1 |
| GUESTS | 20 | 192.168.20.0/24 | 192.168.20.1 |

| Switch ports | Role |
| --- | --- |
| Fa0/1–2 | Access VLAN 10 |
| Fa0/3–4 | Access VLAN 20 |
| Gi0/1 | Trunk allowing VLANs 10 and 20 |

R1 Gi0/0 has no IP address and is enabled. Subinterfaces Gi0/0.10 and Gi0/0.20 provide the gateways using matching 802.1Q VLAN tags. DHCP excludes .1 through .20 in each subnet. Observed leases were Front Desk 192.168.10.21 and Guest2 192.168.20.21, both with mask 255.255.255.0 and the correct gateway. DNS was not configured.

## Build sequence

1. Create VLANs STAFF and GUESTS on the switch.
2. Assign staff and guest ports as access ports in their respective VLANs.
3. Configure the switch uplink as a trunk allowing VLANs 10 and 20.
4. Enable R1 Gi0/0 and configure the two tagged subinterfaces and gateway IPs.
5. Configure separate DHCP pools on R1 and select DHCP on the PCs.
6. Verify gateway and inter-VLAN connectivity before adding filtering.
7. Create the extended ACL below and apply it inbound on the guest subinterface.
8. Repeat connectivity tests and save the configurations.

## ACL configuration

The following is the final configuration procedure, not a full exported router running configuration. Start at R1#.

```text
configure terminal
ip access-list extended GUEST_ISOLATION
deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
permit ip any any
exit
interface gigabitEthernet0/0.20
ip access-group GUEST_ISOLATION in
end
show access-lists
show ip interface gigabitEthernet0/0.20
copy running-config startup-config
```

The deny checks source guest addresses and destination staff addresses. Wildcard 0.0.0.255 matches any last octet. Rules are evaluated top to bottom, stopping at the first match. The final permit allows traffic not denied by the first rule. Inbound means traffic entering R1 from VLAN 20.

This is a stateless ACL: it also blocks guest replies to staff-initiated connections. It does not provide one-way session initiation, guest-to-guest isolation, or internet connectivity. No ISP, NAT, Wi-Fi, or DNS service was added in this phase.

## Recorded verification

Results below were supplied during the lab session; the simulator was not independently operated for this write-up.

| Check | Observed result |
| --- | --- |
| Switch VLAN membership | Fa0/1–2 in STAFF; Fa0/3–4 in GUESTS |
| Trunk | Gi0/1 trunking; VLANs 10 and 20 allowed, active, and forwarding |
| Router interfaces | Gi0/0 and both subinterfaces up/up; gateway addresses correct |
| DHCP | Front Desk .10.21 and Guest2 .20.21 with correct masks and gateways |
| Before ACL: Front Desk → 192.168.10.1 | 4 replies, 0% loss |
| Before ACL: Front Desk → 192.168.20.21 | First test 3 replies; repeat 4 replies, 0% loss |
| After ACL fix: Guest2 → 192.168.20.1 | 4 replies, 0% loss |
| After ACL fix: Guest2 → 192.168.10.21 | 0 replies; R1 returned Destination host unreachable |

The before/after tests demonstrate that routing worked before filtering and the final ACL blocked the guest-to-staff test while preserving guest gateway access.

## Troubleshooting and lessons learned

### Missing permit rule

Initially, show access-lists displayed only:

```text
Extended IP access list GUEST_ISOLATION
    10 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 (4 match(es))
```

The interface was up/up and correctly showed GUEST_ISOLATION as its inbound ACL. Both the staff ping and guest gateway ping failed. The guest gateway traffic did not match the explicit deny, but reached the implicit deny at the end of the ACL.

Adding permit ip any any corrected the gateway test while keeping the staff test blocked. An applied named ACL takes effect as its entries are updated; it did not need to be reapplied.

### CLI modes and syntax

- A show command entered at Switch(config)# was rejected. Used do show interfaces trunk, or end followed by the show command.
- Corrected an incomplete destination address, 192.168.10, to 192.168.10.0.
- The trunk initially listed only VLAN 20 as forwarding; a later check showed both 10 and 20 forwarding.
- The first cross-VLAN ping lost one packet, then passed on retry. This is consistent with ARP resolution, although that cause was not directly captured.

## Recheck

On the switch:

```text
show vlan brief
show interfaces trunk
```

On R1:

```text
show ip interface brief
show ip dhcp binding
show access-lists
show ip interface gigabitEthernet0/0.20
```

From Guest2:

```text
ping 192.168.20.1
ping 192.168.10.21
```

Expect the gateway ping to succeed and the staff ping to fail. The deny counter should increase for matching blocked packets.

## Artifacts

This entry contains the lab documentation, final ACL procedure, and transcribed test results. The hotel .pkt file and screenshots have not been uploaded with this entry.
