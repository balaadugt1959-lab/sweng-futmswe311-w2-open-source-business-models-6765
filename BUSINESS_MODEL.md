# Business Model: `futminna-campus-transit-oss`

## Context & Market Reality
Deploying campus shuttle tracking across Nigerian federal, state, and private universities involves tight institutional budgets, FX-sensitive cloud bills, intermittent mobile connectivity, and multi-stakeholder transport unions/operators. Community trust is essential because student developers and researchers often audit and extend public-interest campus tools.

## Monetization Strategies Evaluated

| Dimension | Open-Core Model | Managed SaaS (Hosted + SLA) |
| :--- | :--- | :--- |
| **What is Free/OSS** | Core GPS ingestion API, map client, basic route ETA | Same OSS core; reference deployment scripts remain public |
| **What is Paid** | Fleet SSO, audit logs, multi-campus HA clustering, union dispatch analytics | Turnkey hosting (multi-region/local edge), uptime SLA, onboarding, SMS/USSD fallbacks, training |
| **Primary Buyers** | Universities with internal IT/DevOps teams; transport cooperatives | Institutions lacking DevOps staff; outsourced campus mobility operators |
| **FX & Billing Fit** | Lower recurring cloud spend; one-time/annual Naira licensing | Predictable Naira retainers (with usage caps to absorb data/SMS spikes) |
| **IP Protection** | Strong protection on proprietary enterprise modules (keep boundaries clean) | Code stays open; moat is operations, reliability, integrations, and support |
| **Community Trust** | Risk of friction if features feel "paywalled" after launch | High trust if self-hosting stays genuinely viable and documented |

## Recommended Strategy: Hybrid Managed SaaS with a Clean Open-Core Boundary
1. **Keep the core genuinely usable self-hosted** (under an OSI-approved license) so student chapters and CS departments can learn, contribute, and run pilot instances.
2. **Monetize operations and institutional add-ons** via tiered Managed SaaS contracts for universities and transport unions—bundling hardware/SIM management, WhatsApp/SMS fallback alerts for low-data students, and SLA support.
3. **Optional Sponsorship / Grants:** Pair institutional contracts with TETFund/innovation grants or local telco/mobility sponsorships for hardware beacons without compromising data neutrality.

## Guardrails for IP & Community Trust
- **Publish a clear feature matrix** before accepting external PRs so contributors know what lands in `main` vs. commercial add-ons.
- **Avoid "bait-and-switch" relicensing** of existing community contributions; require explicit CLA/DCO clarity if any dual-licensing is ever contemplated.
- **Protect transit & PII data:** Separate telemetry schemas from student/driver identity records, and keep campus maps/GTFS-like route data open for research.
