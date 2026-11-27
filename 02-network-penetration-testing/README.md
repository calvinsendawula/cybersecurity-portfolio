# Network penetration testing

## Objective and scope

Assess the exposure of a small, isolated lab network. Compare observed services and configurations with the lab's intended inventory, then document the risks and appropriate remediation. The scope is limited to explicitly authorised lab systems and covers service exposure, traffic observations and configuration hygiene.

## Tools

Kali Linux is the workstation. Nmap supports asset and service inventory, Wireshark supports traffic analysis, and Tenable Nessus supports vulnerability assessment.

## Deliverables and documentation

- `scope.md` for authorised systems, boundaries and a topology diagram.
- `inventory.md` for observed assets and services.
- `report.md` for supported findings, severity, remediation and verification after changes. Keep supporting evidence sanitised and link it from the report.

## Status

Initial scope documented. Network observations and report findings are pending.
