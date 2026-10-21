# Multi-Tenancy

🌐 **English** · [Français](fr/Multi-Tenancy) · [日本語](ja/Multi-Tenancy)

> Source of truth: [`docs/multi-tenancy.md`](https://github.com/AudricSan/Kintai/blob/main/docs/multi-tenancy.md) in the repo (also translated to [FR](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/multi-tenancy.fr.md)/[JA](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/multi-tenancy.ja.md)).

## Principles
Kintai's multi-tenancy is built on **Physical Isolation**. Security and data portability are prioritized over the density of shared infrastructure.

## The "Tenant" Definition
A **Tenant** is an **Owner** (an individual or a company).
- One Tenant = One Application Instance.
- One Tenant = One Database.
- One Tenant = Multiple Stores.

## Deployment Model
The Kintai SaaS acts as an orchestrator that automates the deployment of these single-tenant instances.

### Shared Database Server (Optional)
While each tenant has logical database isolation, tenants may share a physical database server (e.g. a large MySQL cluster) where each tenant has their own schema/database name.

### Physical Instance Isolation
Each tenant runs as its own dedicated application instance, so resource usage and security vulnerabilities are contained within a single instance.

## Lifecycle Management
- **Provisioning:** automated setup of DB, `.env`, and initial admin user — see [Installation](Installation).
- **Updates:** managed via the orchestrator; tenants can opt into Stable or Beta channels — see [Backups and Updates](Backups-and-Updates).
- **Backups:** every tenant database is backed up independently, allowing granular restoration.

## Cross-Store Logic
Since one Owner manages all their stores within a single database, multi-store operations are simple:
- **Global User Management:** a user belongs to the Tenant and is assigned roles per Store — see [Managing Employees](Managing-Employees).
- **Centralized Reporting:** comparing labor costs or sales across stores is a native SQL query within the tenant's DB.
- **Staff Sharing:** employees can easily be scheduled across multiple stores owned by the same tenant.

## Freedom of Exit
This model is the foundation of Kintai's data portability:
- To migrate to self-hosting, the tenant just needs their database dump and the Kintai source code.
- No "extraction" script is needed to separate their data from other users.

---
See also: [Database Strategy](Database-Strategy), [Security Overview](Security-Overview)
