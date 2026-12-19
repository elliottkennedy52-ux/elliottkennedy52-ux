### Hi there, I'm Elliott Kennedy
**Information Security Engineer & Enterprise IT Operations Specialist** | Savannah, GA

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/elliott-kennedy-sec/)
[![B.S. Cybersecurity](https://img.shields.io/badge/SNHU-B.S._Cybersecurity-003366?style=flat)](https://www.snhu.edu/)
[![CompTIA Network+](https://img.shields.io/badge/CompTIA-Network+-C8202F?style=flat)](https://www.comptia.org/)
[![CompTIA A+](https://img.shields.io/badge/CompTIA-A+-C8202F?style=flat)](https://www.comptia.org/)
[![CompTIA Security+](https://img.shields.io/badge/CompTIA-Security+%20(In%20Progress)-EAB308?style=flat)](https://www.comptia.org/)

Enterprise IT & Information Security professional with **5+ years** of experience securing cloud identity infrastructure (**Microsoft Entra ID**, **RBAC**, **Intune**), hardening Linux/Windows environments, and automating vulnerability assessments, IaC policy checks, & SIEM detections with **Python** and **KQL**.

---

### Featured Security Engineering Projects

* **[`security-lab-suite`](https://github.com/elliottkennedy52-ux/security-lab-suite)** — Unified Python `tkinter` desktop GUI control plane and `.desktop` launcher wrapping 15 security engineering & auditing CLI tools into a single workflow.
* **[`linux-edr-agent`](https://github.com/elliottkennedy52-ux/linux-edr-agent)** — Zero-dependency Python Linux Endpoint Detection & Response (EDR) and File Integrity Monitoring (FIM) agent detecting reverse shells, privilege escalation, and file tampering with active quarantine containment.
* **[`suricata-nids-lab`](https://github.com/elliottkennedy52-ux/suricata-nids-lab)** — Rootless Python CLI wrapper and custom Suricata IDS ruleset inspecting `.pcap` captures and normalizing `eve.json` alerts with MITRE ATT&CK mappings.
* **[`ioc-enricher`](https://github.com/elliottkennedy52-ux/ioc-enricher)** — Zero-dependency Python CLI tool for SOC analysts and incident responders extracting defanged IoCs (IPs, domains, SHA-256 hashes), enriching against threat intel feeds with subdomain inheritance, and generating SOAR containment playbooks.
* **[`email-auth-phish-auditor`](https://github.com/elliottkennedy52-ux/email-auth-phish-auditor)** — Zero-dependency Python CLI auditor inspecting raw `.eml` emails and `SPF`/`DKIM`/`DMARC` DNS posture for spoofing, dangerous attachments, and phishing URLs.
* **[`sbom-supply-chain-auditor`](https://github.com/elliottkennedy52-ux/sbom-supply-chain-auditor)** — Zero-dependency Python CLI auditor inspecting CycloneDX SBOMs and `requirements.txt` manifests for NTIA metadata gaps, typosquatting, and vulnerable dependencies.
* **[`iac-misconfig-auditor`](https://github.com/elliottkennedy52-ux/iac-misconfig-auditor)** — Zero-dependency Python CLI policy-as-code auditor scanning Terraform (`.tf`) and Kubernetes (`.yaml`) manifests for cloud misconfigurations with CI/CD gate enforcement.
* **[`scap-compliance-auditor`](https://github.comelliottkennedy52-ux/scap-compliance-auditor)** — Zero-dependency Python CLI compliance auditor parsing OpenSCAP XCCDF XML results into CIS Benchmark scores and NIST SP 800-53 remediation plans.
* **[`vuln-triage-engine`](https://github.com/elliottkennedy52-ux/vuln-triage-engine)** — Zero-dependency Python CLI vulnerability management engine correlating Nessus CSV scan exports with CISA KEV, CVSS v3 scores, and asset criticality to assign remediation SLAs.
* **[`entra-rbac-auditor`](https://github.com/elliottkennedy52-ux/entra-rbac-auditor)** — Zero-dependency Python CLI policy-as-code auditor evaluating Microsoft Entra ID & RBAC JSON exports for privilege creep, MFA gaps, stale guests, and Conditional Access drift.
* **[`sentinel-kql-hunting-pack`](https://github.com/elliottkennedy52-ux/sentinel-kql-hunting-pack)** — MITRE ATT&CK-mapped Microsoft Sentinel KQL detection rules covering Entra ID sign-in anomalies, Intune compliance drift, and Linux SSH brute-force correlation.
* **[`splunk-spl-detection-pack`](https://github.com/elliottkennedy52-ux/splunk-spl-detection-pack)** — MITRE ATT&CK-mapped Splunk SPL detection rules, Common Information Model (CIM) `props.conf` / `transforms.conf` onboarding configs, and zero-dependency Python validator CLI.
* **[`web-access-log-auditor`](https://github.com/elliottkennedy52-ux/web-access-log-auditor)** — Zero-dependency Python CLI web access log auditor detecting MITRE ATT&CK `T1595`, `T1110`, and `T1190` patterns.
* **[`ssh-log-auditor`](https://github.com/elliottkennedy52-ux/ssh-log-auditor)** — Python CLI intrusion log analyzer parsing Linux `auth.log`, `secure`, and `journalctl` output to flag brute-force spikes and export SIEM-ready JSON reports.
* **[`dvwa-auto-scanner`](https://github.com/elliottkennedy52-ux/dvwa-auto-scanner)** — Automated Python CLI vulnerability scanner orchestrating `Nmap`, `Nikto`, `SQLMap`, `Trivy`, and `Gitleaks` into repeatable local lab assessments.
* **[`http-header-auditor`](https://github.com/elliottkennedy52-ux/http-header-auditor)** — Zero-dependency Python security header & TLS posture auditor grading HSTS, CSP, X-Frame-Options, and banner leakage.
