# B2B Growth Content Agents 🧪

A modular, human-in-the-loop **3-Agent Growth Content Engine** designed for B2B SaaS & Fintech acquisition loops—packaged as reusable `SKILL.md` files with structured Context Layers and Pass/Fail Evals.

Built by **Elaine Nava** · [elainenavapro.fr](https://elainenavapro.fr)

---

### 💡 Philosophy
> *"Production is free. Ideas, context layers, and editorial judgment are what create leverage."*

Most AI content workflows fail because they jump straight from a vague prompt to generic copy. This architecture separates **scoping**, **grounded creation**, and **independent verification**—with explicit human checkpoints between every stage.

---

### ⚙️ System Architecture

```mermaid
flowchart LR
    A[Raw Growth Request] --> B[Agent 01: Intake & Triage]
    B -->|Missing Info?| C[Asks 3-5 Clarifying Questions]
    C --> B
    B -->|Validated| D[Standardized Creative Brief]
    D --> E{Human Sign-Off}
    F[(Context Layer: ICPs, Brand Voice, Mock Buyer Calls)] --> E
    E --> G[Agent 02: Research-to-Asset]
    G --> H[Lead Magnet + 3-Email Loop + 3 Social Posts]
    H --> I[Agent 03: Quality, Fact-Check & AEO Critic]
    I -->|Unverified Claim| J[HOLD / FIX Report]
    J -->|Revises Copy| G
    I -->|All Checks Pass| K{Final Human Approval}
```

---

### 📂 Repository Structure

```text
b2b-growth-content-agents/
├── README.md
├── references/                    # Shared Context Layer (100% fictional test data)
│   ├── icp-personas.md            # Target buyer profiles (SMB Owners & Accountants)
│   ├── brand-voice-guardrails.md  # Editorial rules & banned AI filler
│   ├── aeo-citability-rules.md    # Formatting for AI search engines (AEO/SEO)
│   └── mock-call-transcripts.md   # Simulated buyer objections & pain points
├── skills/                        # Reusable XML-structured Agent Skills
│   ├── 01-intake-triage/SKILL.md
│   ├── 02-research-to-asset/SKILL.md
│   └── 03-quality-aeo-critic/SKILL.md
├── evals/                         # Pass/Fail evaluation checklists
└── examples/                      # End-to-end test runs
```

---

### 🚀 Quick Start
1. Open **Claude Projects** (or your internal agent workspace such as **Dust**).
2. Upload the files from `/references` as your **Project Knowledge** (Context Layer).
3. Paste the desired `SKILL.md` into your **System Instructions** and run your first prompt.
