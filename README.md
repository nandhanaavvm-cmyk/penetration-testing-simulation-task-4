# Task 4: Penetration Testing Simulation

This repository documents a controlled penetration testing simulation conducted in an isolated virtual lab environment for **Task 4 (Penetration Testing Simulation)** of my Ethical Hacking Internship at VirtualWorks.

---

## 1. Lab Setup & Target Environment

All testing was performed strictly inside a local, isolated **Host-Only Adapter** network in VirtualBox to ensure zero impact on external systems.

* **Attacker Machine:** Kali Linux (`192.168.56.10`)
* **Target Machine:** Metasploitable 2 (`192.168.56.20`) — *a deliberately vulnerable Linux VM designed for security training*
* **Network Configuration:** VirtualBox Host-Only Network (`192.168.56.0/24`)
* **Tools Used:** `nmap`, `searchsploit`, `msfconsole` (Metasploit Framework), `netcat`

---

## 2. Phase 1: Reconnaissance & Port Scanning

First, I verified connectivity to the target machine and ran an `nmap` service and version scan to discover open ports and running services.

```bash
nmap -sV -sC -p- 192.168.56.20
