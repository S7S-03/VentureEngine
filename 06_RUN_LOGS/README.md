# 06_RUN_LOGS

**Status:** Draft v0.1

## Purpose
The `06_RUN_LOGS` directory maintains operational execution traces, research run records, session histories, and audit logs of agent tasks performed within the workspace.

## Logging Protocol
- Logs record task timestamps, objective briefs, tools consulted, sources visited, and outcomes.
- Serves as an audit trail to avoid duplicate queries and ensure transparent execution.

## Sanitization & Credential Protection
- **Strict Secret Prohibition:** Never store credentials, passwords, private keys, authorization tokens, or sensitive API keys in any log entry or session summary.
- **Sanitized Summaries Only:** Only store sanitized run summaries and redacted operational outputs. Raw HTTP request/response dumps containing auth headers or sensitive personal identifying information are strictly prohibited.
