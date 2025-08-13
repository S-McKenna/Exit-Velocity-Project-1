# Exit Velocity Project #1 — Enterprise-lite Security Build, Harden, Attack, Detect, Respond

**Primary goal:** Create a recruiter-ready, end-to-end showcase that proves practical security skills in an enterprise-lite lab.
**Primary home:** GitHub portfolio centerpiece.

## What this project proves in 30 seconds
- I can build and manage a small domain environment
- I can harden systems with sensible policies and baselines
- I can simulate an attack safely and legally inside a lab
- I can detect malicious activity with logs and network data
- I can respond and document an incident professionally

## Architecture (enterprise-lite)
- 1 x Windows Server (Domain Controller, central logging)
- 1 x Windows 10 client
- 1 x Kali Linux attacker
- Optional: additional server role later if useful

A diagram will live in `assets/diagrams/` when ready.

## Tooling
Free and trials:
- VirtualBox or VMware Workstation Player
- Windows Server Evaluation and Windows 10
- Kali Linux
- Wireshark
- Splunk Enterprise trial (single instance)
- Windows Defender
- Microsoft Security Compliance Toolkit or CIS Benchmarks
- Nmap and Metasploit inside Kali

## Project timeline and checkpoints
Eight weeks, with hard weekly checkpoints. Baseline time 3 hours per week, stretch 5–8 hours.

- **Week 1: Environment foundation**
  - Fresh installs for Server and Windows 10
  - Baseline snapshots
  - Deliverable: install notes and screenshots

- **Week 2: Enterprise-lite build**
  - Promote to Domain Controller (AD DS)
  - Create OUs, users, and groups
  - Join client to the domain
  - Deliverable: screenshots of domain join and test login

- **Week 3: Hardening phase 1**
  - Password and account lockout policies
  - Audit policy
  - Apply baselines with MSCT or CIS
  - Deliverable: before vs after settings

- **Week 4: Hardening phase 2**
  - Windows Firewall rules
  - Centralized logging to DC
  - Defender/EDR configuration
  - Deliverable: proof of blocked events and log flow

- **Week 5: Attack simulation setup**
  - Kali build and network validation
  - Recon and basic exploitation attempt
  - Deliverable: controlled malicious activity visible in logs

- **Week 6: Detection and correlation**
  - Splunk single instance
  - Ingest Windows logs
  - Queries that identify the simulated attack
  - Deliverable: saved searches and screenshots

- **Week 7: Incident report**
  - Timeline, affected assets, detection method, response steps
  - Root cause and recommendations
  - Deliverable: `reports/incident-report.md`

- **Week 8: Polish and release**
  - Clean README and folder structure
  - Final diagram and highlights section
  - Deliverable: final repo ready for sharing

## How to use this repo
- Put screenshots in `assets/screenshots/`
- Save configs and exports in `configs/`
- Save Splunk searches in `splunk/`
- Save packet captures in `wireshark/`
- Keep weekly notes in `checkpoints/`

## Safety and scope
All offensive actions occur only inside this isolated lab. No external targets. No credential reuse from real accounts.

## Credits
Built by Samuel McKenna as part of Operation Exit Velocity.
