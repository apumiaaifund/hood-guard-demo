[![M8ven Score](https://m8ven.ai/badge/mcp/apumiaaifund/hood-guard-demo)](https://m8ven.ai/mcp/apumiaaifund/hood-guard-demo?s=readme)

---
project: hood-guard
category: Vertical B2B SaaS & NFPA 96 Commercial Kitchen Fire Compliance
verified: true
_synthetic: false
preservation: 100.0%
---

# HoodGuard — Deterministic NFPA 96 Kitchen Hood & Fire Compliance Engine

**HoodGuard** is a turnkey vertical SaaS & Go-To-Market kit built for **US Commercial Kitchen Exhaust Cleaners & Fire Inspectors** ($199/month per crew flat-rate pricing model).

## Core Architecture (Zero-Float NFPA 96 Cycle & Deficiency Precision)
* **`app/nfpa_engine.py`**: Deterministic NFPA 96 mandatory cleaning scheduler (90/180/365-day cycles by cooking fuel type) & 28-digit `Decimal` deficiency upsell calculator (eliminates IEEE 754 float drift).
* **`app/main.py`**: Fire Marshal certification status evaluator & automated 21-day advance rebook radar.
* **`db/schema.sql`**: PostgreSQL / Supabase schema for commercial kitchen exhaust hoods & deficiency logs.
* **`docs/FAQ_AND_TROUBLESHOOTING.md`**: Buyer self-help handbook & US NFPA 96 Fire Marshal compliance guide.
* **`tests/`**: Pytest deterministic verification suite.
