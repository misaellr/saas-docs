# Liferay SaaS Environments

> **IMPORTANT — Model Standardized**
> Liferay standardized the SaaS environment topology in **the first week of September 2025**: a dedicated **preprod** location is now part of every SaaS project's default flow (**dev/uat → preprod → prod**). This reduces blast radius for upgrades and hotfixes and enables safer validation before production.

## Overview

Liferay SaaS projects include distinct environments to separate day-to-day configuration from user acceptance testing and live traffic. Liferay operates the platform (DXP runtime, database, search, file storage, web tier, backups, security patching). Customers configure sites and deploy **client extensions (CX)** through a workspace, using the Cloud Console to manage CX environments.

## Environment Types (Current Model)

### Dev (Non-Production)

Use **dev** for in-progress configuration and developer validation. Dev mirrors your target production version and configuration where possible. Promote changes to **uat** for stakeholder testing.

### UAT (User Acceptance Testing)

Use **uat** to validate features, content, and client extensions with business stakeholders. UAT is the gate before **preprod** and **prod**.

### Preprod (Prod-Like Validation, New in 2025)

**Preprod** is a separate non-production location used to validate quarterly upgrades and hotfixes against prod-like data before production rollout. Benefits include: greater stability, pre-deployment testing, and the ability to restore/validate backups between projects.

### Prod (Production)

**Prod** serves live traffic for end users. Liferay schedules quarterly upgrades and approved hotfixes to prod **after** successful preprod validation and customer approval.

### Trial Workspaces

Trial subscriptions use a streamlined dev/uat/prod setup hosted in Liferay's trial cluster and follow the same "promote after validation" principle.

## What Liferay Manages vs What You Manage

| Area | Liferay (Managed) | You (Customer) |
|---|---|---|
| Platform services | DXP runtime, DB, search, cache, web tier, backups, security patching, uptime | — |
| Environments | Creation, scaling, quarterly upgrades, hotfix rollouts, preprod gating | Review/approve upgrade windows; validate in UAT/preprod |
| Customizations | — | **Client extensions** build/deploy; site configuration and content |
| Console scope (SaaS) | Visibility and audit; infra knobs are not exposed | Manage/deploy **client extensions** in extension environments |

## Deploying and Promoting Client Extensions (SaaS)

1. **Build** your client extensions in your workspace (`../gradlew clean build`).
2. **Deploy** artifacts to the target SaaS environment using the cloud tooling.
3. **Validate** in **UAT** (and **preprod** during platform updates).
4. **Promote** to **prod** after sign-off during the scheduled window.

> **Tip:** Environment-scoped configs in a Liferay workspace follow the `configs/common`, `configs/dev`, `configs/uat`, `configs/prod` pattern; changes in an environment folder only apply when deploying to that environment.

## Upgrades and Hotfixes (How Liferay Uses Preprod)

- Platform **upgrades/hotfixes** are rolled out to **preprod first**.
- Liferay requests your team to **test and approve** changes in preprod (also in UAT/dev if needed).
- After approval, Liferay schedules the **prod** rollout and performs additional pre-checks.

> **Note:** The target upgrade cadence is **two DXP updates per year** (Q2 and Q4 windows), with preprod verification ahead of prod.

## Data Protection and Backups

Liferay performs regular backups for SaaS environments. Published objectives: **RPO 8 hours**, **RTO 5 hours** with default storage (targets may vary with extra storage volume). Cross-region DR is available as an add-on with different RPO/RTO targets.

## Limitations and References

- Some platform-level features and administrative actions differ in SaaS vs self-hosted/PaaS; check the **Liferay SaaS Compatibility Matrix** when planning integrations.
- The Cloud Console's SaaS functionality focuses on **client extensions**; broader operational controls apply to PaaS, not SaaS.

---

## What Changed (History and Rationale)

### The Change (Effective Date)

- **Effective:** **First week of September 2025**
- **What changed:** Liferay standardized a separate **preprod** location in the default SaaS topology and aligned the rollout/approval flow to **dev/uat → preprod → prod** for upgrades and hotfixes.

### Before (Legacy Model)

Many SaaS customers had **non-prod and prod on the same underlying environment**, without a dedicated preprod. Issues in **UAT** (e.g., template errors) could impact **prod**; restoring a single virtual instance was difficult.

### Now (Standard Model)

**Preprod** is required for all SaaS customers; updates/hotfixes are **tested in preprod** before prod. Benefits: greater stability, safer testing, and backup restoration/validation between projects.

### Why the Change

- **Blast-radius reduction:** Prevents UAT misconfigurations from affecting live traffic.
- **Safer releases:** Preprod enables prod-like verification before promotion.
- **Operational clarity:** Consistent approval and communication flow across customers.

---

## FAQ (Selected)

**Do SaaS customers have direct visibility into the underlying cluster setup?**
No. SaaS is intentionally a **black box** operationally; customers should understand which **dev/uat/preprod/prod** instances exist for them and how to access them, but do not need details like Kubernetes namespaces.

**How are hotfixes handled now?**
Support requests permission to deploy to **preprod (uat & dev)**; after customer validation, Liferay schedules the **prod** deployment. SRE runs pre-checks in internal environments before each stage.
