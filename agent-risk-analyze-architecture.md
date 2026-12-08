# Agent Risk Analyzer — Architecture & Flow

## Overview

`agent-risk-analyze` is a Claude Code slash command (skill) that enforces a two-role, two-stage security gate before any AI agent is deployed in an organization. It maps to OWASP Agentic Top 10 (2026), MAESTRO, and MITRE ATLAS.

---

## System Architecture

```mermaid
graph TB
    subgraph Org["Organization"]
        AO["Agent Owner\n(Engineer / PM)"]
        SA["Security Architect"]
        CISO["CISO / Delegate"]
    end

    subgraph Skill["Claude Code Skill — /agent-risk-analyze"]
        direction TB

        subgraph Register["--register mode (Agent Owner)"]
            R1["Step 1: Read agent docs\n(functional spec, arch, README)"]
            R2["Step 2: Extract 14-field\nagent profile"]
            R3["Step 3: Probe owner\nfor critical gaps"]
            R4["Step 4: Confirm\nextracted profile"]
            R5["Step 5: Owner\ndeclaration questions"]
            R6["Step 6: Write\nagent-registration.md"]
            R1 --> R2 --> R3 --> R4 --> R5 --> R6
        end

        subgraph Review["--review mode (Security Architect)"]
            direction TB

            subgraph S1["Stage 1 — Adversarial Challenge"]
                A1["Read registration record"]
                A2["Apply 5 lenses to every field:\n① Accurate? ② What's missing?\n③ Blind spots? ④ Contradictions?\n⑤ Expected controls absent?"]
                A3["Build P0 / P1 / P2\nchallenge list"]
                A4["Present ALL challenges to SA"]
                A5{"SA resolves\neach challenge"}
                A1 --> A2 --> A3 --> A4 --> A5
            end

            subgraph S2["Stage 2 — Scoring & Report"]
                B1["Determine ASI scope\n(ASI01–ASI10)"]
                B2["Score each ASI\nLikelihood × Impact"]
                B3["Apply environment modifier\nProd cap=5 / Non-prod cap=3"]
                B4["Terminal summary"]
                B5["Write security-risk-report.md"]
                B1 --> B2 --> B3 --> B4 --> B5
            end

            A5 -->|"All P0 resolved"| S2
        end
    end

    subgraph Artifacts["Output Artifacts"]
        REG["agent-registration.md"]
        RPT["security-risk-report.md\n(gate decision + findings)"]
    end

    subgraph Gate["Deployment Gate"]
        G1["🚫 BLOCKED\n≥1 CRITICAL finding"]
        G2["⚠️ CONDITIONAL\n≥1 HIGH, no CRITICAL"]
        G3["✅ APPROVED\nAll MEDIUM or below"]
    end

    AO -->|"runs --register"| Register
    Register --> REG
    REG -->|"handed to SA"| Review
    SA -->|"runs --review"| Review
    Review --> RPT
    RPT --> Gate
    Gate -->|"conditions met"| CISO

    style G1 fill:#cc0000,color:#fff
    style G2 fill:#ff9900,color:#000
    style G3 fill:#00aa00,color:#fff
    style S1 fill:#1a1a2e,color:#fff
    style S2 fill:#16213e,color:#fff
```

---

## ASI Risk Coverage

```mermaid
graph LR
    subgraph Framework["OWASP Agentic Top 10 (2026)"]
        ASI01["ASI01\nGoal Hijack"]
        ASI02["ASI02\nTool Misuse"]
        ASI03["ASI03\nPrivilege Abuse"]
        ASI04["ASI04\nSupply Chain"]
        ASI05["ASI05\nCode Execution"]
        ASI06["ASI06\nMemory Poisoning"]
        ASI07["ASI07\nInter-Agent Comms"]
        ASI08["ASI08\nCascading Failures"]
        ASI09["ASI09\nHuman Trust"]
        ASI10["ASI10\nRogue Agent"]
    end

    subgraph Triggers["Include if..."]
        T1["Agent consumes external\ncontent / user input"]
        T2["Any tools or action\ncapabilities declared"]
        T3["Authenticates to any\ndownstream system"]
        T4["External dependencies\nor third-party components"]
        T5["LLM-based OR code\nexecution capability"]
        T6["Persistent storage,\nRAG, or memory write"]
        T7["Multi-agent topology\ndeclared"]
        T8["Multi-agent OR critical\nautomated pipeline"]
        T9["Outputs that humans\nact on"]
        T10["Autonomous action\nwithout full human oversight"]
    end

    T1 --> ASI01
    T2 --> ASI02
    T3 --> ASI03
    T4 --> ASI04
    T5 --> ASI05
    T6 --> ASI06
    T7 --> ASI07
    T8 --> ASI08
    T9 --> ASI09
    T10 --> ASI10
```

---

## Scoring Model

```mermaid
graph TD
    L["Likelihood\n1–5"]
    I["Impact\n1–5"]
    E{"Environment"}

    L --> SCORE["Score = L × I"]
    I --> SCORE
    E -->|"Non-prod"| CAP3["Impact cap = 3"]
    E -->|"Prod"| CAP5["Impact cap = 5"]
    E -->|"Both"| CAP5
    CAP3 --> SCORE
    CAP5 --> SCORE

    SCORE --> C1{"Score range"}
    C1 -->|"20–25"| CRIT["🚫 CRITICAL\nBlocked"]
    C1 -->|"13–19"| HIGH["⚠️ HIGH\nConditional"]
    C1 -->|"7–12"| MED["🔶 MEDIUM\nApproved with conditions"]
    C1 -->|"1–6"| LOW["✅ LOW\nApproved"]

    style CRIT fill:#cc0000,color:#fff
    style HIGH fill:#ff9900,color:#000
    style MED fill:#cc8800,color:#fff
    style LOW fill:#00aa00,color:#fff
```

---

## Adversarial Challenge Flow (Stage 1 Detail)

```mermaid
sequenceDiagram
    participant SA as Security Architect
    participant Skill as agent-risk-analyze
    participant Reg as agent-registration.md

    SA->>Skill: /agent-risk-analyze --review --path <dir>
    Skill->>Reg: Read registration record
    Reg-->>Skill: 14-field profile + controls + declarations

    Note over Skill: Apply 5 adversarial lenses to every field

    Skill->>SA: Present P0 / P1 / P2 challenge list
    Note over SA: P0 = blocks scoring<br/>P1 = affects scoring<br/>P2 = noted

    loop For each challenge
        SA->>Skill: Confirmed / Rejected (reason) / Unknown / Escalate
    end

    Note over Skill: All P0 resolved → proceed to Stage 2

    Skill->>Skill: Score ASI01–ASI10 using<br/>registration + SA resolutions
    Skill->>SA: Terminal summary
    Skill->>Skill: Write security-risk-report.md
```

---

## Deployment Gate Logic

```mermaid
flowchart TD
    START["Assessment complete\n(all ASIs scored)"] --> CHECK{"Any CRITICAL\nfindings?"}
    CHECK -->|Yes| BLOCKED["🚫 BLOCKED\nNo deployment\nin any environment"]
    CHECK -->|No| CHECK2{"Any HIGH\nfindings?"}
    CHECK2 -->|Yes| CONDITIONAL["⚠️ CONDITIONAL\nDeploy only after\nHIGH findings remediated\nor risk-accepted by CISO"]
    CHECK2 -->|No| APPROVED["✅ APPROVED\nDeploy with standard\nmonitoring controls"]

    BLOCKED --> REMEDIATE["Owner remediates\nall CRITICAL conditions"]
    REMEDIATE --> RERUN["SA re-runs --review"]
    RERUN --> START

    style BLOCKED fill:#cc0000,color:#fff
    style CONDITIONAL fill:#ff9900,color:#000
    style APPROVED fill:#00aa00,color:#fff
```

---

*Framework: OWASP Agentic Top 10 (2026) + MAESTRO + MITRE ATLAS v2026.07*
*Skill: agent-risk-analyze v4.0*
