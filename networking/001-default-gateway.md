# Lab 001 — Troubleshoot an Incorrect Default Gateway

**Date:** 2026-10-16  
**Status:** Completed  
**Environment:** Guided ChatGPT simulation of a Windows administrator Command Prompt. No commands were executed on a real workstation and no real packets were sent.

## Objective

Identify why a workstation could reach a local printer but could not access the Internet, correct the configuration, and verify connectivity.

## Ticket

The employee could print, but could not access the Internet. Other employees had Internet access.

## Expected office configuration

| Setting | Expected value |
| --- | --- |
| Network | 192.168.5.0/24 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.5.1 |
| DNS server | 192.168.5.1 |
| Printer | 192.168.5.50 |

## Investigation

### 1. Inspect the workstation

I entered:

```cmd
ipconfig /all
```

The simulation returned these relevant settings:

```text
DHCP Enabled: No
IPv4 Address: 192.168.5.105
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.5.254
DNS Servers: 192.168.5.1
```

The workstation IP was on the office subnet, but its default gateway did not match the office router.

### 2. Test an outside IP

```cmd
ping 8.8.8.8
```

**Simulated result:** Four timeouts; 100% packet loss. This showed that the destination was not reachable in the exercise. A failed ping alone would not prove the cause in a real network.

## Diagnosis

The default gateway was incorrectly set to `192.168.5.254` instead of `192.168.5.1`.

The printer shared the workstation's /24 subnet, so printing did not require the default gateway. Traffic to other networks required the correct router.

## Change

I identified the gateway mismatch. With command syntax supplied during the guided exercise, I entered:

```cmd
netsh interface ipv4 set address name="Ethernet" source=static address=192.168.5.105 mask=255.255.255.0 gateway=192.168.5.1
```

The simulation completed without an error. The command preserved the static IP and subnet mask while correcting the gateway. The adapter name and address values are specific to this exercise.

## Verification

| Test | Simulated result | Meaning |
| --- | --- | --- |
| `ping 8.8.8.8` | Four replies; 0% loss | Outside IP connectivity restored |
| `ping amazon.com` | Name resolved and four replies; 0% loss | Name resolution and ICMP reachability worked |

The hostname test used a fictional documentation IP (`203.0.113.25`) in the simulated output; it was not a real lookup of Amazon's address. Browser access was not tested. Successful ping does not establish that HTTPS or a web application works.

## Lessons learned

- The IP address and subnet mask together determine the local subnet.
- A workstation can reach a same-subnet printer even when its default gateway is incorrect.
- Compare the configured gateway with the actual office router.
- Test an IP first, then a hostname, to help distinguish connectivity from name-resolution problems.
- Knowing what to inspect and how to interpret results matters more than memorizing a long configuration command.

## Next practice

Repeat this scenario in Packet Tracer or a controlled VM lab. Before changing settings, test the actual router, verify the address is appropriate for static use, and after the fix verify the applied configuration and browser access.
