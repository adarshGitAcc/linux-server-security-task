# System Hardening Report
**Project Name:** Server Surface Minimization & Port Audit  
**Date:** May 26, 2026  
**Auditor:** Adarsh (Intern Security Engineer)  
**Target Host:** Ubuntu Server Minimal Environment  

---

## 1. Network Interface & Open Ports Baseline
A network socket diagnostic was executed utilizing `sudo ss -tulnp` to identify listening endpoints and evaluate potential exposure risks.

### Active Socket Registry Table
| Protocol | Port | Bind Address | Service Process | Security Posture / Notes |
| :--- | :--- | :--- | :--- | :--- |
| **TCP** | 22 | `0.0.0.0` / `[::]` | `sshd` | **SECURED** - Root logins deactivated; protected by active Fail2Ban jail. |
| **TCP** | 80 | `0.0.0.0` / `[::]` | `nginx` | **OPERATIONAL** - Main reverse-proxy gateway interface. |
| **TCP** | 8080 | `0.0.0.0` / `[::]` | `docker-proxy` | **ISOLATED** - Relays traffic into the sandboxed application container environment. |
| **UDP** | 53 | `127.0.0.53` | `systemd-resolve` | **INTERNAL** - Internal loopback DNS resolver daemon. Safe. |

---

## 2. Risk Observations & Evaluation

* **Unused Port Mitigation:** Port 443 modifications were deliberately rolled back to clean Nginx configuration footprints for Certbot staging. No rogue third-party database listeners or vulnerable legacy services (such as RPC or Telnet) were detected during network profiling.
* **Container Layer Segmentation:** Application delivery over Port 8080 is managed through isolated kernel namespaces via Docker engine proxying, preventing native underlying filesystem compromise.
* **Firewall Integrity:** Open ports correspond directly with authorized rules explicitly permitted inside our active UFW firewall layer.

---

## 3. Implemented Security Controls Verification Checklist
* [x] Restrictive network socket binding layout verified.
* [x] Unnecessary network service endpoints disabled or uninstalled.
* [x] Isolated sandbox container instance verified and active on standalone loopback matrix.