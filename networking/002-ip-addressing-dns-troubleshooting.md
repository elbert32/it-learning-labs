# Lab 002 — IPv4 Addressing and DNS Troubleshooting

**Date documented:** October 22, 2026  
**Environment:** Guided conversational paper lab; no live devices or commands  
**Scenario:** Embrey HR, Ticket 119 (fictional training scenario)  
**Status:** Paper-lab analysis completed with guidance; live verification not performed

## Objective

Review workstation and printer settings, identify an IP conflict and configuration mismatches, propose valid settings, and explain how to verify connectivity and DNS.

## Scenario and evidence supplied

Zoe reports intermittent workstation connectivity and a printer that cannot communicate with HR computers. Cables and switch ports are assumed operational. Static addressing is used in this exercise.

| Approved item | Value |
|---|---|
| HR network | 192.168.45.64/26 |
| Router LAN address | 192.168.45.65 |
| DNS server | 192.168.45.70 |
| Addresses assigned to other devices | 192.168.45.66–192.168.45.80 |
| Availability | All other usable addresses are available, excluding the router |

| Original setting | Workstation | Printer |
|---|---|---|
| IP | 192.168.45.75 | 192.168.45.130 |
| Mask | 255.255.255.224 | 255.255.255.192 |
| Gateway | 192.168.45.1 | 192.168.45.65 |
| DNS | 192.168.45.99 | 192.168.45.70 |

The symptoms alone do not establish one cause. The approved settings and supplied address list establish the configuration errors below.

## Subnet calculations

| Item | Result |
|---|---|
| Network | 192.168.45.64/26 |
| Mask | 255.255.255.192 |
| Total addresses | 64 |
| Usable capacity | 62 |
| First usable | 192.168.45.65 |
| Last usable | 192.168.45.126 |
| Broadcast | 192.168.45.127 |

A /26 leaves 6 host bits: 2^6 = 64 total addresses. Broadcast is 64 + 64 - 1 = 127 in the final octet. Excluding network and broadcast leaves .65–.126.

## Findings and proposed corrections

| Device | Finding | Correction |
|---|---|---|
| Workstation | .75 is assigned to another device according to the supplied inventory. | Change to 192.168.45.81. |
| Workstation | Its /27 mask does not match the intended /26. | Use 255.255.255.192. |
| Workstation | .1 is not the approved gateway and is outside the intended subnet. | Use 192.168.45.65. |
| Workstation | .99 does not match the approved DNS server. | Use 192.168.45.70. |
| Printer | .130 belongs to 192.168.45.128/26, outside HR's subnet. | Change to 192.168.45.82. |

I identified all four workstation mismatches and chose .81 as its replacement address. I chose .82 for the printer. During review, I initially suggested changing the printer gateway; it already matched the approved router, so its gateway, mask, and DNS stay unchanged.

## Proposed final configurations

| Setting | Workstation | Printer |
|---|---|---|
| IP | 192.168.45.81 | 192.168.45.82 |
| Mask | 255.255.255.192 | 255.255.255.192 |
| Gateway | 192.168.45.65 | 192.168.45.65 |
| DNS | 192.168.45.70 | 192.168.45.70 |

The scenario confirms .81 and .82 are available. They are different, lie within the usable range, and do not conflict with the router or the supplied inventory. In a real environment, availability would need confirmation through approved address records, DHCP reservations, and the network team's process; a silent ping does not prove an address is free.

## Same-network analysis

- Original workstation: 192.168.45.75/27 belongs to **192.168.45.64/27**, covering .64–.95.
- Original printer: 192.168.45.130/26 belongs to **192.168.45.128/26**, covering .128–.191.
- After correction, both belong to **192.168.45.64/26**, covering .64–.127.

The original devices do not share the intended subnet. The corrected addresses do. Sharing an IP subnet does not by itself confirm connectivity; Layer 2 connectivity, VLAN configuration, firewall rules, and device state still matter.

## Verification plan

These are proposed checks, not commands I executed. All actual results remain **not performed**.

| Check | Purpose | Expected result or interpretation |
|---|---|---|
| Run `ipconfig /all` on the workstation | Verify the active adapter's configuration. | IP .81, /26 mask, gateway .65, DNS .70. |
| Inspect the printer's network configuration | Confirm its corrected settings. | IP .82 with the approved mask, gateway, and DNS. |
| From the workstation, run `ping 192.168.45.82` | Check IP reachability to the printer. | Replies if the printer permits ICMP echo. No reply alone is inconclusive. |
| Print a test page | Verify the user's actual printing task. | A successful test print, assuming the queue and driver are configured correctly. |
| Run `ping 192.168.45.65` | Check reachability to the gateway. | Replies if ICMP echo is permitted. |
| Run `ping 8.8.8.8` if external IP connectivity has not already been established | Check reachability to a known external address without DNS. | A reply supports external IP connectivity; no reply is inconclusive. |
| Run `nslookup google.com` | Check resolution using the workstation's configured DNS server. | The responding DNS server is .70 and IP addresses are returned. |
| Optionally run `nslookup google.com 192.168.45.70` | Query the approved DNS server explicitly if troubleshooting continues. | The approved server answers. This alone does not validate the workstation's default DNS setting. |
| Open a website | Verify browsing after the DNS check. | The page loads successfully. |

I proposed pinging the printer and later pinging google.com. The review clarified that a displayed resolved address in ping output supports name resolution, while ping replies separately test ICMP reachability. A targeted nslookup followed by opening a website gives clearer DNS and browsing checks.

If verification fails, investigate the specific failing stage, document actual evidence, and escalate according to support procedures. Do not mark the real-world incident resolved solely because the proposed settings are correct.

## Ticket resolution summary

**Findings:** The supplied inventory identifies a workstation IP conflict. Its mask, gateway, and DNS also mismatch the approved configuration. The printer's IP is outside the intended HR subnet.

**Proposed action:** Assign .81 to the workstation and .82 to the printer. Correct the workstation mask, gateway, and DNS. Keep the printer's already-correct mask, gateway, and DNS.

**Verification:** Planned above. No live test results or successful printing are claimed.

**Disposition:** Paper analysis complete with guidance. A live deployment would remain pending configuration changes and verification.

## Lessons learned

- Check the assigned-address list before selecting a static IP.
- An address can look similar but belong to a different subnet.
- A gateway and a DNS server serve different roles; DNS does not universally have to be in the client's subnet.
- Verify whether a setting is already correct before changing it.
- Distinguish IP reachability, DNS resolution, and application functionality.
- Preserve the difference between proposed tests and observed results.
