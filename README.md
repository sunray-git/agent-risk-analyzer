# Agent Risk Analyzer

A Claude Code slash command (`/agent-risk-analyze`) that enforces a structured, adversarial security gate before any AI agent is deployed in an organization.

Built on **OWASP Agentic Top 10 (2026)**, **MAESTRO**, and **MITRE ATLAS v2026.07**.

---

## What It Does

Organizations building and deploying AI agents face a new class of security risks — prompt injection, tool misuse, rogue agents, supply chain compromise. This skill brings a repeatable, structured risk assessment process to that problem.

Two roles. Two modes. One gate.

```
/agent-risk-analyze --register --path /path/to/agent/directory
/agent-risk-analyze --review   --path /path/to/agent/directory
```

| Mode | Who runs it | What it does |
|------|-------------|--------------|
| `--register` | Agent Owner (engineer, PM) | Reads agent docs, extracts 14-field profile, probes for gaps, writes registration record |
| `--review` | Security Architect | Adversarial two-stage review — challenges the registration before scoring, produces gate decision |

---

## Two-Stage Review (--review)

**Stage 1 — Adversarial Challenge**

The skill reads the registration record and applies 5 adversarial lenses to every declared field:
1. Is this declaration accurate?
2. What was not declared that should have been?
3. What did the owner not know to declare (blind spots)?
4. Do different parts of the registration contradict each other?
5. What is absent that you would expect for an agent of this type?

Challenges are prioritized P0 / P1 / P2 and presented to the SA for resolution before any scoring begins.

**Stage 2 — Scoring & Report**

After all P0 challenges are resolved, the skill scores ASI01–ASI10 using `Likelihood × Impact` with an environment modifier (prod cap=5, non-prod cap=3). Produces a markdown report with terminal summary and gate decision.

---

## Risk Coverage — OWASP Agentic Top 10

| ASI | Risk | Included if |
|-----|------|-------------|
| ASI01 | Goal Hijack | Agent consumes any external content |
| ASI02 | Tool Misuse | Any tools or action capabilities declared |
| ASI03 | Identity & Privilege Abuse | Authenticates to any downstream system |
| ASI04 | Agentic Supply Chain | External dependencies declared |
| ASI05 | Unexpected Code Execution | LLM-based OR code execution declared |
| ASI06 | Memory & Context Poisoning | Persistent storage, RAG, or memory write |
| ASI07 | Inter-Agent Comms | Multi-agent topology declared |
| ASI08 | Cascading Failures | Multi-agent OR critical automated pipeline |
| ASI09 | Human-Agent Trust | Outputs that humans act on |
| ASI10 | Rogue Agent | Autonomous actions without full human oversight |

---

## Gate Decision Logic

| Outcome | Condition |
|---------|-----------|
| 🚫 BLOCKED | One or more CRITICAL findings (score 20–25) |
| ⚠️ CONDITIONAL | One or more HIGH findings (score 13–19), no CRITICAL |
| ✅ APPROVED | All findings MEDIUM or below |

---

## Installation

This is a Claude Code slash command. Place the skill file in your global commands directory:

```bash
cp agent-risk-analyze.md ~/.claude/commands/agent-risk-analyze.md
```

Then invoke from any Claude Code session:

```
/agent-risk-analyze --register --path /path/to/agent/directory
/agent-risk-analyze --review   --path /path/to/agent/directory
```

---

## Files

| File | Description |
|------|-------------|
| `agent-risk-analyze.md` | The Claude Code skill (v4.0) |
| `agent-risk-analyze-architecture.md` | Architecture and flow diagrams (Mermaid) |
| `samples/agent-registration.md` | Example registration record — unit-test-coverage-report-v2 |
| `samples/security-risk-report-sample-v4.md` | Example v4.0 adversarial risk report (9 CRITICAL — BLOCKED) |

---

## Framework References

- [OWASP Agentic Top 10 (2026)](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [MITRE ATLAS v2026.07](https://atlas.mitre.org/)
- [NIST AI RMF Agentic Profile](https://www.nist.gov/artificial-intelligence)
- MAESTRO 7-layer AI architecture model

---

## Roadmap

- **Phase 2:** Migrate to Claude Agent SDK — true multi-agent architecture with one specialist agent per ASI running in parallel, consolidated by a report orchestrator
- **Phase 2:** Guardrail prescription engine — after BLOCKED/CONDITIONAL gate, prescribe specific guardrails mapped to each finding

---

*v4.0 — adversarial review mode*
