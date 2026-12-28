<h2 align="center">Gabriel Matozo</h2>

<p align="center">
  Cybersecurity, Fraud Prevention & Risk Management | CSIRT, AppSec, AML/KYC & Python/AWS Engineering
</p>

<p align="center">
  4+ years in financial cybersecurity: 3 years in CSIRT, digital forensics & fraud investigation, now engineering Anti-Fraud, AML, KYC/EDD & COAF systems in Python and AWS at Topaz.
</p>

<p align="center">
  <a href="https://matozo.com.br/">
    <img src="https://img.shields.io/badge/Portfolio-matozo.com.br-21559C?style=flat-square" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/gabrielmatozo/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square" alt="LinkedIn" />
  </a>
  <a href="https://crates.io/crates/gronx">
    <img src="https://img.shields.io/crates/v/gronx?style=flat-square&label=crates.io%20gronx" alt="gronx on crates.io" />
  </a>
  <a href="mailto:gabriel@matozo.com.br">
    <img src="https://img.shields.io/badge/Email-EA4335?style=flat-square" alt="Email" />
  </a>
</p>

---

### About

Cybersecurity & Anti-Fraud specialist with **4+ years in the financial sector** (5+ years in IT), combining **CSIRT, digital forensics, and risk management** with **production Python/AWS engineering** at Topaz.

- **Background (CSIRT & Forensics):** Spent 3 years investigating financial fraud and security incidents (SQL/Kibana log correlation, remote forensic triage, memory dumps, VirusTotal IoCs, BACEN/LGPD controls) and built **MTools**, a Python/Flask automation app still used daily by operations.
- **Current Focus (Anti-Fraud, AML & AppSec):** Build REST APIs and async workers (Python 3.13, FastAPI, Flask) for Anti-Fraud, AML, KYC/EDD, PEP/watchlist screening, and COAF regulatory reporting, operating on AWS (DynamoDB, SQS, S3, Lambda, CloudWatch, Terraform/IAM), Elasticsearch, PostgreSQL, and MongoDB with entity-level RBAC/SSO.
- **Side Venture:** Founder at [Mazotech Sistemas](https://mazotech.com.br), an independent SaaS and automation studio built with FastAPI, Next.js, LangGraph, and shared `mazo-core`/`mazo-ui` packages.

---

### Featured Projects & Case Studies

| Project | Focus | Links |
| :--- | :--- | :--- |
| **IDOR Forensic Pipeline** | Modular Python pipeline over 4.47M HTTP logs with SHA-256 + Ed25519 chain of custody, local Ollama analyst agent, and PDF reporting | [Case Study](https://matozo.com.br/en/projects/forensic-idor-pipeline/) |
| **DFIR Automation** | Containerized FastAPI service (HTTP 202 async worker + SSE) for SIEM/EDR alert enrichment, local LLM triage, Argon2id auth, and DLP scanner | [Case Study](https://matozo.com.br/en/projects/dfir-automation/) |
| **gronx** | 100% safe Rust (`#![forbid(unsafe_code)]`) port of `gron` with linear `O(N)` `--ungron` (1M items in ~354 ms) and adversarial payload limits | [GitHub](https://github.com/GabrielMatozo/gronx) · [crates.io](https://crates.io/crates/gronx) · [Rustyard](https://rustyard.store/apps/gronx/) · [Case Study](https://matozo.com.br/en/projects/gronx/) |
| **MTools: Anti-Fraud Ops** | Daily-use Python/Flask desktop binary (PyInstaller) with Fernet + OS keyring encryption and 100% coverage across 2,150+ tests | [Case Study](https://matozo.com.br/en/projects/mtools-ops-automation/) |
| **Mazotech Shared Core** | Independent SaaS studio powered by `mazo-core`/`mazo-ui`, FastAPI/Next.js services, Pix integrations, and Pytest/Behave TDD/BDD gates | [mazotech.com.br](https://mazotech.com.br) · [Case Study](https://matozo.com.br/en/projects/mazo-whatsapp-saas/) |
| **Planning Poker** | Real-time estimation app (React, TypeScript, Firebase RTDB) with server-enforced vote privacy rules and 4-layer test suite | [Live App](https://planning-poker-deck.web.app) · [Case Study](https://matozo.com.br/en/projects/planning-poker/) |

---

### Technical Stack

| Area | Stack & Practices |
| :--- | :--- |
| **Security & Compliance** | `CSIRT` `Financial Anti-Fraud` `AML / KYC / EDD` `COAF Reporting` `Risk Management (BACEN/LGPD)` `AppSec` `RBAC / SSO` `Digital Forensics` `SHA-256 Custody` |
| **Cloud & Data** | `AWS (DynamoDB, SQS, S3, Lambda, CloudWatch)` `Terraform` `IAM` `Elasticsearch` `PostgreSQL` `MongoDB` `SQL` `Redis & Celery` |
| **Engineering & Quality** | `Python 3.13` `FastAPI` `Flask` `Async Workers` `Clean Architecture` `SOLID` `Rust (CLI)` `Pytest` `Gherkin (BDD)` `Docker` `Linux` `CI/CD` `Grafana` `Kibana` |
