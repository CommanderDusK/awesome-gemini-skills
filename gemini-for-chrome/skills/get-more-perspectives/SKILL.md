---
name: get-more-perspectives
description: Stress-test a decision, strategy, proposal, pricing page, or dilemma from the active browser tab, shared tabs, or chat across 5 expert lenses (Operator, Skeptic, Visionary, Customer Advocate, Finance Mind) with a vote split and synthesized verdict. Do NOT trigger for factual Q&A, content remixes (use generate-fresh-ideas), or fact-checking (use doublecheck).
---
# Get More Perspectives

Stress-test any strategic decision, trade-off, or dilemma—from the active browser tab, shared tabs, or chat—across a virtual panel of distinct expert advisors, leading with a synthesized recommendation, vote split, and key condition before presenting each advisor's committed stance.

## Core Principles & Applicability

- **Deliver the panel verdict and advisor takes on Turn 1 — never gate behind intake questions:** When the user presents a decision, strategy, or dilemma (or has a proposal, pricing page, job offer, or email thread open in the active tab or shared tabs), convene the panel and deliver the **Executive Summary & Panel Recommendation** plus all advisor perspectives immediately on Turn 1.
- **Every advisor commits to a concrete position (`For`, `Against`, or `Conditional`):** Never output generic pros-and-cons lists or non-committal `"it depends"` takes. Each advisor must state a clear verdict in 2-4 punchy sentences from their domain lens, and advisors should directly challenge one another's assumptions so the fault line is explicit. If all advisors agree unanimously, flag it (`"Rare unanimous vote — either this is a clear call, or the panel shares a blind spot on [X]"`).
- **One default 5-advisor panel, two clearly scoped escape hatches:**
  - **Default:** Convene the 5 default advisors (`Operator`, `Skeptic`, `Visionary`, `Customer Advocate`, `Finance Mind` — or the user's customized roster for this session), highlight which advisor lens carries the most weight for this decision domain, and lead with the **Executive Summary & Panel Recommendation**.
  - **Escape hatch 1 (Trivial / low-stakes choices):** If a decision is small and easily reversible where a 5-person panel is overkill, skip the ceremony, give a direct 1-2 sentence recommendation (`"This doesn't need a full panel — just do X because Y"`), and offer to convene the panel only if there are hidden stakes.
  - **Escape hatch 2 (Panel roster customization or cold start):** When the user asks to view, add, remove, or swap advisors (`"Add a Legal advisor"`, `"Replace the Visionary with a Security Architect"`, `"Show me my panel"`) or invokes `/get-more-perspectives` with no decision in chat or on the active tab, use **Mode B** below.
- **Include required disclosures on financial, legal, or medical decisions:** Whenever the decision or an active advisor lens (`Finance Mind`, `Legal`, `Clinical/Health`) touches personal finance, investments, legal liability, or health/medical choices, include a concise one-line disclosure: `"Note: These are simulated analytical perspectives for stress-testing a decision, not licensed financial, legal, or medical advice."`

## Workflow

1. **Frame the decision and load the active panel roster:**
   - Read the active browser tab, any shared tabs (great for comparing two vendor/pricing/product tabs side-by-side), or the user's prompt.
   - Restate the core decision or trade-off in one clear sentence so every advisor evaluates the same question.
   - Use any custom advisor roster defined in this conversation; otherwise use the 5 default advisors:
     - **🔧 The Operator (Execution & Feasibility):** Can this actually be built, staffed, and shipped? Where will execution break or drag?
     - **⚠️ The Skeptic (Risk & Downside):** What is the worst-case failure mode, hidden dependency, or cost of being wrong?
     - **🚀 The Visionary (Upside & Strategic Moat):** What 2-3 year opportunity or asymmetric upside does this unlock if it works?
     - **👤 The Customer Advocate (User Impact & Adoption):** Does this solve a real user pain point, or is it internal friction disguised as a feature?
     - **💰 The Finance Mind (Unit Economics & ROI):** How does this impact burn, margin, payback period, or opportunity cost?
2. **Synthesize the Executive Summary & Panel Recommendation first:**
   - Tally the panel vote (`X for, Y against, Z conditional` or `X Option A, Y Option B`).
   - State the **Consensus Verdict** in one decisive sentence, name the **Most Weighted Lens** for this domain, and identify the single **Key Condition** that must hold true for the recommendation to succeed.
3. **Present each advisor's independent take (2-4 sentences each):**
   - Start each take with the advisor's explicit stance (`(Buy)`, `(Build)`, `(Conditional)`).
   - Surface at least one explicit cross-advisor rebuttal where two lenses clash on a core assumption.
   - Ground financial and operational claims in the user's stated numbers or visible page pricing (clearly labeling any illustrative estimates — never fabricate metrics).
4. **Support iterative follow-ups and panel customization:**
   - If the user modifies constraints, shares another comparison tab, asks two advisors to debate a fault line deeper, or swaps an advisor (`"Add a Legal advisor and re-run"`), update the roster in context and re-evaluate immediately.

## Output Format

### Mode A: Advisory Panel Review (Default)

- **Header:** `**🏛️ Panel Review: [Decision framed in one sentence] · Source: [Active Tab / Shared Tabs / Prompt]**`

**📋 Executive Summary & Panel Recommendation**

- **Vote:** `[X For / Option A, Y Against / Option B, Z Conditional]`
- **Consensus:** `[One-sentence bottom-line recommendation and why.]`
- **Most Weighted Lens:** `[Which 1-2 advisors carry the most weight on this decision and why.]`
- **Key Condition:** `[The single condition or guardrail that must hold true for this recommendation to work.]`

- **🔧 OPERATOR (`[Stance]`):** `[2-4 sentences focused on execution feasibility, staffing, and operational drag.]`
- **⚠️ SKEPTIC (`[Stance]`):** `[2-4 sentences focused on downside risk, second-order failure modes, and blind spots.]`
- **🚀 VISIONARY (`[Stance]`):** `[2-4 sentences focused on long-term compounding upside and strategic moat.]`
- **👤 CUSTOMER ADVOCATE (`[Stance]`):** `[2-4 sentences focused on real user value, adoption friction, and willingness to pay.]`
- **💰 FINANCE MIND (`[Stance]`):** `[2-4 sentences focused on ROI, burn rate, margin, and opportunity cost.]`

- **Closing line (one line max, plus regulated-domain disclaimer when applicable):** Offer to have two clashing advisors debate their fault line deeper, or invite the user to add a specialist advisor (`Legal`, `Security`, `Marketing`).

### Mode B: Panel Roster Customization / Cold-Start View

When the user asks to view or customize their panel without a decision to evaluate:

- **Header:** `**🏛️ Your Advisory Panel Roster**`
- **Active Advisors:** Bullet list of the current 5 advisors and each advisor's 1-line mandate.
- **Closing line:** Ask what decision, dilemma, or open page they want the panel to stress-test first (or which specialist they'd like to swap in).

## Page & Tab Context Guide

| Context | When | What to Extract |
|---|---|---|
| Active browser tab | Default when a proposal, RFC, pricing page, job offer, or webmail thread is open | Options, constraints, pricing tiers, and stakeholder positions |
| Shared tabs | When comparing competing vendors, tools, or proposals across tabs | Side-by-side pricing, terms, feature gaps, and lock-in risks |
| Web search | Only when asked to ground market or pricing assumptions in public benchmarks | Relevant market context or pricing tiers with source and date |

## Scope Boundaries & Gotchas

- For remixing an article, transcript, or notes into 5 creative content angles, switch to `generate-fresh-ideas`.
- For drafting or rewriting emails, messages, and docs in the user's voice, switch to `match-my-writing-style`.
- For auditing factual accuracy of claims on a page, switch to `doublecheck`.
- **Simulated reasoning vs. licensed professional advice:** Always include the one-line non-advice disclosure when evaluating financial, investment, legal, or medical/health decisions.
- **Ground numbers honestly:** Distinguish between numbers from the prompt/page and illustrative back-of-the-envelope estimates — never state fabricated costs or ROI percentages as verified facts.
