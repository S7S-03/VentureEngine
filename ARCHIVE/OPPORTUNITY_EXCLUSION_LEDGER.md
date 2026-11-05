# Opportunity Exclusion Ledger

**Status:** Active
**Last Updated:** 2026-11-05
**Workspace:** `C:\Users\S7S\VentureEngine`
**Authority:** [`00_CORE/ENGINE_CHARTER.md`](../00_CORE/ENGINE_CHARTER.md) & [`00_CORE/DECISION_FRAMEWORK.md`](../00_CORE/DECISION_FRAMEWORK.md)

---

## Purpose
This ledger serves as the authoritative, permanent record of archived business and software opportunities investigated by the Personal AI Venture Engine.

All opportunities recorded in this ledger have status **ARCHIVED** and must be excluded from current intake buffers and automated discovery runs.

---

## Standing Exclusion Rule

> **CRITICAL DIRECTIVE:**
> Automated agents, research pipelines, and discovery workflows must inspect this ledger prior to conducting market discovery.
>
> **No opportunity listed in this ledger may be automatically reintroduced, revived, recommended, or recycled as a new candidate in `01_INBOX/` or `02_OPPORTUNITIES/`.**
>
> An archived opportunity cannot be reconsidered or reintroduced without explicit written founder authorization. Such authorization should identify the materially new evidence or changed market conditions justifying reconsideration.

---

## Reconciled Opportunity Registry

| Canonical ID | Legacy ID | Opportunity Name | Sector / Domain | Source Report | Original Intake Path | Current Dossier Path | Archive Status | Archive Reason |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`OPP-001`** | `OPP-01` | E-Commerce COD Settlement Reconciliation & RTO Utility | E-Commerce Logistics (Egypt) | [`01_INBOX/DISCOVERY_RUN_001.md`](../01_INBOX/DISCOVERY_RUN_001.md) | `01_INBOX/OPP_01_ECOMMERCE_COD_RECONCILIATION.md` | [`ARCHIVE/OPPORTUNITIES/OPP-001_ECOMMERCE_COD_RECONCILIATION.md`](OPPORTUNITIES/OPP-001_ECOMMERCE_COD_RECONCILIATION.md) | `ARCHIVED` | Founder-directed archival decision. |
| **`OPP-002`** | `OPP-02` | Micro-Business ETA E-Invoice / E-Receipt Bridge Utility | Legal & Tax Compliance (Egypt) | [`01_INBOX/DISCOVERY_RUN_001.md`](../01_INBOX/DISCOVERY_RUN_001.md) | `01_INBOX/OPP_02_ETA_EINVOICE_BRIDGE.md` | [`ARCHIVE/OPPORTUNITIES/OPP-002_ETA_EINVOICE_BRIDGE.md`](OPPORTUNITIES/OPP-002_ETA_EINVOICE_BRIDGE.md) | `ARCHIVED` | Founder-directed archival decision. |
| **`OPP-004`** | `OPP-04` | Interior Fit-Out & Finishing Dynamic BOQ Quotation Tool | Residential Construction / Interior Decor (Egypt) | [`01_INBOX/DISCOVERY_RUN_001.md`](../01_INBOX/DISCOVERY_RUN_001.md) | `01_INBOX/OPP_04_INTERIOR_FINISHING_BOQ.md` | [`ARCHIVE/OPPORTUNITIES/OPP-004_INTERIOR_FINISHING_BOQ.md`](OPPORTUNITIES/OPP-004_INTERIOR_FINISHING_BOQ.md) | `ARCHIVED` | Founder-directed archival decision. |

*Note on Canonical Numbering:* `OPP-004` retains its canonical index to maintain historical traceability with Discovery Run #001 records. There is no fictional `OPP-003` created or renumbered.

---

## Archived Candidate Dossier Locations

Archived dossiers are stored in cold storage under `ARCHIVE/OPPORTUNITIES/`:
- [`OPP-001_ECOMMERCE_COD_RECONCILIATION.md`](OPPORTUNITIES/OPP-001_ECOMMERCE_COD_RECONCILIATION.md)
- [`OPP-002_ETA_EINVOICE_BRIDGE.md`](OPPORTUNITIES/OPP-002_ETA_EINVOICE_BRIDGE.md)
- [`OPP-004_INTERIOR_FINISHING_BOQ.md`](OPPORTUNITIES/OPP-004_INTERIOR_FINISHING_BOQ.md)
