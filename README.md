# Daniel

**Python backend developer with a Linux operations background** · Cali, Colombia

I build APIs and the servers they run on. Years of operating a large Unix fleet taught me to ship services that are easy to deploy, watch and recover: health checks, centralized logs, backups that have actually been restored, and tests that pass before anything goes out.

## Project experience

**Data governance platform** · backend developer, 2026
Python backend for a data governance and BI product. Ingestion from ERP and CRM sources with rate-limit and retry handling, sample-based profiling of large tables, quality rules that need a second person to approve them, run lineage exposed through the API, and permission checks that keep each company's data isolated. Wrote the API test suite for the lineage work and ran a full backup restore drill to confirm no data was lost.

**Server inventory and availability dashboard** · Unix operations, 2023 – 2026
Internal tool for a team supporting 5,000+ Linux and Unix servers (RHEL, Oracle Linux, AIX, Solaris). It syncs the inventory from Ansible Tower and joins it with availability metrics for the shift report. FastAPI, Streamlit, Docker Compose. Day to day: incidents, patching, troubleshooting and Ansible and Python automation for that fleet.

**Order management app for a healthcare distributor** · maintenance, 2023 – 2026
Laravel + Vue application covering requests, sales, repairs, technical workflow and dispatch. Built the quality module and cut the main report's search from several seconds to milliseconds by reworking the query and adding indexes, checked against the previous results.

**Invoice and receivables portal** · 2026
Admins upload and send invoices; clients check their account through a passwordless login. Scanned invoices are read with OCR (Tesseract).

**Modular CRM** · 2026
Replacement for a legacy CRM: accounts, contracts, billing, inventory, tickets and quotes with PDF output, plus a migration path for the old data. FastAPI, PostgreSQL, React and a job worker.

**Monitoring and NOC tooling** · 2019 – 2023
Alert bots, dashboards and reports in Python around Checkmk and Telegram, used to monitor about 100 business clients across on-prem and cloud (AWS, Azure).

## Products I run

- **[DAKKAM](https://dakkam.com)**: personal and household finance SaaS. Accounts, shared expenses, budgets, receipts, an AI assistant and chat bots. Django + DRF services over Redis Streams, React + TypeScript, Traefik.
- **[DATIEN](https://datien.com.co)**: storefront and back office for my 3D printing business, with sales, invoicing, costing and payments. FastAPI, Vue, MongoDB.
- **Online store base**: reusable store for small shops. FastAPI + PostgreSQL core, Astro storefront with Vue islands, and ports and adapters for POS, payments, shipping and messaging.
- **NotiTeam**: multi-tenant app for teams (FastAPI + React) with members, a shared fund, events, polls and reminders over WhatsApp and email.
- **Self-hosted stack**: the servers behind all of the above. Docker, reverse proxy with automatic TLS, Prometheus, Grafana and Loki with alerting, and encrypted backups with tested restores.
- **AI-assisted dev workflow**: a skill for coding agents (Claude Code, Codex, opencode) that enforces research, a written plan, explicit approval, implementation, independent review and release, with tests run locally.

Most of this lives in private repositories. Happy to walk through any of it in a call.

## Stack

Python (FastAPI, Django + DRF, Flask, SQLAlchemy, pandas, pytest) · PostgreSQL, MySQL, MongoDB, Redis, DuckDB · React, Vue, Astro, TypeScript · Laravel · Docker, Traefik, Nginx · Ansible, Bash · Prometheus, Grafana, Loki · AWS, Azure, Oracle Cloud

## Certifications & education

Systems Engineering, UNAD (in progress) · Data Networks Technology, SENA · MisiónTIC 2022 software development diploma (800 h) · Oracle Cloud Infrastructure Foundations Associate · AWS Certified Cloud Practitioner

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-dssu-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/dssu)
[![Email](https://img.shields.io/badge/Email-hello%40serverdies.com-D14836?logo=gmail&logoColor=white)](mailto:hello@serverdies.com)

Open to **remote backend (Python: FastAPI or Django) and platform/SRE roles**. Spanish native · English B1.
