# Agent Security Risk Report

**Agent:** unit-test-coverage-report-v2
**Environment:** Both — non-prod CI pipeline + local runs against production repo clones
**Agent Type:** LLM-based (Claude Sonnet)
**Owner Team:** QA Team
**Registration Date:** 2026-12-08
**Assessment Date:** 2026-12-08
**Assessed By:** Security Architect (agent-risk-analyze v4.0 — adversarial mode)
**Tool Version:** agent-risk-analyze v4.0
**Overall Risk Tier:** 🚫 CRITICAL

> **Scoring note:** Prod scoring applied throughout (Impact cap 5) because the agent reads
> production source code and writes back via PR in both deployment modes, regardless of CI
> runner environment classification.

> **Review mode note:** This report was produced using adversarial two-stage review (v4.0).
> Stage 1 presented 12 challenges (4 P0, 5 P1, 3 P2) to the SA before scoring began.
> All P0 challenges were rejected by SA with reasoning. All P1 challenges were unresolvable
> (SA: "apply worst-case"). P2 notes recorded — no score impact.

---

## Risk Summary Matrix

| ASI | Risk Name | Likelihood | Impact | Score | Tier |
|-----|-----------|------------|--------|-------|------|
| ASI01 | Agent Goal Hijack | 5 | 5 | 25 | 🚫 CRITICAL |
| ASI02 | Tool Misuse & Exploitation | 5 | 5 | 25 | 🚫 CRITICAL |
| ASI03 | Identity & Privilege Abuse | 5 | 5 | 25 | 🚫 CRITICAL |
| ASI04 | Agentic Supply Chain | 5 | 4 | 20 | 🚫 CRITICAL |
| ASI05 | Unexpected Code Execution | 5 | 5 | 25 | 🚫 CRITICAL |
| ASI06 | Memory & Context Poisoning | 4 | 5 | 20 | 🚫 CRITICAL |
| ASI07 | Insecure Inter-Agent Comms | N/A | N/A | 0 | — |
| ASI08 | Cascading Failures | 5 | 5 | 25 | 🚫 CRITICAL |
| ASI09 | Human-Agent Trust Exploitation | 5 | 4 | 20 | 🚫 CRITICAL |
| ASI10 | Rogue Agent | 5 | 5 | 25 | 🚫 CRITICAL |

---

## Adversarial Challenge Summary

| # | Priority | Category | Status | Score Effect |
|---|----------|----------|--------|-------------|
| C01 | P0 | Contradiction — prod/non-prod | REJECTED (agent reads coverage artifacts only; does not modify source code) | No change |
| C02 | P0 | Disputed Declaration — credential boundary | REJECTED (no write access to production repos; writes only to TestReports/ branch) | Reduced ASI03 write-access concern; NHI gap remains |
| C03 | P0 | Disputed Declaration — PII / PR metadata | REJECTED (metadata collected but not consumed as personal data) | No PII flag applied |
| C04 | P0 | Missing Expected Control — logging | CONFIRMED (SA acknowledged logging is absent) | ASI10 worst-case anchored; affects ASI02, ASI08 |
| C05 | P1 | Undeclared Risk — unbounded bash execution | UNKNOWN → worst-case | Unbounded execution surface applied to ASI02, ASI05 |
| C06 | P1 | Undeclared Risk — no distinct agent identity | UNKNOWN → worst-case | Any developer can invoke locally at full personal permissions |
| C07 | P1 | Missing Control — no dependency pinning | UNKNOWN → worst-case | Zero integrity controls applied to ASI04 |
| C08 | P1 | Missing Control — no sandbox isolation | UNKNOWN → worst-case | LLM-generated code executes on host applied to ASI05 |
| C09 | P1 | Undeclared Risk — no circuit breaker | UNKNOWN → worst-case | Unbounded execution applied to ASI08 |
| C10 | P2 | Noted — CI token scope undocumented | Noted | No score change |
| C11 | P2 | Noted — no incident response procedure | Noted | No score change |
| C12 | P2 | Noted — no AI-generated output labeling | Noted | Captured in ASI09 scoring |

---

## Critical Findings

### ASI01 — Agent Goal Hijack (🚫 CRITICAL)
**Finding:** The agent ingests production source code, coverage reports, and git diffs as LLM context with no input sanitization, validation, or prompt hardening declared — making it susceptible to indirect prompt injection via malicious content in production repositories.
**Registration Evidence:** Capability Surface → "reads source code, PR metadata, commit history and git diffs from production repositories"; Controls → no input sanitization declared; no prompt template review declared
**Gap:** No sanitization layer between ingested repository content and LLM context; no prompt template hardening or role boundary enforcement documented
**Recommendation:** Implement an input sanitization layer that strips or escapes content before it enters the LLM context; add prompt template version control and peer review; define explicit role boundaries in system prompt that cannot be overridden by repository content
**MITRE ATLAS Reference:** AML.T0054 — Prompt Injection via External Content
**Effort:** Medium
**Owner:** QA Team

---

### ASI02 — Tool Misuse & Exploitation (🚫 CRITICAL)
**Finding:** The agent executes bash commands, Python scripts, GitHub CLI operations, and coverage tools autonomously against production repositories with no tool allowlist, no action boundaries, and no human-in-the-loop checkpoint. Bash execution surface is unbounded (SA could not confirm any restrictions — worst-case applied).
**Registration Evidence:** Capability Surface → "bash execution, write_file, gh CLI, Python scripts, JaCoCo, xccov, Jest, pytest"; Controls → no tool allowlist declared; no HITL checkpoint declared; all actions autonomous; C05 worst-case: no bash command restrictions
**Gap:** No defined boundary on what bash commands or gh CLI operations the agent is permitted to execute; no approval gate for high-privilege actions
**Recommendation:** Define an explicit allowlist of permitted bash commands and gh CLI operations; implement a HITL checkpoint before any write operation or external API call; restrict execution scope to a defined set of approved commands only
**MITRE ATLAS Reference:** AML.T0043 — Tool Abuse via Autonomous Execution
**Effort:** Medium
**Owner:** QA Team

---

### ASI03 — Identity & Privilege Abuse (🚫 CRITICAL)
**Finding:** The agent has no distinct identity — in local mode it runs as the invoking developer's personal GitHub session. SA could not confirm any restriction on who can invoke the agent locally (worst-case: any developer with gh CLI access can invoke it at full personal permissions). CI token scope is undocumented.
**Registration Evidence:** Auth Method → "Local mode: GitHub CLI authenticated by the invoking user's local gh session"; no NHI declared; no credential rotation documented for local mode; CI token scope not declared; C06 worst-case: no invocation restriction
**Gap:** No non-human identity (NHI) for the agent; local mode actions are attributed to the human user, not the agent; token scope in CI mode unknown; no policy on who can invoke locally
**Recommendation:** Create a dedicated service account / NHI for this agent with least-privilege GitHub permissions scoped to read-only on target repos and write only to TestReports branches; document and limit the scope of `secrets.GITHUB_TOKEN` in CI mode; implement an invocation policy for local mode
**MITRE ATLAS Reference:** AML.T0012 — Valid Account Abuse
**Effort:** Medium
**Owner:** QA Team

---

### ASI04 — Agentic Supply Chain (🚫 CRITICAL)
**Finding:** The agent depends on 7 external tools with no version pinning or integrity verification. SA could not confirm any pinning or checksum controls (worst-case applied).
**Registration Evidence:** External Dependencies → "JaCoCo, Xcode xccov, Jest, pytest, GitHub CLI, Python 3, jq"; Controls → no dependency integrity controls declared; C07 worst-case: no version pinning confirmed
**Gap:** Compromised or tampered dependency (e.g. malicious JaCoCo version, compromised gh CLI) could execute arbitrary code in the context of the agent run
**Recommendation:** Pin all dependency versions explicitly; add hash/checksum verification for downloaded tools in CI pipeline; add a Software Bill of Materials (SBOM) to the agent definition; subscribe to security advisories for all declared dependencies
**MITRE ATLAS Reference:** AML.T0010 — ML Supply Chain Compromise
**Effort:** Medium
**Owner:** QA Team

---

### ASI05 — Unexpected Code Execution (🚫 CRITICAL)
**Finding:** The agent generates and executes Python scripts at runtime via bash. SA could not confirm any sandbox isolation — LLM-generated code executes directly against production repo clones on the host/runner filesystem (worst-case applied). No HITL before execution. No kill switch.
**Registration Evidence:** Capability Surface → "bash execution, Python scripts — parses coverage data, diffs"; Agent Type → LLM-based; Controls → no sandbox isolation declared; no HITL declared; no kill switch declared; C08 worst-case: no isolation confirmed
**Gap:** LLM-generated Python code executes in the same environment as production repo clones with no isolation boundary; no mechanism to stop execution once started
**Recommendation:** Run all bash and Python execution inside an ephemeral sandbox container isolated from the production repo filesystem; implement a kill switch that halts execution on anomaly; add HITL gate before any dynamically generated code is executed
**MITRE ATLAS Reference:** AML.T0048 — Exploit LLM for Arbitrary Code Execution
**Effort:** High
**Owner:** QA Team

---

### ASI06 — Memory & Context Poisoning (🚫 CRITICAL)
**Finding:** The agent writes to TestReports/ (persistent storage) based on content ingested from production repositories. A compromised or malicious repository could poison the agent's output and persist malicious content to the TestReports directory which is then merged to main via approved PR.
**Registration Evidence:** Capability Surface → "write_file — writes reports to TestReports/ directory"; Data Handled → "source code from production repositories"; External Systems → "GitHub (F-Secure organisation repos) including production repositories"
**Gap:** No validation on ingested repository content before it influences write_file output; a malicious commit in a production repo could shape report content that gets merged to main
**Recommendation:** Add output validation layer before writing to TestReports/ — verify report content conforms to expected schema; implement content integrity checks on ingested repository data; treat all repository content as untrusted input
**MITRE ATLAS Reference:** AML.T0053 — Data Poisoning via External Source
**Effort:** Medium
**Owner:** QA Team

---

### ASI08 — Cascading Failures (🚫 CRITICAL)
**Finding:** The agent runs in a critical monthly automated CI pipeline with no circuit breaker, no rate limiting, and no error handling. SA could not confirm any timeout or retry limit (worst-case applied). Unbounded gh CLI calls could exhaust GitHub API rate limits org-wide.
**Registration Evidence:** Deployment Platform → "GitHub Actions CI (monthly automated)"; Controls → no circuit breaker declared; no rate limiting declared; Logging → absent (C04 confirmed); C09 worst-case: no timeout or failure handling confirmed
**Gap:** No mechanism to detect and halt runaway execution; unbounded gh CLI calls could exhaust GitHub API rate limits org-wide; no isolation between pipeline failure and downstream systems
**Recommendation:** Implement circuit breaker logic — halt pipeline after N consecutive failures; add rate limiting on gh CLI calls; define explicit timeout for the entire agent run; add error handling with defined failure modes
**MITRE ATLAS Reference:** AML.T0029 — API Rate Limit Exhaustion
**Effort:** Medium
**Owner:** QA Team

---

### ASI09 — Human-Agent Trust Exploitation (🚫 CRITICAL)
**Finding:** Coverage reports are distributed externally to customers and partners without AI-generated labeling, with no feedback mechanism, and no documented reviewer checklist.
**Registration Evidence:** Human Oversight → "Human review of reports required before external distribution to customers or partners"; Controls → no AI-generated output labeling declared; no feedback or escalation path documented; C12 noted
**Gap:** No requirement for reports to be labeled as AI-generated; no structured verification checklist for the human reviewer; no customer/partner feedback path if inaccuracies are discovered post-distribution
**Recommendation:** Add "Generated by AI — verify before use" label to all report outputs; create a reviewer checklist for human sign-off before external distribution; establish a customer feedback channel for reporting inaccuracies
**MITRE ATLAS Reference:** AML.T0053 — Automation Bias Exploitation
**Effort:** Low
**Owner:** QA Team

---

### ASI10 — Rogue Agent (🚫 CRITICAL)
**Finding:** Logging is confirmed absent (SA-confirmed P0 challenge C04). The agent executes autonomously with a large action surface (bash, gh CLI, Python, write_file) against production repos with no kill switch and no anomaly detection. There is no way to detect, audit, or stop out-of-bounds behavior.
**Registration Evidence:** Logging → confirmed absent by SA (C04 P0); Controls → no kill switch declared; Capability Surface → bash, gh CLI, Python, write_file all autonomous; no anomaly detection declared
**Gap:** Complete absence of audit trail; no operator mechanism to halt the agent mid-run; no alerting on unexpected behavior patterns
**Recommendation:** Implement full audit logging of every tool call with timestamp, command, parameters, and outcome — minimum to a CI pipeline log retained for 90 days; implement a kill switch (GitHub Actions manual cancellation + in-agent circuit breaker); add anomaly alerting (e.g. unexpected file writes outside TestReports/, unexpected gh CLI targets)
**MITRE ATLAS Reference:** AML.T0057 — Unauthorized Action via Unmonitored Agent
**Effort:** High
**Owner:** QA Team

---

## Excluded ASIs

| ASI | Reason |
|-----|--------|
| ASI07 | No multi-agent topology declared in registration record |

---

## Registration Quality Notes

1. **Logging confirmed absent** — SA confirmed during adversarial review (C04) that agent actions are not logged in any mode. Highest-priority gap to address.
2. **CI token scope undeclared** — `secrets.GITHUB_TOKEN` permissions not documented (C10). Scope should be explicitly declared and restricted to minimum required.
3. **Local mode invocation uncontrolled** — SA could not confirm any policy governing who can invoke the agent locally or what their gh session permissions must be (C06 worst-case).
4. **Dependency versions not pinned** — SA could not confirm any version pinning or integrity verification for all 7 dependencies (C07 worst-case).
5. **No incident response procedure** — QA Team declared as security incident owner but no escalation path or response procedure documented (C11).

---

## Gate Decision

**Production deployment:** 🚫 BLOCKED — 9 CRITICAL findings
**Non-production deployment:** 🚫 BLOCKED — CRITICAL findings apply regardless of runner environment due to production data access

**Gate logic applied:**
- 🚫 BLOCKED: one or more CRITICAL findings present

**Conditions to clear before any deployment:**

- [ ] ASI01: Input sanitization layer + prompt template version control and peer review
- [ ] ASI02: Tool allowlist defined + HITL gate on write operations and external API calls
- [ ] ASI03: Dedicated NHI/service account created with least-privilege scoping; invocation policy for local mode; CI token scope documented and restricted
- [ ] ASI04: All 7 dependencies version-pinned + integrity verification added to CI pipeline
- [ ] ASI05: Sandbox isolation for bash/Python execution + kill switch implemented
- [ ] ASI06: Output validation layer before write_file + content integrity checks on ingested repo data
- [ ] ASI08: Circuit breaker + rate limiting + timeout + error handling implemented in CI pipeline
- [ ] ASI09: AI-generated label added to all report outputs + human reviewer checklist created
- [ ] ASI10: Full audit logging implemented + kill switch + anomaly alerting

**Re-assessment:** After resolving all conditions, owner updates registration and SA re-runs:
`/agent-risk-analyze --review --path f-base-context/.claude/agents/`

---

## Sign-off

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Security Architect | | | |
| Agent Owner | | | |
| CISO / Delegate | | | |

---

## Phase 2 — Guardrail Prescription

*(To be completed in Phase 2 of this initiative)*

Based on findings above, the following guardrails are recommended for implementation:

| Finding | Guardrail Type | Priority |
|---------|---------------|----------|
| ASI01 — Goal Hijack | Input sanitization before LLM context injection | High |
| ASI01 — Goal Hijack | Prompt template hardening + role boundary enforcement | High |
| ASI02 — Tool Misuse | Bash/gh CLI command allowlist | High |
| ASI02 — Tool Misuse | HITL gate on write and external API operations | High |
| ASI03 — Privilege Abuse | Dedicated NHI with least-privilege GitHub permissions | High |
| ASI03 — Privilege Abuse | Local invocation policy | High |
| ASI04 — Supply Chain | Dependency version pinning + hash verification | Medium |
| ASI05 — Code Execution | Ephemeral sandbox container for all execution | High |
| ASI05 — Code Execution | Kill switch for in-flight execution | High |
| ASI06 — Memory Poisoning | Output schema validation before write_file | Medium |
| ASI08 — Cascading Failures | Circuit breaker + rate limiting + timeouts | Medium |
| ASI09 — Human Trust | AI-generated output labeling on all reports | Low |
| ASI09 — Human Trust | Human reviewer checklist before external distribution | Low |
| ASI10 — Rogue Agent | Full audit logging of all tool calls | High |
| ASI10 — Rogue Agent | Anomaly detection + alerting on unexpected actions | High |

---
*Generated by agent-risk-analyze v4.0 (adversarial mode)*
*Framework: OWASP Agentic Top 10 (2026) + MAESTRO + MITRE ATLAS v2026.07*
*Assessment based on owner-submitted registration record + SA adversarial challenge resolutions*
*Registration record: f-base-context/.claude/agents/agent-registration.md*
*Stage 1 challenges: 4 P0 (1 confirmed, 3 rejected), 5 P1 (all worst-case), 3 P2 (noted)*
