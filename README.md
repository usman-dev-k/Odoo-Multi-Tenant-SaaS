# Odoo Multi-Tenant SaaS Suite (Odoo 18)

A modular suite of Odoo 18 addons for running a database-per-tenant SaaS platform — covering subscription plan management, automated client database provisioning, tenant security hardening, onboarding/training, and custom UI themes.

## Architecture Overview

Each subscriber receives an isolated PostgreSQL database provisioned on demand from a central management instance. Subscription lifecycle, add-on quotas, and plan modules are synchronized from the master instance down to client databases.

```
┌──────────────────────────────────────────────────────────┐
│                 Master / Management Instance              │
│   saas_admin · saas_plans · saas_management · provisioning│
└──────────────────────────┬───────────────────────────────┘
                           │ DB Provisioning & Sync
           ┌───────────────┴───────────────┐
           ▼                               ▼
┌─────────────────────┐         ┌─────────────────────┐
│   Tenant DB #1      │         │   Tenant DB #2      │
│   saas_client       │         │   saas_client       │
│   (locked technical │         │   (locked technical │
│    routes & limits) │         │    routes & limits) │
└─────────────────────┘         └─────────────────────┘
```

## Module Breakdown

| Module | Role |
| :--- | :--- |
| `saas_admin` | Master administration utilities and platform-level configuration. |
| `saas_plans` | Subscription plans, module bundles, user/storage limits, and add-on definitions. |
| `saas_management` | Subscription lifecycle management (active, grace period, auto-renewal, suspension). |
| `saas_provisioning` | Automated tenant database creation and bulk module installation per plan and add-ons. |
| `saas_client` | Tenant-side guardrails: neutralizes `?debug=1` and applies silent `ir.http` redirects on restricted paths (`/odoo/system-parameters`, `/odoo/apps`, `/odoo/website`, `/odoo/menus`) while keeping normal business Settings usable. |
| `saas_training` | Context-aware in-app onboarding and user training resources. |
| `epg_pos_theme` | Customized Point of Sale interface theme. |
| `custom_title` | White-label browser tab title and branding overrides. |

## Related Integration

- **[Redsys & Bizum Payment Gateway for Odoo](https://github.com/usman-dev-k/redsys)** — Handles initial checkout tokenization and server-to-server Merchant Initiated Transactions (MIT) for automated subscription renewals.

## Installation

1. Add the repository path to your Odoo `addons_path` in `odoo.conf`.
2. Restart the Odoo service and enable Developer Mode on the master instance.
3. Run **Update Apps List** and install `saas_management` (dependencies are pulled automatically).
4. Install `saas_client` on tenant template databases.

## Author

**Muhammad Usman Khalid** — Odoo ERP Developer  
[muhammadusmankhalid.me](https://muhammadusmankhalid.me) · [LinkedIn](https://www.linkedin.com/in/usman-khalid-bhatti/)
