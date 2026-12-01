# Elastic Security Operations Centre — Home Lab

> **Detection Engineering · EDR · Incident Response · Behavioural Analytics**

**Platform:** Elastic Stack 8.15.3 &nbsp;|&nbsp; **Deployment:** Docker Compose on Ubuntu 24 &nbsp;|&nbsp; **Endpoint:** Kali Linux (VirtualBox)

📄 [Read the full write-up on Medium](https://lnkd.in/dCCWnvpg)

---

## Overview

Construction of a production-grade Security Operations Centre from the ground up — fully self-hosted, covering the complete detection-to-response lifecycle across two build phases. Every component was engineered, debugged, and validated hands-on; no guided lab, no managed service.

| Phase | Focus |
|-------|-------|
| **Phase 1** | Detection Engineering, Threat Intelligence & Automation |
| **Phase 2** | EDR, Incident Response, Behavioural Analytics & Live Forensics |

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   Ubuntu 24 Host (192.168.0.93)         │
│                                                         │
│  ┌────────────────┐  ┌──────────┐  ┌────────────────┐  │
│  │ Elasticsearch  │  │  Kibana  │  │  Fleet Server  │  │
│  │  :9210         │  │  :5602   │  │  :8220         │  │
│  └────────────────┘  └──────────┘  └────────────────┘  │
│          Docker Compose · cluster: siem-lab-cluster      │
└─────────────────────────────────────────────────────────┘
                            │
                    Fleet Agent (8.15.3)
                            │
              ┌─────────────────────────────┐
              │   Kali Linux Endpoint       │
              │   eth0: NAT (10.0.2.15)     │
              │   eth1: Host-Only           │
              │        (192.168.56.101)     │
              │                             │
              │   • Elastic Defend (EDR)    │
              │   • Auditd (11 rules)       │
              │   • Osquery                 │
              │   • rsyslog → auth.log      │
              └─────────────────────────────┘
```

### Component Reference

| Component | Detail |
|-----------|--------|
| Elasticsearch | Port 9210 · 3 GB memory limit · cluster: siem-lab-cluster |
| Kibana | Port 5602 · trial licence (ML, Entity Analytics, advanced alerting) |
| Fleet Server | Port 8220 · manages all endpoint agents |
| Elastic Agent | 8.15.3 on Kali Linux · Fleet policy: kali linux |
| Elastic Defend | Complete EDR — session data & terminal output capture enabled |
| OS | Ubuntu 24 host · Kali Linux endpoint (VirtualBox) |

### Key Engineering Decisions

- TLS encryption across all services with Docker health checks bypassing internal verification
- Dual network adapters on Kali (NAT + Host-Only) for stable agent-to-Fleet connectivity
- rsyslog installed on Kali to generate `/var/log/auth.log` for System integration ingestion
- Auditd installed with 11 custom audit rules, managed via Fleet's Auditd Manager integration

---

## Repository Structure

```
elastic-siem-lab/
├── README.md
├── docker-compose.yml          # Full Elastic stack (ES + Kibana + Fleet)
├── .env.example                # Environment variable template (never commit .env)
├── detection-rules/            # Exported rules as NDJSON from Kibana
│   ├── query-rules.ndjson
│   ├── threshold-rules.ndjson
│   ├── eql-rules.ndjson
│   ├── new-terms-rules.ndjson
│   └── indicator-match-rules.ndjson
├── auditd/                     # Custom auditd rule files
│   └── custom-audit.rules
├── osquery/                    # Saved queries for incident response
│   └── saved-queries.json
├── dashboards/                 # SOC dashboard export (JSON)
│   └── soc-overview-dashboard.ndjson
├── attack-simulations/         # TTP notes and simulation commands
│   ├── T1053.003-crontab-persistence.md
│   ├── T1003.008-shadow-access.md
│   ├── T1074.001-data-staging.md
│   ├── T1036.003-binary-masquerade.md
│   └── T1078+T1548-ssh-privesc.md
└── docs/
    └── architecture.md         # Detailed network and component diagram
```

---

## Phase 1 — Detection Engineering

All six Elastic rule types were built, tuned, and validated against live attack simulations — the same coverage required for the **Elastic Certified Analyst** examination.

| Rule Type | Rule Built | MITRE Technique | What It Detects |
|-----------|-----------|-----------------|-----------------|
| KQL Query | Suspicious process execution | T1059 | Shell commands from unusual parent processes |
| Threshold | Brute-force login detection | T1110 | Multiple failed SSH logins within a time window |
| EQL Sequence | SSH Login → Privilege Escalation | T1078 + T1548 | SSH session followed immediately by sudo execution |
| New Terms | Backdoor user detection | T1136 | First-ever appearance of a new username in auth logs |
| ML Anomaly | Unusual login hour | T1078 | Statistical deviation from baseline login behaviour |
| Indicator Match | Threat intel correlation | T1566 | IPs/domains matching 125,391+ live threat intel IOCs |

**EQL Sequence Rule — Highlight:**
Detection of a two-step post-exploitation chain: SSH login followed within a defined timeframe by a sudo escalation on the same host (T1078 + T1548). This rule drove the end-to-end Jira + Slack automation pipeline.

---

## Threat Intelligence Integration

Live threat intelligence ingested from three AbuseCH feeds directly into Elasticsearch, enabling real-time indicator matching against endpoint and network telemetry.

| Feed | Type | Coverage |
|------|------|----------|
| URLhaus | Malicious URLs | Part of 125,391+ total IOCs |
| MalwareBazaar | Malware hashes | File hash matching |
| ThreatFox | Multi-type IOCs | IPs, domains, hashes |

The Indicator Match rule cross-references every inbound network event against this IOC corpus automatically — replicating what commercial threat intelligence platforms do in enterprise environments.

---

## Automation — Jira, Slack & Case Management

Fully automated incident response pipeline: detection fires → Slack delivers a structured real-time notification → Jira auto-creates a ticket in the SCRUM backlog → Kibana Case opens with MITRE ATT&CK mapping. Zero manual steps between alert and tracked ticket.

- **Slack connector** — webhook to `#siem-alerts`; Mustache-templated messages include rule name, alert severity, host, timestamp, and MITRE technique
- **Jira connector** — connects to Atlassian Cloud; auto-creates tickets in SCRUM backlog with structured alert metadata on every rule trigger
- **Trigger** — EQL Sequence rule (SSH Login → sudo escalation); action frequency set to per-alert
- **Kibana Case Management** — formal cases with MITRE ATT&CK technique tagging, alert attachment, and analyst notes

---

## SOC Dashboard — 'SOC Overview — SIEM Lab'

Five-panel custom dashboard providing full visibility across the detection pipeline.

| Panel | What It Shows |
|-------|---------------|
| Alert Trend Over Time | Alert volume histogram per 3-hour window across all active detection rules |
| Top Triggered Rules | Ranked detection rules by alert volume |
| Alerts by Severity | Severity distribution (84.62% High, 15.38% Critical) |
| Top Source IPs and Users | Most active sources across the alert set |
| MITRE ATT&CK Coverage | Technique tags mapped to fired alerts — coverage gap analysis |
| Crontab Entries | Osquery forensic data surfaced live from the endpoint |

---

## Phase 2 — EDR & Incident Response

Elastic Defend deployed in Complete EDR mode — not telemetry collection only, but active response capability executed from within Kibana.

### Elastic Defend — Capabilities Exercised

- Session data and terminal output capture enabled — every command on the endpoint recorded
- Behavioural detections fired on attack simulations: crontab persistence (T1053.003), shadow file access (T1003.008), data staging (T1074.001), system binary masquerading (T1036.003)
- Kibana Analyzer used to trace the full attack chain: process tree with file evidence reconstructed

### Response Console — Live Actions Executed

| Action | What Was Done |
|--------|---------------|
| `processes` | All running processes on the endpoint listed remotely |
| `execute` | Commands run on the endpoint from Kibana without terminal access |
| `get-file` | Files retrieved from the endpoint for forensic analysis |
| `isolate` | Host isolated from the network mid-investigation |
| `release` | Host released after investigation clearance |

Full Response Actions History audited post-investigation.

---

## Entity Analytics & ML Anomaly Detection

Entity Risk Engine enabled with automatic scoring based on cumulative alert volume.

**Entity Risk Scores:**
- Host: **Critical** — 98.95 normalised score
- Primary user: **Critical** — 98.94 normalised score
- Secondary users scored High and Moderate based on alert contribution

**ML Anomaly Detection — 3 Jobs Operated:**

| Job | What It Detects |
|-----|-----------------|
| `auth_rare_user` | First-seen username in authentication logs |
| `auth_high_count_logon_fails` | Statistically abnormal login failure rate |
| `auth_rare_hour_for_a_user` | Login at an unusual hour vs. that user's established baseline |

`auth_rare_hour_for_a_user` fired a confirmed real anomaly — ML flagged it autonomously with no rule authored.

---

## Live Endpoint Forensics — Osquery

Osquery integrated via Fleet for live endpoint interrogation during active investigations — without opening a terminal or deploying a separate tool.

- Incident-response Osquery pack assigned to the endpoint via Fleet
- Three custom saved queries built for recurring forensic use
- Live queries executed: running processes, active network connections, cron jobs
- Detection rule built on Osquery data: `Suspicious User Crontab Entry Detected` — MITRE T1053.003
- Osquery forensic data surfaced directly inside the SOC dashboard — no context switch required

---

## Attack Simulations

Full attacker-and-defender cycle run against the live environment to validate every detection.

| Technique | MITRE ID | Simulation |
|-----------|----------|------------|
| Crontab persistence | T1053.003 | Persistence entry written; Elastic Defend and Osquery both detected |
| /etc/shadow access | T1003.008 | Credential dumping attempted; behavioural rule fired |
| Data staging | T1074.001 | Files staged to /tmp; detection confirmed |
| Binary masquerading | T1036.003 | `/bin/bash` copied to `/tmp/.hidden_bash` |
| SSH → Privilege Escalation | T1078 + T1548 | EQL Sequence rule fired; Jira + Slack pipeline triggered |
| SSH Brute Force | T1110 | Threshold rule fired after repeated failed logins |

---

## Skills Demonstrated

| Domain | Detail |
|--------|--------|
| Detection Engineering | All 6 Elastic rule types designed, tuned, and validated against live attacks |
| EQL | Multi-step sequence detection across correlated events |
| SIEM Administration | Elasticsearch cluster management, Fleet policy management, data stream troubleshooting |
| EDR Operations | Elastic Defend deployment, behavioural rule tuning, Kibana Response Console, host isolation |
| Incident Response | Full IR lifecycle: detection → triage → investigation → containment → evidence collection → case closure |
| Threat Intelligence | Live IOC ingestion, indicator matching, AbuseCH feed management (125,391+ indicators) |
| Behavioural Analytics | ML anomaly jobs, Entity Risk Engine, risk scoring, anomaly investigation |
| Live Forensics | Osquery pack management, custom saved queries, forensic data in SIEM dashboard |
| SOC Automation | Jira and Slack connector pipelines, Mustache templating, per-alert action workflows |
| MITRE ATT&CK | Techniques mapped across rules, cases, and dashboard panels |
| Linux & Infrastructure | Docker Compose, networking, rsyslog, Auditd, TLS troubleshooting |

---

## Setup

### Prerequisites

- Docker & Docker Compose
- 8 GB RAM minimum (Elasticsearch takes 3 GB)
- VirtualBox (for Kali endpoint)

### Quick Start

```bash
git clone https://github.com/<your-username>/elastic-siem-lab.git
cd elastic-siem-lab
cp .env.example .env
# Edit .env with your credentials
docker compose up -d
```

Access Kibana at `http://<host-ip>:5602`

> **Note:** All credentials, webhook URLs, and API tokens must be placed in `.env` — never committed to the repo. See `.env.example` for the required variables.

---

## Certification

**Elastic Certified Analyst** — examination preparation ongoing.

Full documentation published on Medium: [https://lnkd.in/dCCWnvpg](https://lnkd.in/dCCWnvpg)

---

## License

This project is for educational purposes. Detection rules, dashboard exports, and configuration files are freely reusable. Threat intelligence data sourced from AbuseCH remains subject to their respective terms.
