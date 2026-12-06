# CLAUDE.md — SpendCustodian Product & Guardrail Spec

## Overview
SpendCustodian is an Applied AI Cloud FinOps, IAM Lifecycle, and Customer TCO governance prototype. It pairs a deterministic Cloud Custodian engine (modeled on enterprise production governance) with Claude agentic workflows to investigate shared multi-tenant cloud costs and staggered customer onboarding drift.

## Architectural Guardrails (Deterministic vs. Probabilistic)
1. **RED ZONE — Strict Deterministic Logic (Zero AI Allowed):**
   - **IAM Turnover Governance:** Automatically detect deactivated/terminated employee UserIDs tied to active or idle AWS resources, trigger alerts, and scrub/reassign orphaned ownership tags.
   - **3-Level Escalation & Safe Auto-Shutdown:** Enforce 3-tier idle timers across Test and Production while strictly honoring `Scheduled_Maintenance_Window = true` exceptions.
   - **Financial Math:** All customer rate-card calculations and multi-tenant usage splits must execute in deterministic SQL/Python/JS code—never inside LLM text generation.
2. **YELLOW ZONE — Claude Investigation + Human-in-the-Loop:**
   - Claude correlates CloudTrail logs, deployment events, and staggered customer onboarding dates to explain shared-cost spikes.
   - **Mandatory Output Schema:** Must include cited telemetry source IDs, a confidence percentage, and a human FinOps approval gate for any allocation impact > $500/mo or confidence < 85%.
3. **GREEN ZONE — Full AI Automation:**
   - Generate plain-English weekly TCO drift digests and context-aware Slack cleanup nudges only after numeric values pass deterministic assertion checks against source billing tables.
