# Business Model

🌐 **English** · [Français](fr/Modele-economique) · [日本語](ja/ビジネスモデル)

## Open core, paid service

Kintai's entire codebase — the Core and every bundle — is **AGPL-3.0**, and nothing in the repository is proprietary. Revenue comes from three things: **licenses** that raise the limits of the free plan, **operating** Kintai for customers who would rather not, and **support and implementation services**.

### 1. The free plan and licenses

Self-hosting is free. Without a license an instance runs on the **free plan**: **1 active store, 15 active employees and 4 active bundles** at a time. The limits are enforced locally, with no network call.

A **license** raises those limits. It is sold in **tiers** — *Starter*, *Pro* and *Business*. A tier is a set of numbers for three dimensions:

| Dimension | What it caps |
|---|---|
| `max_stores` | active stores |
| `max_employees` | active employees |
| `max_bundles` | bundles active at the same time |

A dimension a license does not mention is **unlimited**. The numbers are copied onto the license when it is issued, so changing a tier later never alters licenses already sold. The Owner enters the key in **Settings › License**, which shows the plan, the expiry date and the current use of each limit ([Bundles](Bundles#plan-and-license)).

Tier names and prices are managed in the **License Manager** (the separate licensing project that serves Kintai); they are not fixed in the code, so this page gives no figure. Check the purchase page for current offers.

### 2. Automatic sales

The License Manager sells licenses by itself: the customer pays through **Stripe Checkout** and receives the key by e-mail. A tier can be a **one-time** purchase or a **subscription**; a renewal extends the license and a **full refund revokes it**. Only paid tiers with a price can be bought.

### 3. Managed SaaS

The same open-source code, run and maintained on the customer's behalf: automated provisioning (`scripts/provision.php`), managed backups and security updates, SSL and domain management, a choice of update channel. See [Multi-Tenancy](Multi-Tenancy).

### 4. Support and implementation services

Onboarding and data migration from spreadsheets or legacy tools; custom configuration (store rules, payroll deductions, translations); priority support for self-hosted customers.

## Competitive advantage

- **Cost efficiency:** a lightweight PHP stack keeps hosting costs — and prices — low.
- **Hybrid flexibility:** a customer can start on the managed SaaS and move to self-hosting later, or the reverse, without a rewrite.
- **Freedom of exit:** the code is AGPL and each customer has their own database, so customers stay for the quality of service, not because their data is locked in.

## Growth strategy

- **Inbound:** open-source visibility on GitHub, technical content, a public demo.
- **Direct sales:** outreach to multi-site retail, hospitality and other shift-based networks leaving spreadsheets.
- **Partner ecosystem:** third parties can offer "Kintai implementation" services on top of the same open core.

---
See also: [Product Vision](Product-Vision), [Bundles](Bundles), [Multi-Tenancy](Multi-Tenancy)
