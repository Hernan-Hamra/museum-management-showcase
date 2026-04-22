# Museum Management System

**Full-stack desktop application for the digital management of a public museum's collection in Buenos Aires.**

Designed and built end-to-end to migrate historical collections from legacy Access databases to MySQL, improving cataloging, security, and provenance traceability of cultural heritage assets.

---

## Problem

A public museum in Buenos Aires had decades of artwork and artifact records scattered across multiple legacy Microsoft Access databases. The institution faced:

- **No unified catalog**: different periods of the collection lived in disconnected `.mdb` files.
- **No traceability**: loans, restorations, and provenance changes were recorded manually.
- **No role separation**: all staff used shared credentials, no audit log.
- **No backup strategy**: a single corrupted Access file meant lost data.
- **Access was a blocker** for modern needs: remote consultation, API integrations, modern security.

## Solution

A desktop application built with Django + MySQL that:

- **Migrates** all legacy Access data (structured via `access_structure.json`) into a normalized MySQL schema.
- **Centralizes** all collection items, metadata, photos, provenance, and conservation history.
- **Adds role-based access control** — curators, conservators, administrative staff each with different permissions.
- **Tracks full history** — every edit is logged with user + timestamp + before/after state.
- **Backs up automatically** via scheduled MySQL dumps + off-site storage.
- **Runs as a Windows desktop app** so staff don't depend on browsers or internet connectivity.

## Architecture

```
┌──────────────────────────────────────┐
│    Desktop App (Python / Django)     │
│   UI layer  ·  Business logic        │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│          MySQL database              │
│   Normalized schema · Audit tables   │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│   Migration layer                    │
│   Access (.mdb) → MySQL converter    │
│   Structure mapping via JSON         │
└──────────────────────────────────────┘
```

## Stack

**Language** · Python
**Framework** · Django
**Database** · MySQL (production), SQLite (dev/testing)
**Legacy source** · Microsoft Access (`.mdb` files)
**Packaging** · Windows desktop executable

## Key technical decisions

1. **Django for a desktop app.** Unusual choice — Django is typically web. Picked it to reuse the ORM, admin panel, and authentication framework instead of building from scratch. Ship faster, standard patterns for future handover.

2. **JSON-driven migration.** `access_structure.json` captures the Access schema so the migrator is data-driven, not hardcoded. New tables can be added to the migration without changing Python.

3. **MySQL over PostgreSQL.** Simpler for the institution's IT team to maintain long-term, more tooling familiarity in the public-sector ecosystem, same relational guarantees for this use case.

4. **Full audit trail by default.** Every write operation is logged. Makes the system compliant with public-sector transparency requirements and allows rollback of erroneous edits.

5. **Desktop-first, not web-first.** The institution's reality: spotty internet, shared workstations, non-technical staff. Desktop app reduces friction.

## Results

- **Thousands of historical records** migrated from legacy Access to MySQL without data loss.
- **Cataloging time reduced** (new item registration in minutes vs. previously manual spreadsheet workflow).
- **Audit log active**: every edit traceable to user + date.
- **Backup automated**: zero data loss risk from file corruption.

---

## Source code

Private repository by client confidentiality agreement. The institution retains access to the production codebase.
Architecture walkthrough, data model, and curated code samples **available on request** for serious technical evaluations.

## Contact

hamrahernan@gmail.com · [LinkedIn](https://www.linkedin.com/in/hernan-hamra)
