# Secure Linux Web Server Infrastructure Deployment

## Project Overview
This repository contains the production deployment logs, verification screenshots, and infrastructure hardening documentation compiled during my Server Administration and Cyber Security internship project. 

The core objective was to transform a completely baseline Linux instance into an enterprise-hardened environment capable of delivering application assets securely while mitigating perimeter access risks, resource exploitation, and internal configuration changes.

---

## 🏗️ Repository Structure
The project files are systematically cataloged according to the deployment guidelines:

```text
linux-server-security/
├── screenshots/                     # Verification images captured during development
│   ├── ufw_configured.png           # Firewall status matrix rules
│   ├── fail2ban_status.png          # Active intrusion prevention jail monitoring
│   ├── docker_container_running.png # Isolated Nginx container validation
│   ├── lynis_audit_results.png      # Baseline security scan summary output
│   └── nginx_rate_limiting_proof.png # Verified HTTP 503 Denial-of-Service prevention
├── reports/                         # Formatted security reports
├── SECURITY_AUDIT_REPORT.md         # Lynis audit diagnostics and system baseline
├── SYSTEM_HARDENING_REPORT.md       # Socket profiles, open listening ports, and UFW details
├── SECURITY_RECOMMENDATIONS.md      # Advanced bonus hardening frameworks (SSH, IDS, Rate Limits)
└── README.md                        # Master repository introduction documentation