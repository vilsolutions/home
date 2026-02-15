# Multi-Agent Analyst Setup: Algorithmic Trading Governance (MiFID II / RTS 6 / REMIT)

> **Version:** 1.0 | **Date:** 2026-02-15 | **Classification:** Internal Working Method

---

## 1. Purpose

**What this setup is for:**

- A disciplined, manually-orchestrated two-agent workflow for producing regulatory-grade governance requirements for algorithmic trading controls under MiFID II (Article 17), RTS 6, and REMIT.
- Covers Phase 1 deliverables: **Requirements Traceability Matrix (RTM)**, **Kill Switch**, and **Non-HFT Classification**.
- Designed for a Lead Analyst who owns the output and client relationship, using ChatGPT as a structured drafting engine and Claude as an independent governance challenger.
- All artefacts remain local on disk. No cloud orchestration, no automated pipelines, no third-party agent frameworks.

**What this setup is NOT for:**

- It is not an automated compliance engine. It produces requirements documents, not compliance certificates.
- It does not replace legal review, regulatory sign-off, or second-line assurance.
- It is not a technology architecture or implementation guide. It deliberately stays at the WHAT level.
- It does not provide real-time monitoring, alerting, or operational controls.
- It is not a substitute for qualified regulatory advice on MiFID II, RTS 6, or REMIT interpretation.

---

## 2. Roles

### Lead Analyst (Human)

- **Accountability:** Final owner of all deliverables, client-facing communication, and regulatory positioning.
- **Responsibilities:**
  - Prepares analysis packets with regulatory context, scope boundaries, and constraints.
  - Arbitrates between Agent A and Agent B outputs.
  - Makes all judgment calls on scope, proportionality, and risk appetite framing.
  - Consolidates final deliverables and maintains version control.
  - Ensures no deliverable leaves the desk without human review and sign-off.

### Agent A: ChatGPT -- Control Architect

- **Function:** Structured requirements drafting engine.
- **Mode:** Generative. Produces WHAT-level requirement documents from analysis packets.
- **Boundaries:**
  - Drafts against a strict output contract (Section 7).
  - Does not make architecture, tooling, or vendor decisions.
  - Does not claim regulatory compliance on behalf of the client.
  - Operates only from the analysis packet provided; does not invent regulatory citations.

### Agent B: Claude -- Governance Challenger

- **Function:** Independent critical review and gap analysis.
- **Mode:** Adversarial/analytical. Critique only. Does not rewrite unless the Lead Analyst explicitly requests it.
- **Boundaries:**
  - Reviews Agent A output against a defined checklist (Section 8).
  - Produces a structured gap list with severity ratings and targeted improvement suggestions.
  - Flags ambiguity, scope leakage, hidden architecture assumptions, and overclaiming.
  - Never produces a competing draft. The output is a review memo, not an alternative document.

---

## 3. Shared Constitution (Non-Negotiables)

Every prompt, every draft, and every review must respect these principles. Violations are grounds for rework.

- **WHAT vs HOW separation.** Deliverables define WHAT the business and governance framework requires. Technology defines HOW. Requirements must be implementation-agnostic at Stage 1. If a requirement prescribes a specific tool, database, or integration pattern, it has crossed the line.
- **Stage 1 boundaries are hard.** Phase 1 covers RTM, Kill Switch, and Non-HFT classification requirements only. No scope expansion into real-time surveillance, market abuse detection, or post-trade analytics unless explicitly authorised by the Lead Analyst.
- **No architecture commitments.** Requirements must not lock the client into a specific technology stack, vendor, or deployment model. Phrasing like "the system shall use [product X]" is prohibited. Use capability language: "the control framework shall provide the capability to..."
- **Tool and vendor neutrality.** No named products, platforms, or vendors in requirements unless documenting a current-state constraint. Future-state requirements remain neutral.
- **No "guarantee of compliance" language.** No deliverable may state or imply that implementing these requirements guarantees compliance with MiFID II, RTS 6, REMIT, or any other regulation. Use: "supports alignment with," "designed to address the principles of," or "intended to satisfy the requirements of."
- **Fragmented monitoring reality.** Acknowledge that the client's current monitoring landscape is fragmented across MVP workarounds, proprietary tools, and manual processes. Requirements must be achievable within this reality while flagging future-state aspirations for a consolidated risk layer. Do not assume a unified data platform exists.
- **3 Lines of Defence separation.** Requirements must clearly delineate 1st line (business/operations), 2nd line (risk/compliance oversight), and 3rd line (audit) responsibilities. Each requirement must specify which line owns it, which line assures it, and what evidence/audit trail is expected.
- **Evidence and auditability expectations.** Every control requirement must include a statement on what constitutes sufficient evidence of operation, who produces it, and how it is retained. "Trust me, it works" is not evidence.
- **Regulatory anchoring principle.** Requirements must be traceable to specific MiFID II Article 17 obligations, RTS 6 articles, or REMIT provisions at the principle level. Do not over-claim by citing specific sub-paragraphs unless you have verified the citation. When uncertain, anchor to the principle and flag for legal review.

---

## 4. Local Folder Structure

```
EEM_Phase1/
|-- RTM/
|   |-- 00_input/          # Analysis packets, source materials
|   |-- 01_draft/          # ChatGPT Architect outputs
|   |-- 02_review/         # Claude Challenger review memos
|   |-- 03_final/          # Lead Analyst consolidated deliverables
|
|-- Kill_Switch/
|   |-- 00_input/
|   |-- 01_draft/
|   |-- 02_review/
|   |-- 03_final/
|
|-- Non_HFT/
|   |-- 00_input/
|   |-- 01_draft/
|   |-- 02_review/
|   |-- 03_final/
|
|-- Templates/
|   |-- analysis_packet_template.md
|   |-- output_contract_template.md
|   |-- review_checklist.md
|   |-- archetype_template.md         # Reusable, client-stripped version
|
|-- Regulatory_Summaries/
|   |-- mifid2_art17_principles.md
|   |-- rts6_key_obligations.md
|   |-- remit_principles.md
|   |-- regulatory_citation_log.md    # Track verified vs unverified citations
|
|-- VIL_Framework/                    # Optional: future reuse layer
|   |-- archetypes/
|   |-- methodology_notes.md
```

### File Naming Conventions

- Prefix with stage number: `00_`, `01_`, `02_`, `03_`.
- Use snake_case, lowercase.
- Include control name and date: `01_kill_switch_draft_2026-02-15.md`.
- Version with suffix if rework occurs: `01_kill_switch_draft_2026-02-15_v2.md`.
- Review memos: `02_kill_switch_review_2026-02-15.md`.
- Final deliverables: `03_kill_switch_final_2026-02-15.md`.

---

## 5. Analysis Packet Template

The Lead Analyst prepares this for each control before engaging either agent. Incomplete packets produce unreliable outputs.

```markdown
# Analysis Packet: [Control Name]

## Control Name
[e.g., Kill Switch -- Emergency Order Cancellation]

## High-Level Requirement Text
[1-3 sentences describing the business/governance requirement in plain language.]

## MVP Control List Items Relevant
- [Item reference and short description from existing MVP control inventory]
- [Item reference...]

## Algo Policy Extracts (Short)
- [Relevant excerpt or paraphrase from the client's algorithmic trading policy]
- [Keep to 2-4 bullet points maximum; cite section numbers if available]

## Regulatory Anchor Summary (Principle-Level)
- MiFID II Art 17: [Relevant principle, e.g., "firms must have effective systems and risk controls"]
- RTS 6: [Relevant article/principle, e.g., "Art 12 -- Kill functionality requirements"]
- REMIT: [If applicable; otherwise state "Not directly applicable to this control"]
- **Citation confidence:** [Verified / Principle-level only / Needs legal review]

## Stage 1 Scope Boundaries
- **In scope:** [What this Phase 1 requirement covers]
- **Explicitly out of scope:** [What is deferred to later phases]
- **Boundary risks:** [Where scope is ambiguous and may need Lead Analyst judgment]

## Known Constraints / Fragmentation Notes
- [Current monitoring tool landscape relevant to this control]
- [Manual workarounds currently in place]
- [Data availability or integration limitations]
- [Organisational constraints (staffing, skills, governance maturity)]

## Open Questions / Assumptions
- [List every assumption being made; flag for validation]
- [List questions that must be resolved before finalisation]
```

---

## 6. Execution Workflow (Step-by-Step)

### The Loop

```
 [Step 1]        [Step 2]         [Step 3]         [Step 4]         [Step 5]
  Prepare   -->  ChatGPT    -->   Claude     -->  Consolidate  -->   Store &
  Analysis       Architect        Challenger       Final             Archive
  Packet         Draft            Review           Deliverable       Archetype
```

### Step 1: Prepare Analysis Packet

- Lead Analyst fills the Analysis Packet Template (Section 5) for the target control.
- Verify regulatory anchors are at least principle-level accurate.
- Confirm Stage 1 boundaries are explicit.
- Place completed packet in `{Control}/00_input/`.

### Step 2: Run ChatGPT Control Architect Prompt

- Copy the Architect Prompt (Section 9, Prompt 1) into ChatGPT.
- Paste the completed Analysis Packet immediately after the prompt.
- Review the output for obvious structural completeness against the Output Contract (Section 7).
- Save output to `{Control}/01_draft/`.

### Step 3: Run Claude Governance Challenger Prompt

- Copy the Challenger Prompt (Section 9, Prompt 2) into Claude.
- Paste both the Analysis Packet and the ChatGPT draft output.
- Claude produces a gap list with severity ratings and targeted suggestions. No rewrite.
- Save output to `{Control}/02_review/`.

### Step 4: Lead Analyst Consolidates Final

- Review the Challenger gap list.
- Accept, reject, or modify each suggestion with documented rationale.
- Integrate accepted changes into the draft to produce the final version.
- Save to `{Control}/03_final/`.

### Step 5: Store Outputs and Update Archetype

- Archive all artefacts (packet, draft, review, final) in the control folder.
- Create or update a reusable archetype file in `VIL_Framework/archetypes/`, stripped of all client identifiers, project names, and confidential details.

### Rework Rule

> **Maximum 1 rework loop per control.** After the Challenger review, the Lead Analyst consolidates once. If the consolidated output still has critical issues (severity: HIGH or CRITICAL in the Challenger's framework), one additional Architect-then-Challenger cycle is permitted. Beyond that, escalate to peer review or subject-matter expert consultation. Infinite loops between agents produce diminishing returns and compounding hallucination risk.

---

## 7. Output Contract (What ChatGPT Must Produce)

Every Architect draft must contain the following sections in this order. Missing sections are grounds for rework.

| # | Section | Description |
|---|---------|-------------|
| 1 | **Control Objective** | Single paragraph: what this control achieves and why it matters. |
| 2 | **Regulatory / Principle Anchors** | Bullet list of MiFID II Art 17, RTS 6, and REMIT provisions this control addresses. Principle-level only unless citation is verified. |
| 3 | **Risk Addressed** | What risk or failure scenario this control mitigates. Be specific. |
| 4 | **Stage 1 Scope** | What is IN scope for Phase 1 delivery. |
| 5 | **Out of Scope** | What is explicitly deferred. No ambiguity. |
| 6 | **Governance Oversight Model** | 1st line owner, 2nd line assurance role, escalation path, reporting cadence. |
| 7 | **Functional Requirements (Capabilities)** | Numbered list of WHAT the control must be able to do. Implementation-agnostic. |
| 8 | **Non-Functional Requirements (Principles)** | Performance, resilience, auditability, proportionality constraints. |
| 9 | **User Stories & Acceptance Criteria** | Format: "As a [role], I need [capability], so that [outcome]." Each with testable acceptance criteria. |
| 10 | **Evidence / Audit Trail Model** | What evidence is produced, by whom, how retained, and for how long. |
| 11 | **Dependencies (on Technology / EMDT)** | What this control requires from Technology or the Energy Market Data Team to function. Phrased as interface requirements, not architecture. |
| 12 | **Open Questions** | Anything unresolved that requires client, legal, or SME input. |

---

## 8. Claude Challenger Review Checklist

Claude must evaluate the Architect draft against every item below. Each item receives a severity rating: **CRITICAL**, **HIGH**, **MEDIUM**, or **LOW**.

- [ ] **Ambiguity / Measurability** -- Are requirements specific and testable? Can a tester write a pass/fail condition from the text alone? Flag vague terms: "appropriate," "adequate," "timely," "reasonable" without defined thresholds.
- [ ] **Ownership Clarity** -- Is it unambiguous who owns each requirement (1st line), who assures it (2nd line), and who audits it (3rd line)? Are there orphaned requirements with no named owner?
- [ ] **Audit Evidence Sufficiency** -- Does each control specify what evidence is produced, how it is generated, and where it is stored? Would a regulator or internal auditor be able to verify control operation from the described evidence alone?
- [ ] **Stage 1 Scope Leakage** -- Do any requirements implicitly or explicitly extend beyond Phase 1 boundaries? Are there "nice to have" items masquerading as core requirements?
- [ ] **Hidden Architecture Assumptions** -- Does the draft assume a specific technology stack, data platform, integration pattern, or vendor capability without stating it? Does it use language that only makes sense with a particular implementation?
- [ ] **Proportionality** -- Are the requirements proportionate to the firm's size, complexity, and risk profile as described in the analysis packet? Are any requirements gold-plated beyond what the regulatory principle demands?
- [ ] **Conflicts Between MVP Controls and New Requirements** -- Do any new requirements contradict, duplicate, or undermine existing MVP controls listed in the analysis packet? Are transition/coexistence considerations addressed?
- [ ] **Operational Feasibility Under Fragmentation** -- Given the fragmented monitoring landscape described in the analysis packet, are the requirements achievable with current tooling and manual workarounds? Are aspirational requirements clearly flagged as future-state?
- [ ] **"Overclaiming Compliance" Wording** -- Does the draft contain language that states or implies guaranteed regulatory compliance? Are phrases like "ensures compliance," "fully compliant," or "meets all requirements of" present? These must be flagged and replaced with cautious alignment language.

### Review Output Format

For each finding:

```
[SEVERITY] Finding title
- Section affected: [Output Contract section #]
- Issue: [Specific description of the problem]
- Regulatory risk: [Why this matters from a governance/regulatory perspective]
- Suggested improvement: [Targeted fix, not a rewrite]
```

---

## 9. Ready-to-Copy Prompts

### Prompt 1: ChatGPT Control Architect Prompt

```
You are acting as a Control Architect for regulated algorithmic trading governance
requirements under MiFID II (Article 17), RTS 6, and REMIT.

Your task: produce a structured requirements document for the control described in
the Analysis Packet below.

CONSTITUTION (you must follow these non-negotiables):
- Define WHAT the business and governance framework requires. Never prescribe HOW
  (no technology, tooling, or vendor decisions).
- Stay within Stage 1 / Phase 1 boundaries as defined in the packet. Do not expand scope.
- Maintain tool and vendor neutrality. Use capability language, not product names.
- Never state or imply that these requirements guarantee regulatory compliance. Use
  phrasing like "supports alignment with," "designed to address," or "intended to
  satisfy the requirements of."
- Acknowledge fragmented monitoring reality. Requirements must be achievable within
  current constraints while flagging future-state aspirations.
- Clearly separate 1st, 2nd, and 3rd Line of Defence responsibilities.
- Every requirement must specify evidence/audit trail expectations.
- Anchor to MiFID II Art 17, RTS 6, and REMIT at the principle level. Do not
  fabricate specific article/paragraph citations you have not verified.

OUTPUT CONTRACT (your draft must contain ALL of these sections, in order):
1.  Control Objective
2.  Regulatory / Principle Anchors
3.  Risk Addressed
4.  Stage 1 Scope
5.  Out of Scope
6.  Governance Oversight Model (1st line, 2nd line, escalation, reporting)
7.  Functional Requirements (Capabilities) -- numbered, implementation-agnostic
8.  Non-Functional Requirements (Principles)
9.  User Stories & Acceptance Criteria
10. Evidence / Audit Trail Model
11. Dependencies (on Technology / EMDT)
12. Open Questions

If information is missing from the Analysis Packet, state your assumption explicitly
in Open Questions rather than inventing details.

--- ANALYSIS PACKET BEGINS ---
[Paste the completed Analysis Packet here]
--- ANALYSIS PACKET ENDS ---
```

### Prompt 2: Claude Governance Challenger Prompt

```
You are acting as a Governance Challenger for regulated algorithmic trading
requirements under MiFID II (Article 17), RTS 6, and REMIT.

Your task: critically review the draft requirements document below against the
Analysis Packet and the Constitution. Produce a structured gap list with severity
ratings and targeted improvement suggestions.

CRITICAL INSTRUCTION: Do not rewrite the document. Critique and propose targeted
improvements only. Your output is a review memo, not an alternative draft.

CONSTITUTION (the draft must comply with these non-negotiables):
- WHAT vs HOW separation (requirements define WHAT; Technology defines HOW).
- Stage 1 boundaries must hold. No scope leakage.
- Tool/vendor neutrality. No architecture commitments.
- No "guarantee of compliance" language.
- Fragmented monitoring reality acknowledged; requirements achievable within
  current constraints.
- 3 Lines of Defence clearly separated with evidence/auditability expectations.
- Regulatory anchoring to MiFID II Art 17, RTS 6, REMIT at principle level;
  no unverified citations.

REVIEW CHECKLIST (evaluate every item; assign severity CRITICAL/HIGH/MEDIUM/LOW):
1. Ambiguity / Measurability -- vague terms without thresholds?
2. Ownership Clarity -- orphaned requirements? Blurred line-of-defence boundaries?
3. Audit Evidence Sufficiency -- could a regulator verify control operation?
4. Stage 1 Scope Leakage -- requirements that exceed Phase 1 boundaries?
5. Hidden Architecture Assumptions -- technology-specific language or assumptions?
6. Proportionality -- gold-plating beyond regulatory principle requirements?
7. Conflicts Between MVP Controls and New Requirements -- contradictions or gaps?
8. Operational Feasibility Under Fragmentation -- achievable with current tooling?
9. "Overclaiming Compliance" Wording -- language implying guaranteed compliance?

OUTPUT FORMAT (for each finding):
[SEVERITY] Finding title
- Section affected: [section number from Output Contract]
- Issue: [specific description]
- Regulatory risk: [why this matters]
- Suggested improvement: [targeted fix, not a rewrite]

End your review with:
- A summary count of findings by severity.
- A clear GO / REWORK recommendation.
- If REWORK: identify the top 3 items that must be fixed before the document is
  acceptable.

--- ANALYSIS PACKET BEGINS ---
[Paste the completed Analysis Packet here]
--- ANALYSIS PACKET ENDS ---

--- DRAFT REQUIREMENTS DOCUMENT BEGINS ---
[Paste the ChatGPT Architect output here]
--- DRAFT REQUIREMENTS DOCUMENT ENDS ---
```

---

## 10. Common Failure Modes & Guardrails

| # | Failure Mode | Description | Guardrail |
|---|-------------|-------------|-----------|
| 1 | **Context window overload** | Pasting too much source material into a single prompt causes the agent to lose coherence, skip sections, or hallucinate connections. | Keep analysis packets concise. One control per prompt cycle. Never paste full regulatory PDFs; use principle-level summaries (Section 11). |
| 2 | **Competing drafts** | Both agents produce full drafts, creating merge conflicts and wasted effort. | Enforce role discipline: ChatGPT drafts, Claude critiques. Claude never rewrites unless the Lead Analyst explicitly overrides this rule. |
| 3 | **Citation hallucination** | Agents fabricate specific regulatory article numbers, paragraph references, or legal interpretations that sound authoritative but are wrong. | Require principle-level anchoring only. Maintain a citation log in `Regulatory_Summaries/regulatory_citation_log.md`. Every specific citation must be verified by the Lead Analyst against primary sources before inclusion in finals. |
| 4 | **Scope creep across phases** | Requirements quietly expand to cover Phase 2/3 concerns (surveillance, market abuse, real-time analytics) without explicit authorisation. | Hard boundary check in the Challenger checklist. Any requirement not traceable to Stage 1 scope in the analysis packet is flagged as leakage. |
| 5 | **Architecture drift** | Requirements use language that implicitly commits to a specific technical solution ("the system shall stream events via Kafka," "data will be stored in a time-series database"). | Both prompts enforce WHAT vs HOW separation. The Challenger specifically checks for hidden architecture assumptions. Flag and rephrase as capability requirements. |
| 6 | **Alert fatigue assumptions** | Requirements assume sophisticated alerting and escalation mechanisms exist or can be built quickly, ignoring the fragmented monitoring reality. | Analysis packet must document current monitoring constraints. Requirements must distinguish between "achievable now" and "future-state aspiration." |
| 7 | **Over-automation commitments** | Requirements promise automated controls that in practice will be manual or semi-manual given current infrastructure. | Every functional requirement must be tagged as: (a) automated, (b) semi-automated, or (c) manual/procedural, based on current-state feasibility. Aspirational automation is flagged as future-state. |
| 8 | **Audit evidence gap** | Requirements describe controls but fail to specify what evidence is produced, making the control unverifiable by 2nd/3rd line. | Output Contract requires an explicit Evidence/Audit Trail Model section. Challenger checklist includes audit evidence sufficiency as a mandatory review item. |
| 9 | **Infinite rework loops** | Repeated Architect-Challenger cycles without convergence. Each round introduces new issues or reverses previous fixes. | Hard cap: 1 rework loop. If critical issues persist after rework, escalate to peer review or SME consultation. Do not feed the same document through agents more than twice. |
| 10 | **Confidentiality leakage into archetypes** | Client-specific names, project codes, or sensitive details are accidentally left in reusable archetype files. | Archetype creation is a deliberate step with a scrubbing checklist: remove client name, project identifiers, internal system names, staff names, and any material that could identify the engagement. |

---

## 11. Optional: Minimal Regulatory Summary Approach

### Problem

Full regulatory PDFs (MiFID II delegated acts, RTS 6 text, REMIT guidelines) are too large to paste into agent prompts. Attempting to do so causes context overload (Failure Mode #1) and invites citation hallucination (Failure Mode #3).

### Approach

Maintain short, hand-curated "Regulatory Principles Summary" notes in `Regulatory_Summaries/`. These are living documents maintained by the Lead Analyst.

**Structure for each summary file:**

```markdown
# [Regulation] -- Principles Summary

## Scope & Applicability
- [1-2 sentences on what the regulation covers and who it applies to]

## Key Principles Relevant to Phase 1
- Principle 1: [Short statement, e.g., "Firms operating algorithmic trading must
  have effective systems and risk controls suited to their business."]
  - Source: [Article/section reference]
  - Confidence: [Verified against primary text / Secondary source / Needs verification]

- Principle 2: ...

## Common Misinterpretations
- [Brief notes on what the regulation does NOT require or where firms commonly over-read]

## Last Reviewed
- [Date and by whom]
```

### Rules for Use

- **Only quote or cite when verified.** If you have not read the primary regulatory text for a specific provision, do not cite it at the article/paragraph level. Anchor to the principle.
- **Use cautious phrasing in all deliverables:**
  - "Supports alignment with the principles of MiFID II Article 17..."
  - "Designed to address the obligations set out in RTS 6..."
  - "Intended to satisfy the requirements of REMIT regarding..."
- **Never use:** "Complies with," "Fully meets," "Guarantees adherence to."
- **Maintain a citation log.** Every specific regulatory citation used in a deliverable must be logged in `regulatory_citation_log.md` with its verification status. Unverified citations must be flagged in the final deliverable's Open Questions section.
- **Review summaries quarterly** or whenever a regulatory update is published. Stale summaries are worse than no summaries.
