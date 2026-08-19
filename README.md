# Networkwalks Cybersecurity Internship — Batch B082
## Week 2 — Phase 1 (Reconnaissance) & Phase 2 (Network Scanning)

![Internship](https://img.shields.io/badge/Internship-Networkwalks_Academy-blue) ![Batch](https://img.shields.io/badge/Batch-B082-brightgreen) ![Domain](https://img.shields.io/badge/Domain-Cybersecurity_%26_Ethical_Hacking-red) ![Status](https://img.shields.io/badge/Status-Week_2_In_Progress-orange)

---

## 👤 About Me

| Field | Details |
|---|---|
| **Name** | Manivel R |
| **College** | University College of Engineering, BIT Campus, Anna University |
| **Degree** | B.E. Computer Science Engineering (AI & ML) |
| **GitHub** | [@manivel-cyber-ai](https://github.com/manivel-cyber-ai) |
| **Portfolio** | [manivel-cyber-ai.github.io](https://manivel-cyber-ai.github.io) |

---

**Authorized target:** networkwalks.com + tester's own local network
**Authorization:** [`LOA.pdf`](./LOA.pdf) — Ref. NW-LOA-B082-017, valid 17–24 Aug 2026

> All activity in this repository was performed strictly within the scope defined in the signed Letter
> of Authorization: passive/light OSINT against `networkwalks.com`, and a host-discovery scan of the
> tester's own local network. No exploitation, brute-forcing, or access of client data was performed.

---

## 📄 Full Report

**[`W2_Report_Manivel_R.docx`](./W2_Report_Manivel_R.docx)** — the complete deliverable, including:
- Liability disclaimer & scope
- Tools used
- Phase 1: theHarvester footprinting methodology & findings
- Phase 2: Zenmap network scanning methodology & findings
- Risk analysis / impact table
- Recommendations
- Conclusion
- Evidence (screenshots)
- Appendix A: full raw theHarvester output

A lighter markdown version is also included: [`Week2_Phase1-2_Report.md`](./Week2_Phase1-2_Report.md)

---

## 🗂️ Repository Contents

| File | Description |
|---|---|
| [`W2_Report_Manivel_R.docx`](./W2_Report_Manivel_R.docx) | Final Word report (official template) |
| [`Week2_Phase1-2_Report.md`](./Week2_Phase1-2_Report.md) | Markdown version of the report |
| [`LOA.pdf`](./LOA.pdf) | Signed Letter of Authorization (NW-LOA-B082-017) |
| [`run1_baidu.txt`](./run1_baidu.txt) | theHarvester — Baidu source, networkwalks.com |
| [`run2_all.txt`](./run2_all.txt) | theHarvester — aggregated `all` sources, networkwalks.com (primary findings) |
| [`run3_crtsh.txt`](./run3_crtsh.txt) | theHarvester — crt.sh source, networkwalks.com |
| [`run4_dnsdumpster.txt`](./run4_dnsdumpster.txt) | theHarvester — DNSDumpster source, networkwalks.com |
| [`run5_duckduckgo.txt`](./run5_duckduckgo.txt) | theHarvester — DuckDuckGo source, networkwalks.com |
| [`harvester1.png`](./harvester1.png) | theHarvester Baidu run, microsoft.com (tool validation) |
| [`harvester2.png`](./harvester2.png) | theHarvester `all` run, microsoft.com (tool validation) |
| [`harvester3.png`](./harvester3.png) | theHarvester `all` run, networkwalks.com |
| [`harvester4.png`](./harvester4.png) | theHarvester Baidu run, networkwalks.com |
| [`zenmap-results.png`](./zenmap-results.png) | Zenmap ping scan output (IPs/MACs masked) |
| [`zenmap-topology.png`](./zenmap-topology.png) | Zenmap network topology export (IPs/MACs masked) |

---

## 🔧 Tools Used

- **Kali Linux** & **Windows** — testing environments
- **theHarvester v4.10.1** — passive OSINT aggregation (subdomains, IPs, ASNs, emails)
- **Zenmap (Nmap GUI)** — local subnet host discovery
- **Windows CMD (`ipconfig`)** — local IP/subnet identification

---

## 🔍 Summary of Findings

**Phase 1 — Footprinting (theHarvester → networkwalks.com):**
- 3 ASNs identified (AS13335 / Cloudflare, AS31898, AS46606)
- 2 public IPs: `172.67.xxx.xxx`, `192.232.xxx.xxx` (masked — Cloudflare / hosting provider range, full addresses in report)
- 1 public contact email: `info@networkwalks.com`
- 23 subdomain/host records (cpanel, webmail, autodiscover, mail, ftp, etc.)

**Phase 2 — Scanning (Zenmap → own LAN, `10.133.xxx.0/24`):**
- 256 addresses scanned, 4 hosts up
- MAC addresses resolved for 3 of 4 hosts (masked in all evidence/report)

Full risk analysis and recommendations are in the [report](./W2_Report_Manivel_R.docx).

---

## ⚠️ Disclaimer

These activities were performed only on systems/devices with secured written permission, or on
devices owned by the tester. All materials are for education and internship purposes only.

---

## 👤 Author

**Manivel R**
Cybersecurity Intern, Batch B082 — Networkwalks Academy
GitHub: [manivel-cyber-ai](https://github.com/manivel-cyber-ai)
Portfolio: [manivel-cyber-ai.github.io](https://manivel-cyber-ai.github.io)
