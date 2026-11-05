# Decision Framework

**Status:** Draft v0.1

## 1. Lifecycle Stages
Every idea or venture prospect moves through strictly defined lifecycle stages:

1. **INBOX:** Unvetted intake, raw observations, ideas, links, or complaints.
2. **SCREENING:** Quick preliminary plausibility, founder fit, and surface feasibility check.
3. **RESEARCH:** In-depth secondary research, market landscape, alternative solutions, and regulatory analysis.
4. **NEEDS_VALIDATION:** Qualified thesis requiring empirical external testing and customer discovery.
5. **VALIDATION:** Active experimentation, user interviews, demand tests, and willingness-to-pay verification.
6. **BUILD_CANDIDATE:** Fully validated opportunity with documented customer demand ready for product scoping.
7. **REJECTED:** Discarded opportunities failing feasibility, economics, or validation gates.
8. **ARCHIVED:** Stalled, out-of-scope, or parked concepts preserved for historical record.

## 2. Permitted Decision Outcomes
Milestone decisions must use exactly one of the following canonical outcomes:
- `CONTINUE_RESEARCH` — Further secondary research is justified before designing tests.
- `VALIDATE` — Transition to active empirical validation and customer contact experiments.
- `BUILD` — Evidence criteria satisfied; authorize scoped product development.
- `PIVOT` — Fundamental assumption invalidated, but adjacent problem space warrants re-investigation.
- `REJECT` — Concept is fundamentally flawed, economically unviable, or unfitted to resources.
- `ARCHIVE` — Deprioritize or park without active work.
- `INSUFFICIENT_EVIDENCE` — Evidence presented does not meet standard; decision blocked until rectified.

## 3. Evidence Requirements for Stage Transitions
Transitions between critical lifecycle stages must meet explicit, qualitative evidentiary bars. Arbitrary numerical scores, weighted scoring sheets, and forced consensus are strictly forbidden.

### A. RESEARCH -> NEEDS_VALIDATION
To graduate from secondary desk research to the `NEEDS_VALIDATION` stage, the opportunity dossier must satisfy all of the following:
- **Documented Problem Pain:** Cited secondary evidence that the problem recurs frequently and carries meaningful cost, operational friction, or regulatory risk for an identifiable target customer group.
- **Competitive Landscape Mapping:** Clear identification of existing direct and indirect alternatives, including manual workarounds (e.g., spreadsheets, paper logs, WhatsApp).
- **Explicit Falsifiable Hypotheses:** A clear list of unproven core assumptions regarding customer behavior, workflow integration, and willingness to switch.
- **Cheapest Test Design:** A concrete, low-cost experiment plan proposed for empirical validation without writing product code.

### B. VALIDATION -> BUILD_CANDIDATE
To graduate from active validation to `BUILD_CANDIDATE`, empirical external testing must produce:
- **Direct Customer Signal:** Documented qualitative interviews or structured interactions with actual prospective users confirming the problem severity matches assumptions.
- **Willingness-to-Pay (WTP) Signal:** Verifiable proof of economic demand categorized into explicit tiers. All Medium or Strong WTP signals must relate directly to our proposed solution, its actual scope, and a sufficiently clear price point or budget threshold:
  - **Strong Signals:** Actual upfront deposit or payment, paid pilot agreement, verified purchase order, or contractually binding budget commitment specifically for our solution.
  - **Medium Signals:** Serious documented Letter of Intent (LOI) or formally approved procurement budget subject to explicit delivery conditions. (Note: A non-binding LOI must NOT automatically count as a strong signal; researchers must rigorously evaluate buyer signing authority, solution specificity, stated price, commercial conditions, and enforceability).
  - **Weak Signals:** Verbal willingness to pay, general positive feedback, complimentary interest, or uncommitted hypothetical price acceptance surveys.
  - **Category Budget Evidence (Distinct Classification):** Evidence that prospective customers currently pay for an existing competitor, tool, or manual workaround proves category budget availability and existing expenditure, but does NOT alone prove willingness to pay for our specific proposed product.
  - *Disqualification Rule:* **Weak signals alone (and Category Budget Evidence alone) must NOT qualify an opportunity for `BUILD_CANDIDATE`.** At least one verified Medium or Strong WTP signal specific to our proposed product is strictly required.
  - *Model Flexibility:* Pre-orders are not universally required for every business model (e.g., enterprise procurement, complex B2B, or usage-based architectures may utilize binding LOIs or paid pilots instead).
- **Unit Economic Plausibility:** A grounded, defensible customer acquisition strategy showing viable customer acquisition costs relative to estimated lifetime value, without speculative assumptions.
- **Technical & Operational Feasibility:** Confirmation that the minimum viable solution can be delivered within the founder's actual skillset, budget, and time constraints.

### C. BUILD_CANDIDATE -> BUILD
To transition from `BUILD_CANDIDATE` to active product engineering (`BUILD`):
- **Founder Authorization Required:** The Founder possesses sole and final decision authority and must explicitly and personally authorize the `BUILD` outcome in writing. Agents or automated processes cannot authorize a build.
- **Complete Decision Card:** Full audit of all 11 required Decision Card sections with zero unaddressed contradictory evidence or unhedged high-severity risks.
- **Scoped MVP Specification:** Clear definition of the minimum functional scope required to deliver customer value and fulfill pre-commitments, with no scope creep.

## 4. Mandatory Decision Card Requirements
Every stage transition or formal evaluation decision must be documented as an explicit Decision Card containing all of the following sections:
- **Target Problem & Customer:** Precise articulation of who suffers from the problem and how severely.
- **Existing Alternatives:** Current workarounds, competing vendors, manual processes, and substitute solutions.
- **Supporting Evidence:** Primary data, verified citations, customer signals supporting the thesis.
- **Contradictory Evidence:** Disconfirming data, failed competitors, negative signals, or skepticism.
- **Explicit Assumptions:** Critical unproven beliefs that must hold true for the business to succeed.
- **Willingness-to-Pay Evidence:** Specific proof of economic budget, paid alternatives, or pre-commitments.
- **Customer Acquisition Channel:** Credible, viable pathways to reach target customers cost-effectively.
- **Feasibility & Execution:** Technical, operational, legal, and regulatory requirements given actual resources.
- **Key Risks:** Operational, market, legal, and financial vulnerabilities.
- **Cheapest Next Experiment:** The lowest-cost, fastest empirical test to invalidate or validate the core hypothesis.
- **Explicit Reasoning:** Transparent rationale explaining why the outcome was selected based strictly on evidence.

## 5. Anti-Patterns & Prohibitions
- No arbitrary numeric scores, weighted priority matrices, or simulated certainty.
- No forced model consensus: analytical tensions and conflicting conclusions must remain visible.
