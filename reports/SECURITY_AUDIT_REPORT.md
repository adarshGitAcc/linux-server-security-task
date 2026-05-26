# Security Audit Report
**Project Name:** Secure Linux Web Server Infrastructure  
**Date:** May 26, 2026  
**Auditor:** Adarsh (Intern Security Engineer)  
**Target System:** Ubuntu Server (Bridged Environment)  

---

## 1. Executive Summary
An automated and manual security audit was conducted on the core Linux deployment infrastructure. The objective was to baseline system vulnerabilities, establish access mitigation strategies, and prepare the host machine for secure web deployment applications.

* **Initial Security Baseline (Hardening Index):** 61/100
* **Audit Assessment Tool:** Lynis v3.x Enterprise Security Auditor

---

## 2. Audited Components & Findings

### A. Remote Access (SSH Security)
* **Status:** SECURED
* **Implementation Details:** Root user login capabilities have been completely deactivated (`PermitRootLogin no`) inside the global service configuration wrapper. Remote administrative access requires explicit credential validation via standard unprivileged accounts.
* **Risk Mitigation:** Eliminates common automated script dictionary brute-force attacks targetting the root credential directly.

### B. Network Traffic Regulation (UFW Firewall)
* **Status:** ACTIVE & RESTRICTIVE
* **Implementation Details:** Uncomplicated Firewall (UFW) rules have been configured to follow a "Default Deny" posture for incoming data packets. Inbound corridors have been strictly restricted to:
  * Port 22 (SSH Remote Access Management)
  * Port 80 (Standard Web HTTP Transport)
  * Port 443 (Secure Web HTTPS Transport)
* **Risk Mitigation:** Limits the attack surface area by automatically blocking unexpected scanner probes seeking unassigned open ports.

### C. Perimeter Defense & Intrusion Prevention (Fail2Ban)
* **Status:** OPERATIONAL
* **Implementation Details:** Fail2Ban service daemon is actively listening and analyzing authentication telemetry (`/var/log/auth.log`). Automated filtering parameters are configured to lock down and dynamically inject firewall blocks against source IPs exhibiting persistent authentication failure thresholds.

### D. Cryptographic Layer & Transport Security (SSL/TLS)
* **Status:** VERIFIED (Certbot Integration Configured)
* **Implementation Details:** Nginx web platform has been integrated with Certbot production packages to handle ACME cryptographic validation protocols. 

---

## 3. Security Vulnerabilities & Suggestions
Based on the systemic diagnostics provided during the Lynis engine execution, the following infrastructure recommendations are designated for post-deployment remediation to advance our system hardening past a score of 60:

1. **Kernel Hardening:** Implement tighter parameters for shared memory locations and system logs file protection profiles.
2. **Account Integrity Maintenance:** Introduce standard user profile password expiration rules (password aging intervals) to maintain long-term validation lifecycle controls.
3. **Audit Framework Daemon:** Setup deep-level kernel audit system tools (`auditd`) to index continuous process changes across vital system file spaces.