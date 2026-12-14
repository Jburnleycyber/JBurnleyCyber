
# Jarrel Burnley

**Cybersecurity | Security Operations | Incident Investigation | CompTIA Security+**

## About Me

CompTIA Security+ certified IT professional with a background in technical support, 10 years of leadership experience, and hands-on cybersecurity training.

My technical focus includes security operations, SIEM monitoring, threat detection, alert triage, incident investigation, and detection engineering.

I develop practical cybersecurity projects that simulate enterprise security operations and demonstrate my ability to investigate threats, correlate security telemetry, document findings, and recommend remediation.

## Certifications & Training

- **CompTIA Security+** — Certified
- **CompTIA CySA+** — In Progress
- **Infosec Institute** — Cybersecurity Intensive

## Featured Cybersecurity Projects
- [Operation Silent Breach](https://github.com/Jburnleycyber/Operation-Silent-Breach): Built a Splunk dashboard covering 16,452 simulated events across six log sources. Triaged 25 endpoint alerts, closed 24 as false positives, and correlated VPN, endpoint, DNS, and firewall logs to escalate one suspected account compromise.
- [Operation Shadow Identity](https://github.com/Jburnleycyber/Operation-Shadow-Identity): Investigated a simulated password spray targeting 30 accounts in Microsoft Sentinel and checked subsequent sign-ins for signs of compromise. Built a scheduled KQL detection mapped to MITRE ATT&CK and validated it against four scenarios, including three that should not trigger an alert.
- [Operation Access Control](https://github.com/Jburnleycyber/Operation-Access-Control): Used Keycloak to handle three mock access requests: onboard an employee, transfer them from Support to Finance, and offboard them. Verified that old group access was removed, the existing session was explicitly ended, and a fresh sign-in was denied.
- [Operation Cloud Access](https://github.com/Jburnleycyber/Operation-Cloud-Access): Configured a Microsoft Entra ID test app to require user assignment, then compared sign-ins from assigned and unassigned users. Removed the assigned user’s app access without disabling the account and used audit and sign-in logs to verify that the next sign-in was denied.
- [Operation Scoped Access](https://github.com/Jburnleycyber/Operation-Scoped-Access): Delegated Active Directory password resets to Help Desk for the Support OU only. Verified the same non-admin account could reset a Support password but was denied in Finance, and confirmed the successful reset in the domain controller audit log.
- [Operation Iron Shield](https://github.com/Jburnleycyber/Operation-Iron-Shield): Used an authenticated Nessus scan to identify 17 critical and high-severity findings on a Windows 11 lab VM. Applied updates, investigated and fixed the one high-severity finding that remained, then confirmed zero critical or high findings in the final authenticated scan.
### Operation Silent Breach — Enterprise SOC Simulation

**Splunk Enterprise | SPL | Sysmon | EDR | Incident Response | Detection Engineering**

Designed and operated a simulated enterprise Security Operations Center to demonstrate end-to-end security monitoring, alert management, incident investigation, and detection engineering.

#### Enterprise SOC Monitoring Dashboard

![Enterprise SOC Operations Center](./soc-dashboard.png)

#### Project Results

| Metric | Result |
|---|---:|
| Security Events Ingested | 16,452 |
| Security Telemetry Sources | 6 |
| EDR Alerts Investigated | 25 |
| False Positives Closed | 24 |
| True Positives Escalated | 1 |
| Potential Alert Volume Reduction | 96% |
| Known True Positives Retained | 1 of 1 |
| Synthetic Detection Tests Passed | 6 of 6 |

#### Technical Accomplishments

- Developed a centralized Splunk SOC monitoring dashboard for enterprise security telemetry.
- Built a persistent alert management workflow supporting investigation, disposition, documentation, and escalation.
- Investigated and documented 25 endpoint security alerts.
- Identified and escalated a true-positive incident involving suspected credential compromise, suspicious PowerShell execution, potential command-and-control activity, and data staging.
- Correlated authentication, endpoint, DNS, and firewall telemetry to reconstruct an incident timeline.
- Developed evidence-based containment and remediation recommendations.
- Designed and backtested SPL-based detection tuning logic.
- Validated detection logic against historical alerts and six synthetic test cases.

Detection tuning demonstrated a potential 96% reduction in historical alert volume while retaining the only known true positive. Results are based on simulated telemetry and historical backtesting, not production deployment.

#### Project Deliverables

- Professional technical case study
- Enterprise SOC dashboard
- True-positive incident investigation
- False-positive investigation
- Detection engineering and validation report
- SPL detection and backtesting queries
- Supporting investigation evidence
- Simulated enterprise security datasets

**[View Full Project — Operation Silent Breach](https://github.com/Jburnleycyber/Operation-Silent-Breach)**

## Technical Skills

| Category | Tools & Competencies |
|---|---|
| SIEM | Splunk Enterprise, Microsoft Sentinel |
| Query Languages | SPL, KQL |
| Endpoint Security | Microsoft Defender for Endpoint |
| Security Operations | Alert Triage, Incident Investigation, Threat Analysis |
| Detection Engineering | Behavioral Analysis, Detection Tuning, Historical Backtesting |
| Identity & Access | Active Directory, Microsoft Entra ID, MFA |
| Network Security | TCP/IP, DNS, Firewall Analysis, VPN |
| Security Frameworks | MITRE ATT&CK, NIST |
| Operating Systems | Windows, Linux, macOS |
| IT Administration | Microsoft 365, Endpoint Troubleshooting, Technical Support |
| Documentation | Incident Reporting, Ticket Management, Evidence Collection |

## Areas of Focus

- Security Operations Center (SOC)
- Cybersecurity Analysis
- Incident Response
- Threat Hunting
- Detection Engineering
- SIEM and EDR Technologies
- Continuous Security Monitoring

## Professional Development

Continuously developing practical cybersecurity skills through hands-on security investigations, enterprise SOC simulations, detection engineering projects, and professional certification preparation.

## Connect With Me

**[LinkedIn](https://www.linkedin.com/in/jarrel-burnley-00580839b/)**

**[GitHub](https://github.com/Jburnleycyber)**

Houston, Texas | Open to Remote Cybersecurity Opportunities
