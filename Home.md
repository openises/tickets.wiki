# TicketsCAD — Free Open Source Computer Aided Dispatch

**The only free, full-featured CAD system for organizations that need it most but can afford it least.**

---

## Quick Start with Docker (Recommended)

```bash
curl -LO https://raw.githubusercontent.com/openises/tickets/main/docker-compose.yml
docker compose up -d
# Open http://localhost:8080 — Login: admin / admin
```

See the full **[Docker Deployment Guide](Docker-Deployment)** for Windows and Linux instructions.

---

## Downloads & Links

- **[Latest Release](https://github.com/openises/tickets/releases)** — GitHub releases
- **[SourceForge Downloads](https://sourceforge.net/projects/openises/files/)** — Mirror
- **[Google Group](https://groups.google.com/g/open-source-cad/)** — Community discussion and support
- **[Project Roadmap](https://github.com/orgs/openises/projects/1)**

## Video Demos

- [WCARES Tickets CAD Demo](https://www.youtube.com/watch?v=QDuh9ssvF_k)
- [NC GIS Conference - Tickets CAD](https://www.youtube.com/watch?v=cuMw9KSRVso)

---

## Documentation

### Installation
- **[Docker Deployment](Docker-Deployment)** — Deploy with Docker in 2 minutes
- **[Install on Windows with XAMPP](Installing-Tickets-CAD-on-Windows--w-XAMPP)**
- **[Install on Windows WSL / Ubuntu](Install-Tickets-CAD-on-Windows-WSL-running-under-Ubuntu-OS)**
- **[Install on CentOS 7](Installing-latest-Tickets-CAD-on-CentOS-7)**
- **[Upgrade Guide](Upgrade-Guide)** — Upgrading from any previous version

### Administration
- **[Configuration Guide](Configuration-Guide)** — System settings, incident types, users, organizations
- **[Security Guide](Security-Guide)** — Passwords, 2FA, SSL/TLS, access levels
- **[Backup & Recovery](Backup-and-Recovery)** — Database backups and disaster recovery
- **[Map Configuration](Map-Configuration)** — Tile sources, proxy mode, offline maps

### User Guides
- **[Dispatcher Quick Start](Dispatcher-Quick-Start)** — Creating incidents, assigning units, keyboard shortcuts
- **[Mobile Interface](Mobile-Interface)** — Using TicketsCAD on phones and tablets

### Developer
- **[Contributing](Contributing)** — How to contribute, coding standards, PR guidelines
- **[PHP Compatibility](PHP-Compatibility)** — Supported PHP 7.0 through 8.4+
- **[Database Compatibility](Database-Compatibility)** — MySQL 5.7+ and MariaDB 10.3+

---

## System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| PHP | 7.4 | 8.2+ |
| MySQL / MariaDB | 5.7 / 10.3 | 8.0+ / 10.11+ |
| Web Server | Apache 2.4 | Apache 2.4 or nginx |
| Docker | 20.10+ | Latest |
| Browser | Any modern browser | Chrome, Firefox, Edge |
| RAM | 512 MB | 1 GB+ |
| Disk | 500 MB | 2 GB+ |

---

## Who Uses TicketsCAD?

Volunteer Fire Departments | ARES/RACES | CERT Teams | Search & Rescue | Small EMS | Event Medical | Campus Security | Training Programs

---

*Founded by Arnie Shore (2005). Maintained by Eric Osterberg (N0NKI) and contributors. Licensed under GPL v2.*
