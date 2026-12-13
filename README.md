# Enterprise Network & Security Lab

A hands-on enterprise networking, firewall security and NOC monitoring lab built by **Balaji Ramalingam** using GNS3, FRRouting, FortiGate, Wireshark and Zabbix.

## Architecture

![GNS3 topology](01-GNS3-Topology.png)

```text
R3-ISP --- R2-EDGE --- FortiGate --- R1-CORE
                                       |--- User LAN
                                       |--- Server LAN
```

## Technologies and implementation

| Area | Implementation |
|---|---|
| Routing | Static routes, OSPF area 0, eBGP AS 65001/65002, prefix lists and route maps |
| Security | FortiGate firewall policies, source NAT/PAT and destination NAT lab exercises |
| Monitoring | Zabbix ICMP, FortiGate SNMPv3, CPU, memory and bandwidth monitoring |
| Troubleshooting | Wireshark packet analysis, routing verification, simulated outages and RCA |

## IP addressing

| Segment | Network |
|---|---|
| ISP–Edge | 10.0.0.0/30 |
| Edge–Firewall | 10.0.0.4/30 |
| Firewall–Core | 10.0.0.8/30 |
| User LAN | 192.168.10.0/24 |
| Server LAN | 192.168.20.0/24 |

[Full IP addressing table](IP-Addressing-Table.xlsx)

## Configuration captures

- [Core router](R1-CORE-Configuration.txt)
- [Edge router](R2-EDGE-Configuration.txt)
- [ISP router](R3-ISP-Configuration.txt)
- [FortiGate](FortiGate-Configuration.txt)

These are original lab captures, not production-ready deployment templates. The core capture contains an erroneous default route via its own address (10.0.0.10); the intended next hop is FortiGate at 10.0.0.9. Remove the self-referencing route on the lab device and verify the routing table before exporting a new capture.

## Monitoring and practical evidence

![NOC dashboard](01-NOC-Dashboard.png)

| Evidence | Screenshot |
|---|---|
| Monitored devices | [View](02-Monitored-Devices.png) |
| UDP packet capture | [View](02-UDP-Packet-Capture.png) |
| Router failure alert | [View](03-Router-Failure-Alert.png) |
| Firewall CPU and memory | [CPU](03a-Firewall-CPU.png) / [Memory](03b-Firewall-Memory.png) |
| Core and ISP monitoring | [Core](04-Core-Router-Monitoring.png) / [ISP](04-ISP-ICMP-Verification.png) |
| Alert configuration | [Firewall](07-Firewall-Alert-Configuration.png) / [Core](08-Core-Alert-Configuration.png) |
| Bandwidth | [WAN](09-WAN-Bandwidth.png) / [LAN](10-LAN-Bandwidth.png) |

## Validation and limitations

- Recorded lab results include ICMP connectivity, BGP prefix exchange, OSPF withdrawal with floating static fallback, bidirectional UDP NAT traffic, SNMPv3 metrics and a simulated router outage alert.
- OSPF/BGP, TCP PAT and DNAT CLI verification screenshots are not included. Recovery was operator-confirmed without a screenshot.
- Floating static fallback uses the same physical path; physical redundancy and uninterrupted traffic were not demonstrated.
- R2 monitoring, FRR SNMP installation, additional Wireshark analysis, unauthorized SNMP source testing and email notifications remain pending.

See the [troubleshooting and RCA report](RCA-Report.md) for incident-level evidence and limitations.

## Security note

This is an isolated educational lab. Review configuration exports and screenshots for credentials, identifiers and other sensitive information before publishing. Do not reuse lab credentials in production.
