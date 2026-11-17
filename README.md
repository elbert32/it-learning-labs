# IT Learning Labs

My networking and cloud practice labs, troubleshooting notes, and lessons learned.

This portfolio records my learning process: the problem, evidence, diagnosis, configuration changes, verification, and lessons learned. Each entry identifies whether the work used a conversational simulation, network simulator, virtual machine, or cloud environment.

## Completed networking labs

| Date | Lab | Environment | Skills |
| --- | --- | --- | --- |
| 2026-10-16 | [001 — Incorrect default gateway](networking/001-default-gateway.md) | ChatGPT command-line simulation | IPv4, subnets, default gateways, ipconfig, ping, netsh |
| 2026-10-22 | [002 — IPv4 addressing and DNS troubleshooting](networking/002-ip-addressing-dns-troubleshooting.md) | Guided conversational paper lab; no live tests | IPv4, /26 subnetting, IP conflicts, gateways, DNS, verification planning |
| 2026-10-31 | [003 — Small office network](networking/003-office-network/README.md) | Cisco Packet Tracer 9.0.1 | Static IPv4, switch management, DNS, HTTP, ping, troubleshooting |
| 2026-11-10 | [004 — Sales and IT VLAN network](networking/004-sales-it-vlan-lab/README.md) | Cisco Packet Tracer 9.0.1 | VLANs, 802.1Q trunking, router-on-a-stick, DHCP, inter-VLAN routing, ping, troubleshooting |
| 2026-11-13 | [005 — Small hotel network and guest ACL](networking/005-hotel-guest-acl-lab/README.md) | Cisco Packet Tracer | VLANs, trunking, router-on-a-stick, DHCP, extended ACLs, implicit deny troubleshooting, verification |

| 2026-11-16 | [006 — Two-hotel expansion](networking/006-hotel-expansion-ospf-vlsm/README.md) | Cisco Packet Tracer | VLSM, VLANs, DHCP, OSPF, intersite routing, guest isolation ACLs, verification |

## Add a lab

1. Open [the lab template](templates/lab-template.md) and copy its text.
2. From the repository Code page, choose **Add file → Create new file**.
3. Name it `networking/003-your-lab-name.md` or `aws/001-your-lab-name.md`.
4. Paste the template and fill in the details using your actual results.
5. Select **Commit changes** to save a recorded revision.
6. Add a link to the new lab in this README.

## Planned cloud labs

AWS lab records will be added after the exercises are performed.

## Documentation practices

- Distinguish observed output from simulated or example output.
- Explain why a command was used, not just which command was entered.
- Record unsuccessful tests and what they ruled out.
- Add screenshots or configuration files when available; remove passwords, tokens, account identifiers, and customer information.
- Describe lab experience accurately; simulated exercises are not production work.
