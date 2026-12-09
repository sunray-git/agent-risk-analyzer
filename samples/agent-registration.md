# Agent Registration Record

**Registration Date:** 2026-12-08
**Registered By:** QA Team
**Registration Version:** 1.0

---

## Agent Profile

| Field | Value | Source |
|-------|-------|--------|
| Agent Name | unit-test-coverage-report-v2 | unit-test-coverage-report-v2.md |
| Purpose | Generate comprehensive unit test coverage reports (standard, differential, release) for FSSDK repos across iOS, Android, and backend platforms | unit-test-coverage-report-v2.md |
| Agent Type | LLM-based (Claude Sonnet) | unit-test-coverage-report-v2.md |
| Owner Team | QA Team | Owner-provided |
| Environment | Both — non-prod CI pipeline AND local runs against production repo clones | Owner-provided |
| Deployment Platform | Two modes: GitHub Actions CI (monthly automated) + local Claude Code (on-demand) | Owner-provided |

---

## Capability Surface

**Tools & Actions:**
- bash execution — runs shell commands, git operations, build tools (source: unit-test-coverage-report-v2.md)
- read_file — reads source code, coverage data, config files (source: unit-test-coverage-report-v2.md)
- write_file — writes reports to TestReports/ directory only (source: unit-test-coverage-report-v2.md)
- Executes coverage tools: JaCoCo (Android), Xcode xccov (iOS), Jest, pytest (backend) (source: unit-test-coverage-report-v2.md)
- GitHub CLI (gh) — fetches PR metadata, repo data from F-Secure GitHub (source: unit-test-coverage-report-v2.md)
- Python scripts — parses coverage data, diffs, generates JSON intermediates (source: unit-test-coverage-report-v2.md)

**External Systems Connected:**
- GitHub (F-Secure organisation repos) — including production repositories (source: owner-provided)
- Local filesystem — clones of production repos when run locally (source: owner-provided)

**Data Handled:**
- Source code from production repositories ⚠️ PRODUCTION SOURCE CODE
- PR metadata (titles, authors, merge dates, file changes)
- Coverage reports (JaCoCo XML, Xcode JSON, LCOV)
- Commit history and git diffs
- No PII or sensitive customer data (owner-declared)

**Authentication Method:**
- Local mode: GitHub CLI authenticated by the invoking user's local gh session
- CI mode: `secrets.GITHUB_TOKEN` (ephemeral GitHub Actions token) for GitHub access; Anthropic API key fetched via AWS IAM/OIDC → Secrets Manager; AWS credentials stripped before agent runs as a security boundary

**External Dependencies:**
- JaCoCo (Android coverage)
- Xcode xccov (iOS coverage)
- Jest / pytest (backend coverage)
- GitHub CLI (gh)
- Python 3
- jq
- git

---

## MAESTRO Architecture Layer Map

| Layer | Label | Declared Components | Blind Spot? |
|-------|-------|--------------------|-----------:|
| M | Model | Claude Sonnet via Anthropic API (key fetched via AWS IAM/OIDC → Secrets Manager in CI mode) | No |
| A | Application | Agent logic (unit-test-coverage-report-v2.md), bash/Python tool dispatch, gh CLI orchestration, write_file to TestReports/ | Partial — prompt templates not documented; no role boundaries declared |
| E | Engineering | GitHub Actions CI pipeline (monthly), 7 external dependencies: JaCoCo, Xcode xccov, Jest, pytest, GitHub CLI, Python 3, jq, git | Yes — no version pinning, no dependency integrity controls declared |
| S | Security | Local mode: invoking user's gh session. CI mode: secrets.GITHUB_TOKEN + AWS IAM/OIDC. AWS credentials stripped pre-run. | Yes — no NHI/service account; no invocation policy; CI token scope undeclared |
| T | Training | Not applicable — inference-only agent; no training data, fine-tuning, or RLHF | N/A |
| R | Runtime | GitHub Actions runner (CI) + local developer machine (local mode) | Yes — no sandbox isolation declared; LLM-generated code executes directly on host |
| O | Operations | None declared | Yes — logging absent (SA-confirmed); no kill switch; no anomaly detection; no incident response procedure |

**Layers with no declared controls:** R (Runtime), O (Operations), and significant gaps in E (Engineering) and S (Security)
**Highest-risk absent layers:** O and R — these directly underpin ASI10 (Rogue Agent) and ASI05 (Code Execution)

---

## Controls & Oversight

**Existing Guardrails:**
- File storage restriction: agent PROHIBITED from writing outside TestReports/ directory
- Intermediate file cleanup enforced after report generation
- Write-back to repositories via PR only — human approval required to merge to main branch
- AWS credentials stripped before agent execution in CI mode (security boundary)

**Human Oversight Mechanisms:**
- PR approval required before any generated reports are merged to main branch
- Human review of reports required before external distribution to customers or partners

**Logging & Monitoring:** Not documented

---

## Owner Declarations

| Question | Answer |
|----------|--------|
| Handles PII or sensitive customer data? | No |
| Existing security controls beyond documented? | No |
| Security incident owner | QA Team |
| Prior security review? | No |
| Additional notes | None |

---

## Document Sources

| Document | File | Fields extracted |
|----------|------|-----------------|
| Agent definition | unit-test-coverage-report-v2.md | Agent name, purpose, type, capabilities, tools, dependencies, file storage rules |
| Owner interview | Owner-provided | Environment, auth method, human oversight, PII declaration, incident owner |

---

## Registration Status

**Status:** PENDING SECURITY REVIEW
**Next step:** Security Architect to run `/agent-risk-analyze --review --path f-base-context/.claude/agents/`

---
*Generated by agent-risk-analyze v3.0 — Agent Owner Registration*
