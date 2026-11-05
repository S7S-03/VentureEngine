# Opportunity Archive Dossier: OPP-002

**Candidate Name:** Micro-Business ETA E-Invoice / E-Receipt Bridge Utility
**Canonical ID:** OPP-002
**Legacy ID:** OPP-02
**Status:** ARCHIVED
**Archive Reason:** Founder-directed archival decision.
**Reactivation Rule:** An archived opportunity cannot be reconsidered or reintroduced without explicit written founder authorization. Such authorization should identify the materially new evidence or changed market conditions justifying reconsideration.
**Sector:** Legal & Tax Compliance in Egypt
**Original Intake Date:** 2026-11-04
**Original Intake Path:** `01_INBOX/OPP_02_ETA_EINVOICE_BRIDGE.md`
**Source Report:** `01_INBOX/DISCOVERY_RUN_001.md`

---

## 1. Problem Statement
Under Egyptian Tax Authority (ETA) Unified Tax Procedures Law 206/2020 and Law 6/2025, micro-businesses and professional studios must issue e-invoices and e-receipts to maintain legal standing. Enterprise ERP systems (Odoo, SAP) cost EGP 25,000–60,000+, while the official ETA web portal is slow, times out, and requires tedious line-by-line manual entry and USB cryptographic token signing.

## 2. Customer & Buyer Profile
- **Target Customer:** Small Egyptian B2B consulting firms, creative agencies, clinics, and professional sole proprietors under EGP 20M annual revenue.
- **Economic Buyer:** Business owner, managing partner, or retained external accountant.

## 3. Supporting Evidence & Citations
- Egyptian Tax Authority (ETA Official Node 1344 & 696): Compliance with e-invoicing is legally mandatory; failure to issue e-invoices is categorized as tax evasion under Article 35 of Law 206/2020.
- CNN Arabic (2022): Professional syndicates protested the excessive cost of certified ERP software and staffing required to comply with e-invoicing.

## 4. Current Workarounds & Competitive Landscape
- **Workarounds:** Manual entry on the ETA portal (15–30 minutes per invoice); paying external accountants EGP 1,000–3,000/month to manually input invoices.
- **Competitors:** Enterprise ERP integrators (charging EGP 20k–50k+ setup); cloud portals like Invoicera and Dafater.
- **Competitor Limitations:** High upfront cost and lack of lightweight offline desktop utilities that directly drive local USB HSM tokens.

## 5. Willingness to Pay & Economics
High willingness to pay driven by regulatory mandate. Small businesses already pay thousands of EGP annually to accountants strictly to stay compliant.

## 6. Founder Fit & Feasibility
- **Technical:** Moderate to High. C#/.NET has native support for Windows Certificate Store and PKCS#11 token drivers, with standard REST API JSON communication with ETA servers.
- **Budget ($0):** Challenging. Testing against the ETA Pre-Production sandbox requires an active registered Egyptian tax ID and physical USB e-Token.

## 7. Critical Unknowns & Counter-Arguments
- **Sandbox Access Barrier:** A student cannot access the developer sandbox without a registered commercial entity.
- **Legal Liability:** High legal risk if an invoice fails to submit on time, resulting in tax penalties for the client.

## 8. Cheapest Zero-Dollar Validation Test
Interview 5 independent certified accountants (محاسبين قانونيين) in Cairo handling small B2B portfolios. Assess whether they would purchase a desktop batch-signing bridge for their clients at EGP 2,500 one-off.
