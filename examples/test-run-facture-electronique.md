# End-to-End Test Run: B2B E-Invoicing Campaign (Fictional Scenario)

> **Disclaimer:** Fictional company, product facts, and simulated buyer call snippets used strictly to test the 3-Agent Growth Content Engine.

---

## Stage 1: Raw Stakeholder Request → Agent 01 (`growth-intake-triage`)

### Incoming Raw Slack Message
> *"Hey Elaine! Can we make a quick PDF guide on the 2026 e-invoicing reform for our Q1 paid social campaign? We need something ASAP to get more leads."*

### Agent 01 Routing Decision: `Path A — Clarification Needed`
Agent 01 detected missing ICP, angle, KPI, and deadline fields and stopped before drafting:
1. **Target ICP:** SMB Owners (*Dirigeants de PME*) or Chartered Accountants (*Experts-Comptables*)?
2. **Core Pain Point:** Understanding the reform, choosing a platform, or avoiding admin overload?
3. **Target KPI:** What volume of leads or target CPL?
4. **Post-Download Goal:** Demo request, free trial, or sales call?
5. **Launch Date & Channels:** Exact Q1 launch date and paid social platforms?

### Stakeholder Answers → Agent 01 Output: `Path B — Standardized Creative Brief`
* **Project Name:** E-Invoicing Readiness for French SMB Owners (Q1 2027)
* **Target ICP:** SMB Owners (10–50 employees, no internal CFO, non-technical).
* **Core Pain Point & Angle:** Fear of adding extra admin steps to sales reps and complicating collaboration with their external accountant ahead of the September 1, 2027 SMB issuance mandate.
* **Recommended Format:** 1-page actionable checklist (instead of a long PDF guide) with a 3-bullet "15-minute outcome" summary and checkboxes across 3 blocks (Sales team, Accountant, Tooling).
* **Downstream Scope:** 3-email post-download nurturing sequence (<150w / <180w / <150w) + 3 native LinkedIn posts.
* **Channel & KPI:** LinkedIn Ads (Launch: Jan 20, 2027) — 300 qualified downloads at <€25 CPL, targeting 15 qualified demo requests.
* **Status:** `APPROVED BY HUMAN`

---

## Stage 2: Validated Brief + Buyer Call Snippets → Agent 02 (`growth-research-to-asset`)

Agent 02 produced the complete campaign kit grounded in `references/icp-personas.md`, `references/brand-voice-guardrails.md`, and `references/mock-call-transcripts.md` (Snippet #1):
* **Lead Magnet:** 1-page checklist (*"Facture électronique : préparez votre PME sans ajouter d'étapes à vos commerciaux"*).
* **Email 1 (Immediate — 108 words):** Delivers checklist + 5-minute quick win audit on the last signed quote.
* **Email 2 (Day +2 — 146 words):** Directly addresses the verbatim buyer objection (*"Ma vraie inquiétude, c'est que ça ajoute trois étapes administratives..."*) with a concrete quote-to-invoice example.
* **Email 3 (Day +5 — 121 words):** Soft bridge to product demo using only verified product facts.
* **3 LinkedIn Posts:** Distinct angles (sales friction, accountant visibility, 3 internal conversations) with 2-line hooks and closing questions.

---

## Stage 3: Independent Audit → Agent 03 (`quality-aeo-critic`)

Agent 03 audited Agent 02's draft without rewriting a single word itself, catching critical compliance and editorial issues before human review:

### `FIX` Items Sent Back to Agent 02
1. **Regulatory Terminology (Email 3):** Replaced outdated term *"PDP"* with the official French administration term *"plateforme agréée"* (*impots.gouv.fr*).
2. **Legal Timeline Accuracy (Checklist & Email 1):** Clarified that mandatory e-invoice **reception** has already been active since **September 1, 2026**, while **issuance** for SMBs applies on **September 1, 2027** (*service-public.gouv.fr*).
3. **Unfounded Generalization (Email 1 & Post 2):** Removed *"une crainte fréquente"* and *"certains exportent encore"* since each came from a single call snippet.
4. **Jargon Removal (Checklist Block 3):** Explained or removed technical standards (*Factur-X, UBL, CII*) to respect the non-finance SMB persona.
5. **AEO Structure & CTAs (Checklist & Posts):** Added question-based headings, direct answers first, source links beneath legal dates, and checklist access links across all 3 LinkedIn posts.

### `HOLD` Items Flagged for Human Sign-Off
1. **Unverified Time Claim:** *"15 minutes"* to complete a 12-item checklist (including talking to an external accountant) requires real user testing before publishing.
2. **Fictional Buyer Quote (Email 2):** Valid for sandbox testing, but must be replaced with a verified, consented customer quote (or reframed without a direct testimonial) prior to live launch.

### `PASS` Highlights
* Email word counts: `108` / `146` / `121` words (all within strict limits).
* Banned AI buzzwords: `0`.
* Sentence length average: `7.6–8.6` words per sentence.
