# Enterprise Network & Security Lab — Troubleshooting and RCA

**Author:** Balaji Ramalingam  
**Scope:** Previously performed lab troubleshooting; not completion of the dedicated troubleshooting module.

## Incident register

| ID | Symptom | Diagnosis / evidence | Corrective action | Validation / status |
|---|---|---|---|---|
| INC-01 | PC1 could not reach ISP loopback | Gateway and firewall LAN reachable; firewall policy table initially empty | Created LAN-to-WAN ICMP policy | PC1 ping to 3.3.3.3 succeeded (5/5); resolved |
| INC-02 | BGP prefixes not exchanged | FRR summary displayed (Policy); explicit eBGP import/export policies required | Configured prefix lists and route maps on R2 and R3 | Three prefixes visible in each BGP table; resolved |
| INC-03 | Simulated OSPF adjacency withdrawal | R3 eth0 made passive; OSPF routes withdrawn | Floating static routes with AD 200 provided fallback; restored adjacency | Static routes selected during withdrawal; OSPF AD 110 restored. Same physical path; uninterrupted traffic not verified |
| INC-04 | UDP return traffic failed | Outbound SNAT packet captured; no reply initially; listener job suspended and wildcard binding observed | Ran foreground UDP listener bound to 3.3.3.3 | Bidirectional payload and NAT session counters verified; exact original cause not conclusively isolated |
| INC-05 | Zabbix VM connectivity issue | Management interface previously down/no carrier | Restarted VM through GNS3; interfaces subsequently up | Management and LAN addresses verified; exact adapter correction not recorded |
| INC-06 | FortiGate SNMPv3 OID polling timeout | Probe response observed but subsequent authenticated requests timed out | Synchronized SNMPv3 credentials on firewall and Zabbix | CPU and memory metrics received; credential mismatch suspected, not independently proven |
| INC-07 | R1 unavailable during simulated failure | Router suspended; ICMP trigger reported High problem | Resumed R1 | Failure alert observed; recovery confirmed by operator, no recovery screenshot |
| INC-08 | R2 monitoring blocked | Firewall policy creation returned maximum entries error; ICMP probes failed | Preserved existing policies; deferred R2 monitoring | Open; exact license restriction not independently confirmed |
| INC-09 | FRR SNMP tools unavailable | Alpine package repository access and DNS resolution failed | Deferred offline package installation | Open; router ICMP monitoring remains available |

## Operational lessons
- Check interface state, addressing, routes and policy order before changing configurations.
- Verify routing control plane and data plane separately.
- Use packet captures, session counters and logs to distinguish policy drops from missing replies.
- Use explicit BGP prefix filters and document failover limitations.
- Rotate exposed lab credentials and use distinct SNMP authentication and privacy secrets before publishing.
- Never publish credentials, hashes or license details.

## Remaining scope
Dedicated Module 13 troubleshooting exercises, remaining Wireshark analysis, R2 monitoring, FRR SNMP installation, unauthorized SNMP source testing, and email notification testing remain deferred. This report is based on previously recorded lab observations and operator confirmations, not a fresh inspection of live devices.
