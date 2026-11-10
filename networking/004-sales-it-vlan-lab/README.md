# Sales and IT VLAN Lab

Built on November 10, 2026 in Cisco Packet Tracer 9.0.1.

This lab separates Sales and IT into two VLANs, uses an 802.1Q trunk to a router, and provides inter-VLAN routing and DHCP through R1.

Download [sales-it-vlan-lab.pkt](sales-it-vlan-lab.pkt) and open it in Cisco Packet Tracer.

## Design

The topology uses one Cisco 2911 router (R1), one Cisco 2960 switch (SW1), and four PCs.

| Department | VLAN | Subnet | Default gateway | DHCP range |
|---|---|---|---|---|
| Sales | 10 | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.21–254 |
| IT | 20 | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.21–254 |

| SW1 interface | Connection | Configuration |
|---|---|---|
| Fa0/1–2 | Sales PCs | Access VLAN 10 |
| Fa0/3–4 | IT PCs | Access VLAN 20 |
| Gi0/1 | R1 Gi0/0 | 802.1Q trunk allowing VLANs 10 and 20 |

R1 uses subinterfaces Gi0/0.10 and Gi0/0.20 with VLAN tags 10 and 20. The physical Gi0/0 interface has no IP address. DHCP pools SALES and IT exclude addresses .1 through .20 in their respective subnets.

## Deployment and troubleshooting

1. Created VLANs 10 and 20 and assigned the PC ports to their VLANs.
2. Configured the switch uplink as a trunk allowing both VLANs.
3. Configured the router subinterfaces and their matching 802.1Q tags.
4. Configured DHCP on R1.
5. Assigned the gateway addresses to the router subinterfaces and requested DHCP addresses on the PCs.
6. Checked interface status, routing, DHCP bindings, and connectivity.

During configuration, IOS rejected 192.168.10.0/24 and 192.168.20.0/24 as interface addresses with a "Bad mask /24" message. These are network addresses. Assigning the usable addresses 192.168.10.1/24 and 192.168.20.1/24 corrected the issue.

DHCP pools were initially placed on SW1 and were moved to R1 to match the design. Both IT switch ports were also explicitly configured in access mode.

## Recorded verification

The following results come from CLI output reviewed during the lab session.

| Check | Observed result |
|---|---|
| SW1 VLAN membership | Fa0/1–2 in VLAN 10 and Fa0/3–4 in VLAN 20 |
| SW1 trunk | Gi0/1 trunking with VLANs 10 and 20 active and forwarding |
| R1 subinterfaces | Gi0/0.10 at 192.168.10.1 and Gi0/0.20 at 192.168.20.1, both up/up |
| R1 routing table | Connected routes for both /24 subnets and local routes for both gateway addresses |
| DHCP bindings | 192.168.10.21, 192.168.10.22, 192.168.20.21, and 192.168.20.22 |
| Sales-PC1 configuration | 192.168.10.21, mask 255.255.255.0, gateway 192.168.10.1 |
| Sales-PC1 to 192.168.10.1 | 4 of 4 replies |
| Sales-PC1 to 192.168.20.21 | Initial attempt received 3 of 4 replies, repeat received 4 of 4 |
| Sales-PC1 to 192.168.20.22 | Initial attempt received 3 of 4 replies |

The initial ping timeouts are consistent with ARP resolution. The outputs demonstrate DHCP leases in both VLANs and successful traffic from Sales-PC1 to both IT addresses.

A repeat test to 192.168.20.22 and tests originating from Sales-PC2 were suggested, but their results were not supplied. The uploaded Packet Tracer file has not been independently reopened or retested during the upload.

## Recheck the lab

On SW1, run the following commands.

```text
show vlan brief
show interfaces trunk
```

On R1, run the following commands.

```text
show ip interface brief
show ip route
show ip dhcp binding
```

On Sales-PC1, run the following commands.

```text
ipconfig
ping 192.168.10.1
ping 192.168.20.21
ping 192.168.20.22
```

From Sales-PC2, test 192.168.10.21 and 192.168.20.21. Repeat an initial ping if ARP resolution causes a timeout.
