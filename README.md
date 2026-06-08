# InvoiceVault

> A full-stack invoicing and audit management application — built to solve a real-world problem for a small print business.

---

## 🧩 Problem Statement

A small print business was generating invoices manually, with no reliable way to track which invoices had been printed and no backup for unprinted ones. This created audit gaps, lost records, and unnecessary follow-up work.

InvoiceVault was built from scratch to solve this — end to end.

---

## ✅ Features

- **Invoice Generation** — create, manage, and track invoices for print jobs
- **Print Status Tracking** — real-time status of each invoice (printed / pending)
- **Google Drive Auto-Backup** — unprinted invoices are automatically written to Google Drive, ensuring no record is ever lost and audit trail is always intact
- **Google OAuth Authentication** — secure login via Google accounts, no password management overhead
- **Containerized Deployment** — Dockerized for portability and consistent environment across dev and production
- **Self-Hosted** — deployed and running live on Hetzner cloud infrastructure

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | .NET 8 (ASP.NET Core Web API) |
| Frontend | React, Vue.js |
| Authentication | Google OAuth 2.0 |
| Database | SQL Server |
| Storage & Backup | Google Drive API |
| Containerization | Docker |
| Hosting | Hetzner Cloud (self-hosted) |
| Source Control | GitHub |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────┐
│                   Client                    │
│           React / Vue.js Frontend           │
└────────────────────┬────────────────────────┘
                     │ REST API
┌────────────────────▼────────────────────────┐
│             .NET 8 Web API                  │
│   Invoice Management  │  Auth (Google OAuth)│
└──────┬─────────────────────────┬────────────┘
       │                         │
┌──────▼──────┐         ┌────────▼────────────┐
│  SQL Server │         │   Google Drive API  │
│  (invoices, │         │  (auto-backup of    │
│   statuses) │         │  unprinted invoices)│
└─────────────┘         └─────────────────────┘

         Deployed via Docker on Hetzner Cloud
```

---

## 💡 Key Design Decisions

**Why Google Drive for backup?**
Unprinted invoices represent a gap in the audit trail. Rather than relying on users to manually export or save records, the system automatically pushes unprinted invoices to Google Drive on a trigger — making audit verification passive and reliable.

**Why .NET 8 + React + Vue.js?**
The backend leverages .NET 8's performance and minimal API patterns for a clean, maintainable service layer. The frontend uses React for the main application shell and Vue.js for specific interactive components — demonstrating interoperability between frameworks in a real production context.

**Why self-hosted on Hetzner?**
Cost-effective, full control over the environment, and a deliberate choice to demonstrate end-to-end DevOps ownership — from Dockerfile to live deployment — rather than relying on a managed PaaS.

---

## 🚀 Deployment

The application is containerized using Docker and deployed on a Hetzner cloud instance. The private repository contains full CI/CD configuration and Docker Compose setup.

```bash
# Build and run locally
docker-compose up --build
```

---

## 🔒 Note

This repository contains the public-facing documentation for InvoiceVault. The source code is maintained in a private repository. If you're a recruiter or engineer and would like to discuss the implementation, feel free to reach out.

---

## 👤 Author

**Kalaiyappan V** — Technology Lead
[LinkedIn](https://www.linkedin.com/in/kalaiyappanvenkatachalam/) • [Email](mailto:Kalaiyappan.sh@gmail.com)
# InvoiceVault
