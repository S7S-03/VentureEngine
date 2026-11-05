# Benchmark Case Studies: AI Research & Venture Building

**Status:** Draft v0.1 — Research Compiled, Founder Review Pending  
**Workspace:** `C:\Users\S7S\VentureEngine`  
**Last Updated:** 2026-11-04  

---

## 1. Executive Summary & Purpose

This document compiles research on six benchmark cases across multi-agent research architectures, AI-native venture studio operations, practitioner early-stage customer discovery methods, and peer-reviewed qualitative academic literature on venture creation.

In accordance with `00_CORE/RESEARCH_STANDARD.md`, this review maintains strict epistemic hygiene:
- Primary evidence is separated into verifiable facts, analytical inferences, hypotheses, and unknowns.
- Vendor self-reported metrics and single-case demonstrations are explicitly labeled as self-reported and distinguished from independently audited or peer-reviewed research.
- Practitioner advice (e.g., YC, Antler) is treated as qualitative industry experience, not peer-reviewed scientific proof.
- Each case outlines concrete operational mechanisms, limitations, failure modes, applicable lessons, and explicit anti-patterns ("What NOT to Copy").

---

## 2. Case Study 1: Cadenza (Devs Core)

### 2.1 Purpose & Problem Addressed
- **Core Problem:** Desk market research is labor-intensive (searching, cross-referencing dozens of tabs, manual synthesis). Single-prompt LLMs generate fluent but hallucinated market sizes, fabricated statistics, and unverified citations.
- **Operational Risks:** Vulnerability to indirect prompt injection from untrusted web pages (OWASP LLM Top 10 #1); late-stage directional drift where human review occurs only after a full brief is generated.

### 2.2 What Was Built
- A multi-agent market research pipeline built by Devs Core (internal tool developed by one AI engineer over nine days, June 23 to July 1, 2026; company claims 50+ internal research runs for business development).
- Converts a single research question into a structured, cited research brief with verified claims.

### 2.3 Workflow & Agent Roles
1. **Planner Agent:** Deconstructs the primary question into three targeted sub-questions and articulates its planning rationale.
2. **Parallel Researchers (x3):** Execute parallel web searches (Tavily Search / Firecrawl), retrieve raw content, and pass it through a pre-model prompt-injection screening filter.
3. **Analyst Agent:** Synthesizes the extracted text across sources and proposes a strategic briefing outline and direction.
4. **Human Checkpoint (Pause-and-Wait):** The system persists state (Redis/PostgreSQL) and halts. A human operator reviews the proposed direction and either approves it or provides plain-language steering notes.
5. **Writer Agent:** Drafts the narrative brief exclusively from approved source excerpts, adhering strictly to the human's direction with inline citations.
6. **Critic Agent:** Conducts automated line-by-line claim verification against raw source texts. If a claim lacks direct textual support, it rejects the draft back to the Writer with specific critique.

### 2.4 Human Responsibilities
- Mandated human-in-the-loop review at the midpoint checkpoint prior to narrative writing.
- Steers analytical direction, corrects scope misinterpretations, and provides final sign-off.

### 2.5 Evidence & Measured Outcomes
- **Single Vendor-Reported Measured Test (Devs Core Case Study, Oct 4, 2026):**
  - End-to-end execution time: 39 seconds machine runtime in a single measured test run.
  - Model usage cost: ~$0.03 (14,734 tokens) in that specific single test run.
  - Verification result: 5/5 test claims reported matched verbatim against cited source text in that test run.
  - Operational usage: 50+ internal runs reported by the vendor (self-reported claim, unverified by third-party audit).
  - *Caveat:* These figures represent a single vendor demonstration run and internal self-reports. They do NOT constitute independently audited accuracy or generalized multi-run reliability across diverse query types.

### 2.6 Limitations & Failure Modes
- **Overstrict Exact Matching:** Word-for-word claim verification rejects valid semantic paraphrasing, requiring retries that consume tokens.
- **Scraper / Retrieval Fragility:** Dynamic JavaScript sites and anti-bot walls cause search fallback or truncated page text.
- **Infrastructure Overhead:** Requires LangGraph, FastAPI with Server-Sent Events, Redis, PostgreSQL, and React Flow front-end—disproportionate for a single-operator local environment.

### 2.7 Evidence Quality
- **Classification:** Vendor-Documented Description (Documented in Devs Core's published case study; architectural design is a vendor description, not an independently verified implementation; single test metrics and 50+ internal runs are self-reported).

### 2.8 Applicable Lessons for Venture Engine
- Separation of Planning, Research, Drafting, and Verification roles prevents hallucination cascades.
- Pre-model sanitization / prompt injection defense on raw web content is mandatory.
- Midpoint human checkpoints prevent expensive directional errors before detailed synthesis.

### 2.9 What NOT to Copy
- Do NOT adopt the multi-service web backend (FastAPI, Redis, PostgreSQL, Next.js, LangGraph). Venture Engine runs locally and lean via native filesystem tools and terminal sessions.
- Do NOT rely on fragile word-for-word string matching for claim verification.

---

## 3. Case Study 2: Meta3Ventures & Meta3Agents

### 3.1 Purpose & Problem Addressed
- **Core Problem:** Traditional venture studios coordinate human teams via fragmented SaaS tools, creating high operational overhead, slow validation cadences, and ungoverned AI usage across portfolio companies.
- **Value Proposition:** An "AI-native venture studio" operating on a governed multi-agent architecture (Meta3Agents) that continuously orchestrates thesis discovery, market validation, diligence, and operational scale.

### 3.2 What Was Built
- **Studio Framework:** M3OS—a 6-stage lifecycle methodology: Thesis Formation -> Validation -> Venture Design -> Build -> Launch -> Scale.
- **Execution Infrastructure:** Meta3Agents—a governed agent platform featuring specialized personas, action-aware permissions, and runtime governance.
- **Diagnostic Arm:** GenovateAI—enterprise transformation unit supplying industry signals and design inputs.

### 3.3 Workflow & Governance Structure
- Opportunity intake and deal sourcing aggregate signals across industry networks.
- Agents conduct initial thesis enrichment and compile preliminary diligence memos.
- **Single-Fire Human Approval Gates:** Any consequential or external action (outreach, legal, financial, or stage graduation) requires explicit human approval.
- **Audit Trails:** Immutable, hash-chained logging of all agent actions, evaluations, and human decisions.

### 3.4 Human Responsibilities
- Founder/Operator (Liron Langer, founded 2024) and studio partners hold absolute decision authority on venture progression and capital allocation.
- Single-fire gatekeeper for all external commitments and stage-gate approvals.

### 3.5 Evidence & Measured Outcomes
- **Company Self-Reported Claims:** Meta3Ventures describes running its internal studio operations (deal sourcing, enrichment, diligence memos, and portfolio operations) in production on Meta3Agents under single-fire human gates and hash-chained audit logs.
- **Distinction Between Founder Career vs. Company Record:**
  - *Founder Career Record:* Founder Liron Langer has a disclosed 25-year career as a serial entrepreneur, CTO, and former Chief Investment Officer at Nielsen Innovate Fund.
  - *Meta3Ventures Track Record:* Meta3Ventures was founded in 2024. As an entity, it has no publicly disclosed track record of third-party audited financial returns, portfolio company exits, or scaled commercial IPOs/trade sales.
- All claims regarding multi-agent operational performance, efficiency gains, and production workflows are company self-reported statements without external independent auditing.

### 3.6 Limitations & Failure Modes
- High conceptual abstraction ("VC-in-a-box", "Hedge-fund-in-a-box") without disclosed third-party audit data.
- Heavy reliance on marketing assertions regarding agent autonomy that cannot be verified externally.

### 3.7 Evidence Quality
- **Classification:** Vendor-Documented Description & Company Marketing Self-Report (Documented in Meta3Ventures' published sources; architecture and operational flows are vendor-described, not an independently verified implementation; unverified corporate track record / exits).

### 3.8 Applicable Lessons for Venture Engine
- Formalizing an immutable audit log and transparent run history (`06_RUN_LOGS/`).
- Structuring company creation into strict sequential lifecycle stages with non-bypassable gates.
- Enforcing explicit Tier B single-fire human authorization before any external action.

### 3.9 What NOT to Copy
- Do NOT build abstract enterprise multi-tenant agent platforms before validating concrete local opportunities.
- Do NOT adopt speculative corporate branding or unverified "fully autonomous enterprise" claims.

---

## 4. Case Study 3: Wexa (VC Operating Platform Case Study #25)

### 4.1 Purpose & Problem Addressed
- **Core Problem:** Early-stage venture capital firms face labor bottlenecks in deal sourcing across fragmented databases (LinkedIn, PitchBook, Crunchbase, CRM), disorganized partner meeting notes, and compliance risks in outbound founder communications.
- **Target Entity:** An early-stage US/India VC firm seeking to automate top-of-funnel diligence and outreach.

### 4.2 What Was Built
- A 20-week bespoke deployment of Wexa's Enterprise AI Context Platform featuring 7 specialized agents connected to a shared long-term memory (Enterprise Context Graph).

### 4.3 Workflow & Agent Roles
1. **Sourcing Agent:** Parses partner natural-language queries, crawls network databases/CRM, performs enrichment, and generates scored deal cards.
2. **Compliance Sub-Agent:** Intercepts and audits all candidate outreach messages before transmission to ensure regulatory and institutional compliance.
3. **Meeting Intelligence Agent:** Prepares partner pre-meeting briefing dossiers and automatically captures/structures post-call notes.
4. **Shared Context Graph:** Centralizes 386 nodes and 604 edges extracted from 6 relational tables (353 rows), syncing partner feedback across agents with full rollback capabilities.

### 4.4 Human Responsibilities
- General Partners review and approve ranked prospect cards.
- Partners review and authorize outbound messages and approve metric corrections on the context graph.

### 4.5 Evidence & Measured Outcomes
- **Vendor-Reported Outcome Metrics for a Single Client Engagement:**
  - Sourcing/diligence analyst headcount reportedly reduced from 6 to 3 analysts.
  - Annual process cost reportedly dropped from $540K to $270K.
  - Screened companies per partner per week reportedly increased 3x over baseline.
  - Reported one-time build cost: $148K (vs $480K estimated traditional build); recurring AI operating cost: $166K/year.
  - Claimed net annual client savings: $104K.
- **Material Disclosure & Limitation:** The client early-stage VC firm is explicitly disclosed as an equity investor in Wexa (creating direct financial and incentive bias in reported metrics).
- **Non-Generalizability:** These metrics derive from a single anonymized vendor case study for an institutional multi-partner fund with a 6-analyst payroll. They CANNOT be generalized to our solopreneur economics, local Egyptian workflows, or bootstrapped operating budget.

### 4.6 Limitations & Failure Modes
- **Conflict of Interest:** Client-investor relationship undermines independence of reported ROI.
- **Data Graph Maintenance:** Dynamic graph synchronization requires continuous schema reconciliation and human oversight.

### 4.7 Evidence Quality
- **Classification:** Vendor-Documented Description with Material Investor Bias (Documented in Wexa's published Case Study #25; architecture and metrics are vendor-described, not an independently verified implementation; client is an equity investor).

### 4.8 Applicable Lessons for Venture Engine
- Specialized compliance checks prior to any external communication.
- Utilizing structured memory/dossiers to allow subsequent sessions to build on earlier findings without redundant web extraction.
- Presenting standardized candidate evaluation cards for human review.

### 4.9 What NOT to Copy
- Do NOT construct an expensive multi-tenant context graph database for a solo venture engine.
- Do NOT deploy automated outbound email agents (outbound outreach requires manual founder execution under `00_CORE/AUTONOMY_POLICY.md`).

---

## 5. Case Study 4: Antler

### 5.1 Purpose & Problem Addressed
- **Core Problem:** The #1 cause of startup failure is building products nobody wants. Founders routinely mistake their own enthusiasm and unvalidated assumptions for market demand, committing capital and code prematurely.
- **Methodological Focus:** Scrappy, founder-led problem discovery and empirical market validation prior to software engineering.

### 5.2 What Was Built
- **Published Guidance:** The Antler 6-Step Customer Validation Guide (published by Leila Oliveira, Senior Investment Manager at Antler Australia, July 8, 2025, *"How to Validate Like a VC-Backed Founder"*).
- Core steps: 1) Start with the problem, not the product - don't sell yet; 2) Get in front of your ICP wherever they are; 3) Use creativity to source interviews; 4) Ask better questions - don't sell yet; 5) Let your product do the talking; 6) Ask for commitment.

### 5.3 Workflow & Validation Mechanics
- **Separation of Published Framework from Anecdotes:**
  - *General Framework:* Step-by-step guidance on problem deconstruction, non-leading customer interviews, and securing commitment.
  - *Individual Founder Anecdotes (Illustrative Examples, NOT Universal Rules):*
    - *Butter (Sam Richardson):* Filmed a 30-second TikTok asking for help from a tight demographic, booking 80 interviews in 5 days with $0 ad spend.
    - *Prefactor (Matt Doughty):* Conducted 100 cold CTO interviews in 7 weeks from a standing start via LinkedIn and founder groups.
    - *Synthax (Shaheer & Mark):* Ran 100+ interviews with clinicians to validate healthcare admin automation, launching a 60-clinician beta in 2 months.
  - *Clarification:* These interview counts (80, 100, etc.) are qualitative founder anecdotes and case examples, NOT universal sample-size benchmarks or rigid requirements.
- **Validation Inquiry Rules:** Inquire exclusively about historical user behaviors, actual expenses incurred, and current friction—never ask for hypothetical product feedback.
- **Low-Cost Smoke Tests & Click Dummies:** Landing page tests, interactive Figma prototypes, and concierge workflows to test interaction before building production backends.
- **Demanding Commitment ("Time to Sell"):** Secure definitive commitment signals: upfront deposits, signed pilots, letters of intent, or dedicated operational time.

### 5.4 Human Responsibilities
- Founders conduct primary interviews directly; customer discovery cannot be outsourced or automated.

### 5.5 Evidence & Measured Outcomes
- Qualitative case reports from accelerator cohorts. While illustrative of scrappy early validation, these are practitioner case studies rather than controlled empirical trials.

### 5.6 Limitations & Failure Modes
- Interview fatigue and founder confirmation bias if interviews are conducted casually without structured rubrics.
- High emotional resistance: founders often abandon customer discovery to retreat into comfortable coding environments.

### 5.7 Evidence Quality
- **Classification:** Venture Accelerator Practitioner Framework & Founder Anecdotes (Medium Reliability; qualitative practitioner guidance, not scientific law).

### 5.8 Applicable Lessons for Venture Engine
- Mandatory separation of Problem Exploration from Solution Pitching ("Don't Sell Yet").
- Prioritizing scrappy, zero-dollar acquisition channels (WhatsApp, niche practitioner forums) tailored to the local Egyptian market.

### 5.9 What NOT to Copy
- Do NOT treat individual founder interview counts (e.g. 100 interviews) as rigid mathematical requirements.
- Do NOT apply broad B2C consumer survey methods to complex B2B workflow software.
- Do NOT count verbal encouragement or polite social feedback as validation.

---

## 6. Case Study 5: Y Combinator

### 6.1 Purpose & Problem Addressed
- **Core Problem:** Premature scaling, building bloated software before establishing product-market fit, and reliance on vanity metrics (signups, social buzz, awards).
- **Methodological Focus:** Pragmatic early-stage execution, talking to users, extreme MVP scoping, and doing unscalable work.

### 6.2 Canonical Frameworks & Authors
- **Rob Fitzpatrick:** *The Mom Test* (2013 book codifying non-leading interview rules: talk about their life, not your idea; ask about specifics in the past; talk less and listen more).
- **Eric Migicovsky:** YC Startup School lecture *"How to Talk to Users"* (translating Mom Test principles into actionable early-stage founder interview questions and stages: idea stage, prototype stage, and launch stage).
- **Paul Graham:** Essay *"Do Things That Don't Scale"* (published July 2013; emphasizing manual user acquisition, concierge onboarding, and exceptional unscalable user delight).
- **Michael Seibel:** YC Startup School lecture *"Building Product / How to Plan an MVP"* (advising rapid 2-3 week MVP scoping targeted at "desperate customers").

### 6.3 Core Operating Principles
1. **The Mom Test Rules (Fitzpatrick & Migicovsky):**
   - Talk about their life and past specifics, not your idea or feature wishlist.
   - Ask about concrete events that occurred in the past ("When was the last time you faced X? What did you do? How much did that cost you?").
   - Listen actively; pitching your solution during an interview invalidates the data.
2. **Targeting the "Desperate Customer" (Seibel):**
   - Seek users whose problem is so acute that their business is failing or their daily workflow is severely disrupted without a solution. Desperate customers tolerate imperfect, early MVPs.
3. **Extreme MVP Scoping (Seibel):**
   - Build an MVP quickly to avoid customer and problem drift. Limit scope to solving the core burning problem.
4. **Doing Things That Don't Scale (Graham):**
   - Manually execute the workflow behind the scenes (Concierge / Wizard of Oz) before writing automated software pipelines.

### 6.4 Human Responsibilities
- Founders personally handle customer discovery, onboarding, and direct support.

### 6.5 Evidence & Measured Outcomes
- **Nature of Evidence:** These frameworks represent codified practitioner wisdom from prominent startup mentors and founders (Airbnb, Stripe, DoorDash, Teespring, Pebble).
- *Epistemic Precision:* These principles are NOT peer-reviewed experimental science, and there is no direct academic source proving they were "experimentally validated across thousands of ventures". They represent qualitative, consensus practitioner heuristics.

### 6.6 Limitations & Failure Modes
- Difficult to sustain psychologically; founders instinctively gravitate toward writing code rather than enduring customer rejection.

### 6.7 Evidence Quality
- **Classification:** Practitioner Guidance / Startup Heuristics (High Practitioner Credibility; qualitative industry consensus, not controlled peer-reviewed experiments).

### 6.8 Applicable Lessons for Venture Engine
- Hard constraints on MVP definition: solve exactly one critical workflow for desperate users.
- Strict interview questioning protocols in `05_PLAYBOOKS/VENTURE_BUILDING_PLAYBOOK.md`.
- Zero commercial coding before securing verified customer demand.

### 6.9 What NOT to Copy
- Do NOT emulate growth tactics designed for high-margin Silicon Valley tech companies when addressing Egyptian local businesses with distinct payment habits and low tech adoption.

---

## 7. Case Study 6: Independent Academic Research on Venture Studios

### 7.1 Scope & Research Basis
- **Key Academic Paper:**
  - *"Founders for hire? The role of venture studios in breaking the individual-opportunity nexus"*
  - **Journal:** *Journal of Business Venturing*, Volume 41, Issue 4, July 2026, Article 106600.
  - **DOI:** `10.1016/j.jbusvent.2026.106600`
  - **Methodology:** Inductive qualitative multiple case study examining 16 venture studios across North America, Europe, and emerging markets, drawing on 50 semi-structured primary and secondary interviews.
  - **Confidentiality:** As disclosed by the authors, primary interview and organizational data are kept confidential to protect studio and founder identities.
- **Secondary Academic Literature:**
  - Huelsenbeck, J. H. (2024). *Venture Studios: Transforming Startups*, Master's Thesis, Nova School of Business and Economics.
  - Baumann et al. (2024). *What Drives Venture Studios Success? Uncovering Factors in Repeatable Venture Creation*, Semanticscholar / Working Paper.

### 7.2 Core Findings & Qualitative Theoretical Mechanics
- **Idea-Founder Disentanglement:** Traditional entrepreneurship theory presumes that the individual founder and the business idea are inseparable. The study reveals how venture studios separate opportunity identification and validation from founder recruitment, transforming entrepreneurship into organizationally managed components.
- **Three Qualitative Organizational Processes Identified:**
  1. *Studio Knowledge Recombination:* Accessing distributed network knowledge (investor, corporate, academic) to identify venture opportunities across domains.
  2. *Pre-Founder Validation:* Dedicated internal resources (EiRs/analysts) evaluate market viability and run preliminary validation tests on multiple ideas simultaneously before recruiting founding teams.
  3. *Idea Down-Selection:* Establishing institutional stage gates to narrow the funnel, concentrating resources only on surviving concepts.
- *Epistemic Precision:* The study is an **inductive qualitative exploration** of organizational mechanisms. It does NOT quantitatively or statistically prove that a specific stage-gate design increases venture success rates or financial returns.

### 7.3 Limitations Identified in Academic Literature
- **Capital Intensity:** Institutional venture studios require substantial balance sheet capital to sustain central teams across multi-year gestation cycles.
- **Founder-Studio Friction:** Disentangled ventures can suffer from agency problems, lack of founder passion, and cap table distortion (studios traditionally taking 30-50%+ equity, disincentivizing incoming CEOs).
- **Qualitative Boundary:** Findings are based on qualitative interview reports and retrospective accounts; raw corporate dataset remains confidential.

### 7.4 Evidence Quality
- **Classification:** Peer-Reviewed Academic Literature (High Methodological Rigor; qualitative multi-case design, not quantitative proof of financial outperformance).

### 7.5 Applicable Lessons for Venture Engine
- Objective validation must occur independently of emotional attachment to an idea.
- Ruthless down-selection: the primary function of the engine is to discard unviable ideas cheaply.
- Reusable playbooks and standardized dossiers (`02_OPPORTUNITIES/`) compound analytical efficiency over time.

### 7.6 What NOT to Copy
- Do NOT adopt high-overhead centralized corporate structures or founder-for-hire recruitment models. Venture Engine is an agile, founder-operated analytical apparatus.

---

## 8. Comparative Matrix & Cross-Case Synthesis

| Benchmark Dimension | Cadenza (Devs Core) | Meta3Ventures | Wexa Case #25 | Antler Framework | Y Combinator | Academic Studio Research (JBV 2026) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Function** | Multi-agent automated desk research | AI-native venture studio operations | AI-assisted VC sourcing & diligence | Founder discovery & market validation | Early execution & user-centric MVP | Qualitative venture studio taxonomy |
| **Core Architecture** | 5 agent roles + human checkpoint | 6-stage M3OS + Meta3Agents runtime | 7 agents + shared context graph | 6-step founder validation guide | The Mom Test + Extreme MVP | Disentangled validation stage-gates |
| **Human In The Loop** | Checkpoint approval of research brief | Single-fire gates on consequential acts | Partner approval of scored deals/outreach | Direct founder customer interviews | Founder executes all discovery & onboarding | Investment committee progression gates |
| **Verification Rigor** | Word-for-word claim-to-source matching | Hash-chained audit logs & permissions | Compliance sub-agent + graph rollback | Commitment signals (LOI, deposits) | Real usage + desperate customer WTP | Qualitative phase-gate down-selection |
| **Reported Evidence** | Single measured test: 39s runtime, $0.03 cost, 5/5 matched; 50+ internal runs (self-reported) | Production use claims (self-reported, no public financial audit) | 50% analyst cut, 3x screening (vendor-reported, client is investor) | Illustrative founder anecdotes (80, 100 interviews; not universal) | Qualitative practitioner consensus (not experimental trial) | 16 studios, 50 interviews (qualitative mechanisms; data confidential) |
| **Primary Vulnerability**| Overstrict matching; single test data | Unproven exit record; vendor claims | Client-investor bias; complex graph | Anecdotes lack control groups | Heuristics lack formal control groups | Qualitative only; no quantitative ROI proof |
| **Evidence Quality** | Single-Run Vendor Case Study + Self-Report | Company Marketing Self-Report | Vendor Report with Conflict of Interest | Accelerator Practitioner Guidance & Anecdotes | Canonical Practitioner Heuristics | Peer-Reviewed Qualitative Study (JBV 2026) |

---

## 9. Primary Evidence Register & Citations

| Evidence ID | Subject | Source URL / Identifier | Access Date | Publication Date | Source Classification | Reliability / Confidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `EV-BM-001` | Cadenza Architecture & Testing | `https://devs-core.com/case-studies/market-research-agent` | 2026-11-04 | 2026-10-04 | Vendor-Documented Description (Case Study) | Medium / Medium (Vendor-documented architecture; single test: 39s, $0.03, 5/5 match; 50+ runs self-reported; not independently verified) |
| `EV-BM-002` | Cadenza System Showcase | `https://cadenza.devs-core.com/` | 2026-11-04 | 2026-10-01 | Vendor-Documented Showcase | Medium / Medium (Vendor product site demonstration; not independently audited) |
| `EV-BM-003` | Meta3Ventures Studio Model | `https://meta3ventures.com/` | 2026-11-04 | 2024-06-01 | Vendor-Documented Self-Report | Medium / Low (Vendor-described studio model; founder career ≠ firm record; unverified commercial exits) |
| `EV-BM-004` | Meta3Agents Governed Platform | `https://meta3ventures.com/agents/` | 2026-11-04 | 2024-06-01 | Vendor-Documented Self-Report | Medium / Low (Vendor-described platform claims; not independently verified implementation) |
| `EV-BM-005` | Wexa VC Operating Platform | `https://www.wexa.ai/case-studies/25-an-ai-native-operating-platform-for-a-venture-capital` | 2026-11-04 | 2026-03-15 | Vendor-Documented Case Study (Investor Client) | Medium / Low (Vendor-described platform and metrics; client is equity investor; not independently verified implementation) |
| `EV-BM-006` | Antler Market Validation (Oliveira) | `https://www.antler.co/blog/how-to-validate-like-a-vc-backed-founder` | 2026-11-04 | 2025-07-08 | Accelerator Practitioner Guide | High / High (6-step discovery; interview counts are illustrative anecdotes) |
| `EV-BM-007` | Antler Problem Validation | `https://www.antler.co/blog/solving-the-right-problem` | 2026-11-04 | 2024-05-12 | Accelerator Practitioner Guide | High / High (Practitioner framework for smoke tests and commitment) |
| `EV-BM-008` | YC - How to Talk to Users (Migicovsky) | `https://www.ycombinator.com/blog/startup-school-week-1-recap-kevin-hale-and-eric-migicovsky/` | 2026-11-04 | 2019-08-05 | Practitioner Lecture (Migicovsky / Fitzpatrick Mom Test) | High / High (Practitioner heuristic; not peer-reviewed science) |
| `EV-BM-009` | YC - Building Product & MVP (Seibel) | `https://www.ycombinator.com/library/7s-building-product` | 2026-11-04 | 2020-03-20 | Practitioner Lecture (Seibel) | High / High (Rapid MVP scoping for desperate customers) |
| `EV-BM-010` | YC - Do Things That Don't Scale (Graham) | `https://paulgraham.com/ds.html` | 2026-11-04 | 2013-07-01 | Practitioner Essay (Graham, July 2013) | High / High (Unscalable manual concierge onboarding) |
| `EV-BM-011` | Academic Studio Multi-Case Study | Vol 41, Iss 4, July 2026, Art 106600. DOI: `10.1016/j.jbusvent.2026.106600` | 2026-11-04 | 2026-07-01 | Peer-Reviewed Qualitative Journal Article | High / High (JBV 2026 qualitative study; 16 studios, 50 interviews; data confidential) |
| `EV-BM-012` | Venture Studio Thesis Research | `https://run.unl.pt/bitstream/10362/181342/1/FALL24_54332_Jan_Huelsenbeck.pdf` | 2026-11-04 | 2024-11-01 | University Repository Thesis | High / High (Comprehensive academic review) |
