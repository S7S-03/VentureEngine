# Autonomy Policy

**Status:** Draft v0.1

## Overview
This policy establishes explicit operational boundaries for all AI models, tools, and agents interacting with the Venture Engine.

## Tier A: Allowed Autonomous Actions
Agents may execute the following actions autonomously without prior confirmation:
- Public read-only web research and data gathering.
- Reading files within the workspace root (`C:\Users\S7S\VentureEngine`).
- Internal reasoning, synthesis, data formatting, and analytical evaluation.
- Creating and editing project documents strictly inside the workspace boundary.

## Tier B: Explicit Approval Required
The following actions require explicit, written confirmation from the founder before execution:
- Contacting real persons, businesses, or prospective customers via any channel.
- Sending messages, emails, social posts, or public communications.
- Submitting forms, surveys, or external data inputs.
- Registering or creating accounts, services, or domain names.
- Incurring any financial expenditure, billable API usage, or financial commitments.
- Installing software packages, dependencies, or system-level tools.
- Modifying global configuration files, system profiles, or environment variables.
- Scheduling background tasks, cron jobs, or automated continuous monitors.
- Deleting any workspace files or existing records.
- Any consequential external action carrying reputational, financial, or legal impact.

## Tier C: Prohibited Actions
The following actions are strictly prohibited unless the founder explicitly issues a validated, written policy override:
- Exposing, logging, or transmitting secrets, credentials, or private keys.
- Attempting unauthorized access, privilege escalation, or security bypass.
- Destructive file actions or writes directed outside the workspace root.
- Tampering with security sandbox mechanisms or write-guard policies.

## Critical Notice on Enforcement
LLM prompt compliance does not constitute runtime-enforced security or technical authorization. Agents must never claim or assume a safety restriction is technically enforced at runtime without empirical, verified testing.
