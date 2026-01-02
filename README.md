# 🛡️ Automated SOC/SOAR Lab: TheHive 5 & Cortex Integration

A production-ready Security Operations Center (SOC) and SOAR lab featuring automated threat intelligence enrichment and real-time Slack alerting.

---

## 🎯 What This Project Demonstrates

This project was built to showcase **real-world SOC engineering and SOAR automation**, not just tool usage.

- End-to-end SOC alert lifecycle (observable → analysis → response)
- SOAR automation using Cortex analyzers and responders
- Containerized security tooling in Docker environments
- Real-world troubleshooting of distributed systems
- Secure API-based integrations (TheHive ↔ Cortex ↔ Slack)
- Production-aware documentation, monitoring, and maintenance practices

---

## 🏗️ The Engineering Challenge (What I Solved)

Unlike basic “out-of-the-box” setups, this lab required solving **common but critical integration problems** encountered in real SOC environments.

### Key Challenges Solved

- **Docker-in-Docker Execution**  
  Engineered Cortex to communicate with the host Docker daemon by mounting  
  `/var/run/docker.sock`, enabling dynamic execution of ephemeral analyzer containers.

- **Shared Volume Handshaking**  
  Resolved persistent `JSONDecodeError (char 0)` failures by implementing a shared job
  directory (`/tmp/cortex-jobs`) with explicit permissions (`chmod 777`), allowing
  Cortex and its analyzer workers to exchange JSON artifacts reliably.

> These issues frequently appear in production deployments but are rarely covered in tutorials.

---

## 🛠️ The Stack

- **TheHive 5.2.7** – Incident response and case management
- **Cortex (Latest)** – Automation engine for analyzers and responders
- **Elasticsearch 7.17.21** – Indexing and fast search
- **Cassandra 3.11** – Distributed NoSQL case database
- **Analyzers**
  - VirusTotal
  - AbuseIPDB
- **Responders**
  - Slack (automated incident channel creation)

---

## 🔌 SOC / SOAR Integration Flow

1. **Ingest**  
   A suspicious IP, domain, or URL is added to **TheHive** as an observable.

2. **Analyze**  
   **Cortex** triggers an analyzer worker container (e.g., VirusTotal).

3. **Respond**  
   If a malicious verdict is returned, a **Slack responder** automatically:
   - Creates a case-specific Slack channel
   - Notifies the SOC team with enriched intelligence

---

## 📊 Deployment Matrix (Actual Host Ports)

Your current docker-compose port mappings are:

| Component        | Host Port | Container Port | Purpose |
|------------------|----------:|---------------:|---------|
| TheHive          | 9003      | 9000           | Incident Response UI |
| Cortex           | 9002      | 9001           | Automation Engine |
| Elasticsearch    | 9201      | 9200           | Search & Metadata |
| Cassandra        | internal  | 9042           | Case DB (Docker network only) |

---

## 🚀 Quick Start

### Prerequisites

- Docker 20.10+
- Docker Compose 2.0+
- Minimum 8GB RAM
- 50GB free disk space
- Linux / Unix-based host

---

### Installation

```bash
# 1. Prepare shared job directory for Cortex workers
sudo mkdir -p /tmp/cortex-jobs
sudo chmod 777 /tmp/cortex-jobs

# 2. Clone the repository
git clone https://github.com/Mamurhomu/Automated-SOC-SOAR-Lab.git
cd Automated-SOC-SOAR-Lab

# 3. Configure environment variables
cp .env.example .env
nano .env

# 4. Start the SOC stack
docker-compose up -d

# 5. Verify services
docker-compose ps


⚙️ Configuration
1. Environment Variables

Generate secure secrets:

openssl rand -base64 32


Populate .env with:

API keys

Secrets

Slack webhook URL

2. Cortex Configuration

Access Cortex: http://localhost:9002

Complete initial setup

Navigate to Organization → API Keys

Generate a new API key

Save the key for TheHive integration

3. TheHive Configuration

Access TheHive: http://localhost:9003

Login:

User: admin@thehive.local

Password: secret

Change the admin password immediately

Navigate to Admin → Connectors

Add Cortex connector:

Name: cortex-local

URL: http://cortex:9001

API Key: (from Cortex)

4. Slack Integration

Create a Slack App

Enable Incoming Webhooks

Copy webhook URL

Update .env:

SLACK_WEBHOOK_URL=https://hooks.slack.com/services/XXX/YYY/ZZZ


Test responder with a sample alert

🩺 Health Check

This repo includes a health check script that validates:

Running containers

Host-exposed service ports

Cassandra cluster health (internal Docker network)

Run:

./scripts/healthcheck.sh

📸 Screenshots (Evidence)

Add your images using a /screenshots/ folder (recommended).
If your screenshots are in the repo root, adjust the paths below.

TheHive Case & Observable
screenshots-thehive-case-observable.png

Cortex Analyzer Result
screenshots-cortex-analyzer-result.png

Slack Automated Alert
screenshots-slack-auto-alert.png

Docker Worker Containers
screenshots-docker-workers.png

Health Check Output
screenshots-healthcheck-output.png

🐛 Troubleshooting Log
Issue	Resolution
Worker cannot be run	Fixed Docker socket permissions and volume mappings
JSONDecodeError (char 0)	Ensured /tmp/cortex-jobs was shared across all containers
Authentication failures	Regenerated API keys and revalidated connectors
Cassandra startup delay	Added health checks and service dependencies
🔐 Security Considerations

All services run in an isolated Docker network

Secrets stored using environment variables

Role-based access control in TheHive

Internal service-to-service communication only

⚠️ Docker Socket Warning
Mounting /var/run/docker.sock grants elevated privileges.
In production, isolate Cortex workers on a dedicated host or hardened execution environment.

🏗️ Architecture Overview
┌─────────────────────────────────────────┐
│           External Access               │
│        Browser (HTTPS) / Analyst        │
└───────────────┬─────────────────────────┘
                │
        ┌───────▼───────┐
        │    Nginx      │
        │ Reverse Proxy │
        └───┬───────┬───┘
            │       │
    ┌───────▼──┐ ┌──▼───────┐
    │  TheHive │ │  Cortex  │
    │  :9000   │ │  :9001   │
    └──────┬───┘ └──────────┘
           │
    ┌──────▼─────────────────┐
    │     Elasticsearch      │
    │         :9200          │
    └───────────────────────┘
           │
    ┌──────▼──────┐
    │  Cassandra  │
    │    :9042    │
    └─────────────┘

👨‍💻 Role Alignment

This project aligns with responsibilities commonly found in:

SOC Analyst (Tier 2)

Security Automation / SOAR Engineer

Detection & Response Engineer

Blue Team / Incident Response Engineer

📝 License

MIT License – see LICENSE

Last Updated: January 2026
Tested With: Docker 20.10+, Docker Compose 2.0+
Project Status: Production-Ready Lab Environment