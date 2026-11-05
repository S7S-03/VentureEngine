# Personal AI Venture Engine

**Status:** Draft v0.1

## Purpose
The Personal AI Venture Engine is a structured operating workspace designed to discover, investigate, rigorously validate, and evaluate business and software opportunities. Its primary mandate is to separate rigorous opportunity discovery and validation from commercial execution, ensuring no product is built without verifiable demand and evidence-backed rationale.

## Workspace Structure

- `README.md` — Project orientation, directory architecture, current stage, and operational guidelines.
- `AGENTS.md` — Standing directives, guardrails, and behavioral protocols for AI agents.
- `00_CORE/` — Fundamental charters, governance, research standards, and decision policies.
  - `ENGINE_CHARTER.md` — Purpose, geographic focus (Egypt first), principles, and separation of engine vs products.
  - `AUTONOMY_POLICY.md` — Explicit three-tier autonomy permissions (allowed, approval-required, prohibited).
  - `DECISION_FRAMEWORK.md` — Lifecycle stages, allowed decision outcomes, and required evidence-backed decision cards.
  - `RESEARCH_STANDARD.md` — Evidence citation, source classification, and rigor requirements.
  - `FOUNDER_PROFILE.md` — Confirmed founder context, reconfirmation items, and TBD constraints.
- `01_INBOX/` — Intake point for raw concepts, links, user observations, and unvetted opportunities.
- `02_OPPORTUNITIES/` — Evaluated opportunity dossiers organized across lifecycle stages.
- `03_VALIDATION/` — Structured validation experiments, customer interview notes, and signal tests.
- `04_DECISIONS/` — Explicitly logged milestone decision records backed by evidence.
- `05_PLAYBOOKS/` — Reusable operational procedures, research workflows, and templates.
- `06_RUN_LOGS/` — Execution traces, agent task records, and operational audit logs.
- `ARCHIVE/` — Deprecated, rejected, or parked opportunities, logs, and experiments preserved for reference.

## Current Stage
- Stage: Initial Setup / Foundation (Draft v0.1).
- No active autonomous agents, scheduled background jobs, external integrations, or databases are active.
- All research and opportunity evaluation begins strictly on-demand.

## How to Use
1. Review `00_CORE/` documentation to understand operating policies, evidentiary rules, and decision thresholds.
2. **Submitting Opportunities:** New opportunities, concepts, or leads MUST be created as separate standalone files within `01_INBOX/` (e.g., `01_INBOX/IDEA_2026_001.md`).
   - *Note on Directory Hygiene:* README files throughout this workspace serve as operational directory instructions and guidelines only—never use README files as storage for new ideas, notes, or opportunity intake.
3. Conduct on-demand screening and research adhering strictly to `00_CORE/RESEARCH_STANDARD.md`.
4. Formulate explicit decision cards following `00_CORE/DECISION_FRAMEWORK.md` before transitioning any concept into validation or candidate build stages.
