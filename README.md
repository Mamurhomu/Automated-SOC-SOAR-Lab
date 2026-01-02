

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

## 📊 Deployment Matrix

| Component        | Port | Purpose |
|------------------|------|---------|
| TheHive          | 9000 | Incident Response UI |
| Cortex           | 9002 | Automation Engine |
| Elasticsearch    | 9200 | Search & Metadata |
| Cassandra        | 9042 | Case Storage |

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
git clone https://github.com/yourusername/automated-soc-soar-lab.git
cd automated-soc-soar-lab

# 3. Configure environment variables
cp .env.example .env
nano .env

# 4. Start the SOC stack
docker-compose up -d

# 5. Verify services
docker-compose ps
````

---

## ⚙️ Configuration

### 1. Environment Variables

Generate secure secrets:

```bash
openssl rand -base64 32
```

Populate `.env` with:

* API keys
* Secrets
* Slack webhook URL

---

### 2. Cortex Configuration

1. Access Cortex: `http://localhost:9002`
2. Complete initial setup
3. Navigate to **Organization → API Keys**
4. Generate a new API key
5. Save the key for TheHive integration

---

### 3. TheHive Configuration

1. Access TheHive: `http://localhost:9000`
2. Login:

   * **User:** `admin@thehive.local`
   * **Password:** `secret`
3. **Change the admin password immediately**
4. Navigate to **Admin → Connectors**
5. Add Cortex connector:

   * Name: `cortex-local`
   * URL: `http://cortex:9001`
   * API Key: *(from Cortex)*

---

### 4. Slack Integration

1. Create a Slack App
2. Enable Incoming Webhooks
3. Copy webhook URL
4. Update `.env`:

   ```env
   SLACK_WEBHOOK_URL=https://hooks.slack.com/services/XXX/YYY/ZZZ
   ```
5. Test responder with a sample alert

---

## 🧪 Verified Workflows (Proof of Concept)

✅ VirusTotal analyzer enriches observables in TheHive
✅ AbuseIPDB reputation checks execute successfully
✅ Slack responder auto-creates case-specific channels
✅ Cortex workers spawn and terminate dynamically
✅ Full pipeline: Observable → Analysis → Notification

---

## 🐛 Troubleshooting Log

| Issue                    | Resolution                                                  |
| ------------------------ | ----------------------------------------------------------- |
| Worker cannot be run     | Fixed Docker socket permissions and volume mappings         |
| JSONDecodeError (char 0) | Ensured `/tmp/cortex-jobs` was shared across all containers |
| Authentication failures  | Regenerated API keys and revalidated connectors             |
| Cassandra startup delay  | Added health checks and service dependencies                |

---

## 📈 Monitoring & Maintenance

### Operational Commands

```bash
# View logs
docker-compose logs -f

# Monitor resource usage
docker stats

# Service status
docker-compose ps
```

---

### Backup & Updates

```bash
# Backup data
./scripts/backup.sh

# Update images
docker-compose pull
docker-compose up -d
```

---

## 🔐 Security Considerations

* All services run in an isolated Docker network
* Secrets stored using environment variables
* Role-based access control in TheHive
* Internal service-to-service communication only

> ⚠️ **Docker Socket Warning**
> Mounting `/var/run/docker.sock` grants elevated privileges.
> In production, Cortex workers should be isolated on a dedicated host or hardened execution environment.

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────┐
│           External Access               │
│           (Port 80/443)                 │
└───────────────┬─────────────────────────┘
                │
        ┌───────▼───────┐
        │    Nginx      │
        │ Reverse Proxy │
        └───┬───────┬───┘
            │       │
    ┌───────▼──┐ ┌──▼───────┐
    │  TheHive │ │  Cortex  │
    │  :9000   │ │  :9002   │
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
```

---

## 👨‍💻 Role Alignment

This project aligns with responsibilities commonly found in:

* SOC Analyst (Tier 2)
* Security Automation / SOAR Engineer
* Detection & Response Engineer
* Blue Team / Incident Response Engineer

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to your branch
5. Open a Pull Request

---

## 📝 License

MIT License – see [LICENSE](LICENSE)

---

## 🙏 Acknowledgments

* TheHive Project & StrangeBee
* Cortex development team
* Elasticsearch & Cassandra communities

---

## ⚠️ Important Notes

This lab was built to demonstrate **SOAR automation, SOC engineering, and real-world troubleshooting**.

For production deployments:

1. Enable TLS/SSL
2. Implement DR and backup strategies
3. Add monitoring and alerting
4. Conduct regular security audits

---

**Last Updated:** January 2026
**Tested With:** Docker 20.10+, Docker Compose 2.0+
**Project Status:** Production-Ready Lab Environment

