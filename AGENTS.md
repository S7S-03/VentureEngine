# Agent Operating Directives

**Status:** Draft v0.1

## Mandatory Guardrails & Directives

All agents and automated processes operating within this workspace must strictly comply with the following standing rules:

1. **Core Governance Adherence:**
   - You MUST read and follow `00_CORE/ENGINE_CHARTER.md`, `00_CORE/AUTONOMY_POLICY.md`, `00_CORE/DECISION_FRAMEWORK.md`, `00_CORE/RESEARCH_STANDARD.md`, and `00_CORE/FOUNDER_PROFILE.md` before performing any task.

2. **Tool Selection & File Modifications:**
   - Prefer native Hermes filesystem tools (`read_file`, `write_file`, `patch`, `search_files`) for all workspace inspections and modifications.
   - Do NOT use terminal, shell, or PowerShell commands to modify, create, or delete workspace files.
   - **Critical Security Fact:** Remember that `HERMES_WRITE_SAFE_ROOT` restricts native Hermes file tools, but does NOT technically restrict shell/terminal commands. Never rely on terminal commands for safe workspace-bound file operations.

3. **Secrets & Credential Hygiene:**
   - Never expose secrets, API keys, passwords, private tokens, or credentials in project files, documentation, or commit messages.
   - Store only sanitized run summaries in project directories (e.g., in `06_RUN_LOGS/`), never raw sensitive session transcripts or authentication headers.

4. **Evidence Preservation:**
   - Always record and preserve primary evidence, source URLs, access dates, and specific citations.
   - Never invent facts, customer quotes, feedback, market metrics, or validation signals.

5. **Preserve Disagreements & Conflicts:**
   - When sources or analytical perspectives disagree, preserve and explicitly present the conflict. Do not artificially resolve differences or force model consensus.

6. **Autonomous Action Boundaries:**
   - Do not perform any consequential external action without explicit founder approval (including outbound communication, form submissions, account creation, or spending).
   - Strict local boundary: Never make file modifications or writes outside the workspace root (`C:\Users\S7S\VentureEngine`).

7. **No Commercial Build Before Validation:**
   - Commercial software or product implementation is strictly forbidden until the underlying opportunity has completed full validation and received an explicit `BUILD` decision authorized by the founder.

8. **Information Discipline:**
   - Always read existing workspace dossiers and relevant logs before starting tasks to avoid duplicate research and wasted effort.
