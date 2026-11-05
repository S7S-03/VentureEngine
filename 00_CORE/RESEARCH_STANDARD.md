# Research Standard

**Status:** Draft v0.1

## 1. Citation & Source Traceability
Every claim, fact, or market assertion must provide complete provenance:
- Direct Source URL (or exact physical source identifier).
- Access Date (when the agent or researcher inspected the source).
- Publication Date (when the source material was published or updated).
- Specific Claims Supported (exact correlation between the source excerpt and the argument).
- Source Type Classification (e.g., academic study, government filing, industry report, press release, vendor marketing, user forum, direct interview).

## 2. Rigorous Evidentiary Distinctions
Researchers must rigorously distinguish between weak and strong signals:
- **Vendor Claims vs. Independent Evidence:** Commercial marketing copy, press releases, and self-reported metrics must never be treated as verified facts.
- **Interviews vs. Public Claims:** Primary interview transcripts or field observations must be separated from general public commentary.
- **Downloads / Signups vs. Paying Customers:** Vanity metrics (downloads, free trials, waitlists) must never be conflated with validated paying customers or financial transactions.
- **Asking Price vs. Transaction Price:** List prices or advertised rates must be distinguished from realized transaction prices and actual contractual settlements.
- **Source Reliability vs. Claim Confidence:** Separate how trustworthy a source generally is from the confidence in the specific claim being made. These are distinct analytical assessments:
  - *Source Reliability:* The inherent credibility, track record, authority, and institutional independence of the publication or informant (independent of any specific claim).
  - *Claim Confidence:* The degree of empirical support, direct corroboration, specificity, and methodological rigor backing the specific assertion itself.
  - Highly reputable publications (high reliability) can report unverified market rumors or speculative commentary (low confidence). Conversely, self-interested vendors or biased sources (low reliability) can provide directly verifiable primary facts, pricing lists, or API specs (high confidence when verified).
- **Absence of Public Evidence:** Do NOT present the absence of public evidence as proof that something does not exist (especially in nascent, private, or informal Egyptian market sectors).

## 3. Epistemic Separation
Every analysis must categorize its contents into four distinct epistemic categories:
1. **Facts:** Directly verified, empirical, cited data points.
2. **Inferences:** Logical deductions derived explicitly from established facts.
3. **Hypotheses:** Plausible propositions requiring validation testing.
4. **Unknowns:** Critical information gaps that currently lack evidence.

## 4. Conflict Preservation
When credible sources provide conflicting claims, metrics, or perspectives, researchers must record both sides faithfully. Under no circumstances should conflicts be smoothed over or suppressed.

## 5. Prohibition of Unsupported Metrics
Do not cite broad, speculative market size (TAM/SAM) figures or adoption statistics unless derived from verifiable, methodologically sound research. Unsubstantiated claims (e.g., "rapidly growing market", "high demand") are forbidden without primary evidence.

## 6. Evidence-Linked Conclusions
All conclusions, stage recommendations, and analytical summaries must directly link back to primary cited evidence.

## 7. Reusable Evidence Register Structure
When documenting findings in research dossiers or validation reports, researchers must record discrete claims using the following Evidence Register format:

| Field | Description / Allowed Values / Format |
| :--- | :--- |
| **Evidence ID** | Unique identifier (e.g., `EV-OPP01-001`) |
| **Claim** | Concise statement of the assertion or finding |
| **Source URL** | Direct hyperlink or physical document reference |
| **Access Date** | Date accessed (`YYYY-MM-DD`) |
| **Publication Date** | Date published or last updated (`YYYY-MM-DD` or `Unknown`) |
| **Exact Supporting Excerpt** | Verbatim quote directly supporting the claim |
| **Source Type** | Academic / Government / Industry Report / Vendor Marketing / Press / Interview / Forum |
| **Source Reliability** | Qualitative rating with brief mandatory justification: `High` (independent audit, official gazette, peer-reviewed study), `Medium` (established press, industry trade publication, practitioner interview), or `Low` (vendor sales pitch, anonymous forum post, unverified PR) |
| **Claim Confidence** | Qualitative rating with brief mandatory justification: `High` (directly witnessed metric, verified transaction, multi-source corroboration), `Medium` (plausible single-source report with sound reasoning), or `Low` (hearsay, speculative projection, uncorroborated estimate) |
| **Evidence Classification** | Fact / Inference / Hypothesis / Unknown |
| **Limitations** | Potential biases, methodology flaws, sample size, age, or geographical limits |
| **Contradictory Evidence** | Known disconfirming sources, dissenting data, or conflicting observations |

