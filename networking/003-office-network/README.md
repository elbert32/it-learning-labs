# Small Office Network Lab
Built and configured by Elbert Fuqua in Cisco Packet Tracer.

## Overview
A simulated office LAN connecting Reception, Sales, and IT workstations to a DNS/web server and shared printer through a central switch. The router provides the LAN gateway. This exercise covers static IPv4 addressing, switch management, DNS, HTTP, and connectivity verification.

![Office topology](screenshots/topology.png)

## Addressing plan
Network: **192.168.30.0/24**. Subnet mask: **255.255.255.0**.

| Device | IP address | Role |
| --- | --- | --- |
| Router | 192.168.30.1 | Default gateway |
| Switch | 192.168.30.2 | VLAN 1 management |
| Server | 192.168.30.10 | DNS and HTTP |
| Printer | 192.168.30.20 | Shared network printer |
| Reception PC | 192.168.30.101 | Workstation |
| Sales PC | 192.168.30.102 | Workstation |
| IT PC | 192.168.30.103 | Workstation |

Device gateway: **192.168.30.1**. PC DNS server: **192.168.30.10**.
The topology uses a PT8200 router, 2960-24TT switch, three PC-PT devices, a Server-PT, and a Printer-PT.

## Configuration summary
- Assigned static IP addresses in the same /24 subnet.
- Configured the router LAN interface, GigabitEthernet0/0/0, with 192.168.30.1 and enabled it.
- Assigned the switch management IP to interface VLAN 1 and configured its default gateway.
- Enabled HTTP and DNS on the server.
- Added an A record mapping **intranet.office.test** to **192.168.30.10**.

This is a single-LAN simulation. No ISP connection, NAT, or internet access was configured. A successful printer ping verifies network reachability, not an actual print job.

## Verification
All three PCs were reported tested successfully by the lab author. The screenshots below provide representative evidence, rather than separate captures from every PC.

| Test | Result |
| --- | --- |
| Ping router: 192.168.30.1 | Passed |
| Ping switch: 192.168.30.2 | Passed on retry |
| Ping server: 192.168.30.10 | Passed |
| Ping printer: 192.168.30.20 | Passed |
| Open http://192.168.30.10 | Passed |
| Open http://intranet.office.test | Passed |

### Router, switch, and server connectivity
The capture includes an initial switch timeout, followed by a successful retry with 0% packet loss. The precise cause of the initial timeout was not established.

![Router, switch, and server pings](screenshots/ping-infrastructure.png)

### Printer and workstation connectivity
This capture shows successful replies from the printer and addresses .101 and .102. It does not identify the source PC.

![Printer and workstation pings](screenshots/ping-printer-workstations.png)

### Website accessed by hostname
The Reception PC loaded the server's default Packet Tracer page using the DNS name, demonstrating name resolution and HTTP access.

![Website by DNS name](screenshots/website-dns.png)

### Website accessed by IP
![Website by IP address](screenshots/website-ip.png)

## Troubleshooting and lessons learned
- Checked actual router interface names with `show ip interface brief`; this model uses 0/0/0 rather than 0/0.
- Distinguished the server's own IP address from its DNS client setting.
- Used IP-based website access to check HTTP independently of hostname resolution.
- Investigated an initial printer timeout and verified successful responses afterward; the specific corrective change was not recorded.
- Learned that a switch management IP belongs to a VLAN interface and is separate from its basic forwarding function.

## Open and reproduce
1. Download [Office Lab PT.pkt](Office%20Lab%20PT.pkt) and open it in Cisco Packet Tracer. The lab was built using version 9.0.1.
2. Wait for links to become active.
3. From each PC, use Desktop → Command Prompt to ping .1, .2, .10, and .20 on the 192.168.30.0/24 network.
4. Open Desktop → Web Browser and visit `http://intranet.office.test`.
5. Compare results with the addressing plan and screenshots.

## Environment and scope
This project records hands-on work in a network simulator, completed on October 31, 2026. It is a learning lab rather than a production deployment.
