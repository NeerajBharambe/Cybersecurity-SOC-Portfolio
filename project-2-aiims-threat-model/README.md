# Project 2 — MITRE ATT&CK threat model: AIIMS Delhi ransomware attack

## Overview
Analysed the November 2022 ransomware attack on AIIMS Delhi using
publicly available information. Mapped the full attack chain to MITRE
ATT&CK, identified security control gaps, and produced detection
recommendations per technique with ISO 27001 control mapping.

## Attack summary
- Date: 23 November 2022
- Impact: 100+ servers encrypted, 40 million patient records
- Duration: 23 days of disruption (manual operations)
- Malware: Wammacry, Mimikatz, Trojan

## MITRE ATT&CK coverage
15 techniques mapped across 9 tactics

![ATT&CK heat map](./Mitre-attack-map/aiims-attack-heatmap.svg)

## Deliverables
- [Threat intelligence report](./TIR-001-AIIMS-Threat-Intelligence-Report.pdf)
- [Attack timeline](./attack-timeline.xlsx)
- [ATT&CK layer JSON](./Mitre-attack-map/aiims-attack-layer.json)

## Skills demonstrated
- Open-source threat intelligence research
- MITRE ATT&CK framework mapping (15 techniques, 9 tactics)
- Detection engineering recommendations per technique
- ISO 27001 control gap identification
- Indian regulatory context (CERT-In, IT Act 2000, DPDP Act 2023)
