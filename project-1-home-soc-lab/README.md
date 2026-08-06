# Project 1 — Home SOC Lab with Wazuh SIEM

## Overview
Built a 3-VM home SOC lab using VirtualBox to simulate real
cyberattacks and detect them using Wazuh SIEM. Ran 3 controlled
attacks from Kali Linux against an Ubuntu victim, investigated
alerts, and wrote formal L1 analyst investigation reports with
MITRE ATT&CK mapping.

## Lab Architecture
- **Wazuh Server** (OVA) — SIEM, log collection, dashboard
- **Ubuntu Agent** (Ubuntu 22.04) — victim machine with Wazuh agent
- **Kali Linux** (2026.2) — attacker machine (Hydra, Nmap)
- Network: VirtualBox Bridged Adapter

![Lab Architecture](./lab-architecture.svg)

## Attacks Simulated

| Attack | Tool | MITRE Technique | Wazuh Alert |
|--------|------|-----------------|-------------|
| SSH Brute Force | Hydra | T1110.001 | Rule 5763 — CRITICAL |
| Network Port Scan | Nmap | T1046 | Detection gap identified |
| SSH Remote Access | SSH | T1021.004 | Rule 5715 — HIGH |
| Backdoor Account | useradd | T1136.001 | Rule 5902 — HIGH |
| Cron Persistence | tee | T1053.003 | FIM alert |

## Key Findings
- Wazuh detected brute-force within 30 seconds of attack start
- Rule 5902 fired immediately on backdoor account creation
- Port scan detection gap identified — Suricata integration recommended
- 5 MITRE ATT&CK techniques mapped across 4 tactics

## MITRE ATT&CK Coverage
![ATT&CK Heat Map](./Mitre-attack-map/mitre-heatmap.svg)

## Investigation Reports
- [AIR-001 — SSH Brute Force](./Reports/AIR-001 Brute Force.pdf)
- [AIR-002 — Port Scan](./Reports/AIR-002 Network Port Scan.pdf)
- [AIR-003 — Account Creation](./Reports/AIR-003 Backdoor Account Creation and Persistence.pdf)

## Skills Demonstrated
- SIEM deployment and configuration (Wazuh)
- Alert triage and investigation (L1 SOC workflow)
- Attack simulation in controlled lab environment
- MITRE ATT&CK framework mapping
- Detection gap analysis
- Formal incident report writing
