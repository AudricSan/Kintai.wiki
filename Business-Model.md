# Business Model

🌐 **English** · [Français](fr/Business-Model) · [日本語](ja/Business-Model)

> Source of truth: [`docs/business-model.md`](https://github.com/AudricSan/Kintai/blob/main/docs/business-model.md) in the repo (also translated to [FR](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/business-model.fr.md)/[JA](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/business-model.ja.md)).

## Monetization Strategy: Open Core, Paid Service

Kintai's entire codebase — core and bundles (Messaging, Daily Reports, and anything added later) — is AGPL-3.0. Nothing in the repository is proprietary or gated behind a paid license: anyone can self-host the full feature set for free. Revenue comes from **operating** Kintai for customers who would rather not, not from withholding features.

### 1. Managed SaaS (main revenue stream)
Same open-source code, run and maintained on the customer's behalf: automated deployment/provisioning (`scripts/provision.php`), managed backups and security updates, SSL/domain management, choice of update channel (Stable/Beta).

### 2. Support & implementation services
Onboarding and data migration from spreadsheets or legacy tools; custom configuration (store rules, payroll deduction settings, translations); priority support contracts for self-hosted Enterprise customers.

### 3. Tiered SaaS pricing
Every tier runs the same open-source code — self-hosted customers can enable any bundle or feature for free from `/admin/bundles`. On the managed SaaS, the tier determines what's activated and supported by default for that tenant, not what exists in the codebase:

| Tier | Price | Key limits |
| --- | --- | --- |
| Community | Free | Self-hosted, core features |
| Pro | XX €/month | Advanced features, backups, standard support |
| Business | XX €/month | Multi-user, SSO, advanced API, priority support |
| Enterprise | Custom quote | Dedicated deployment, SLA, premium support, custom features |

## Competitive Advantage
- **Cost efficiency:** a lightweight PHP stack keeps hosting costs — and prices — low.
- **Hybrid flexibility:** the same customer can start on the managed SaaS and move to self-hosting later, or the reverse, without a rewrite.
- **Freedom of exit:** because the code is AGPL and each tenant has its own database, customers are kept through service quality, not data lock-in.

## Growth Strategy
- **Inbound:** open-source visibility on GitHub, technical content, and the public demo.
- **Direct sales:** targeted outreach to multi-site retail, hospitality, and other shift-based networks looking to move off spreadsheets.
- **Partner ecosystem:** third parties can offer "Kintai implementation" services on top of the same open core.

---
See also: [Product Vision](Product-Vision), [Multi-Tenancy](Multi-Tenancy)
