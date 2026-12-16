# Full Verification Pipeline & Compressed Report

Consult this bundled reference when running **One-Shot Mode** or when the user explicitly requests a **full report**.

## Three-Layer Verification Pipeline

### Layer 1: Self-Audit (Extraction & Internal Consistency)

Analyze the target text before searching:

1. **Extract Claims:** Inspect sentence by sentence. Assign each verifiable assertion an ID (`C1`, `C2`, `C3`...) and categorize it:
   - **Factual:** Assertions about how things are or were (e.g., "Python was created in 1991").
   - **Statistical:** Numbers, percentages, quantities (e.g., "95% of enterprises use cloud services").
   - **Citation:** References to documents, cases, laws, papers, or standards (e.g., "Under Section 230 of the CDA...").
   - **Entity:** Claims about specific people, organizations, products, or places.
   - **Causal:** Claims that X caused Y or leads to Y.
   - **Temporal:** Dates, timelines, and sequences of events.
2. **Check Internal Consistency:** Compare extracted claims for self-contradictions, incompatible dates/numbers, or conflicting assumptions across sections. Flag contradictions immediately.
3. **Initial Confidence Assessment:** Identify high-risk hallucination targets (exact citations, precise statistics, specific dates) vs. vague/unfalsifiable statements to prioritize in Layer 2.

### Layer 2: Source Verification (Web Search)

For each extracted claim, search for external evidence and direct URLs:

1. **Formulate Targeted Queries:** Search exact titles/case names for citations, specific numbers and topics for statistics, and key entity relationships for factual claims. If the first query yields nothing relevant, reformulate once with broader or alternative terms.
2. **Evaluate Source Authority:** Prefer primary sources over secondary sources (and note when a source is secondary):
   - Official documentation, specifications, and technical standards
   - Court records, legislative texts, and regulatory filings
   - Peer-reviewed publications and official organizational press releases
   - Established reference databases
3. **Strict Citation Handling:** For any cited case, statute, paper, standard, or CVE:
   - Search for the exact citation identifier.
   - Confirm the retrieved source actually supports the specific claim attributed to it.
   - If the citation does not exist in search results, flag it immediately as `FABRICATION RISK`.

### Layer 3: Adversarial Review (Hallucination Hunting)

Assume the text contains errors and test each claim against these 7 hallucination patterns:

1. **Fabricated citations:** Specific cases, papers, or statutes not found in Layer 2.
2. **Precise numbers without sources:** Specific percentages or metrics with no identifiable primary origin.
3. **Confident specificity on uncertain topics:** Exact dates, dollar figures, or definitive attributions lacking consensus.
4. **Plausible-but-wrong associations:** Real ruling attributed to wrong court, quote to wrong person, or provision to wrong statute.
5. **Temporal confusion:** Outdated guidelines/versions described as current, or inverted timelines.
6. **Overgeneralization:** Jurisdiction-specific or context-dependent rules stated as universal.
7. **Missing qualifiers:** Nuanced or unsettled topics presented as absolute without major exceptions.

### Domain-Specific Scrutiny

- **Legal:** Case names, holdings, statutory paraphrasing, and jurisdictional boundaries (majority vs. minority rules).
- **Medical & Scientific:** Study existence, outcome accuracy, current clinical guidelines, dosages, and diagnostic criteria.
- **Financial & Regulatory:** Exact thresholds, dollar amounts, tax/compliance dates, and specific regulatory bodies.
- **Technical & Security:** CVE identifiers, affected software versions, API parameters, and current documentation syntax.

## Confidence Ratings

| Rating | Meaning | User Action |
|---|---|---|
| **VERIFIED** | Supporting primary/credible source found and linked | Spot-check link if critical |
| **PLAUSIBLE** | Consistent with established knowledge; no specific source linked | Treat as reasonable; verify if mission-critical |
| **UNVERIFIED** | No supporting or contradicting evidence found | Do not rely without independent verification |
| **DISPUTED** | Contradicting evidence found from a credible source | Review contradicting source; likely inaccurate |
| **FABRICATION RISK** | Matches hallucination patterns (unfindable citation, unsourced precise metric) | Assume false until confirmed via primary source |

## Report Principles (Token-Saving)

- **Links, not verdicts:** Present evidence and URLs; show both sides with links when sources conflict.
- **No duplication:** List every claim once. Never repeat `DISPUTED` or `FABRICATION RISK` items across multiple sections.
- **Detail only where needed:** Give full structured entries only for `DISPUTED`, `FABRICATION RISK`, and `UNVERIFIED` claims.
- **Compact verified list:** Collapse all `VERIFIED` claims into a single markdown table with source URLs.
- **Omit `PLAUSIBLE` noise:** Include `PLAUSIBLE` counts in the Summary only; do not list individual `PLAUSIBLE` entries unless asked.
- **Omit empty sections:** Drop `Flagged & Unverified`, `Verified`, `Internal Consistency`, or `What Was Not Checked` if empty.
- **No boilerplate:** Do not append a generic `Limitations` disclaimer.

## Compressed Verification Report Template

```markdown
# Verification Report

**Subject:** [Brief description] | **Claims:** [N] ([X] Verified, [X] Plausible, [X] Unverified, [X] Disputed, [X] Fabrication Risk)

## Flagged & Unverified

### [C#] [DISPUTED | FABRICATION RISK | UNVERIFIED] - [Short title]
- **Claim:** [Assertion]
- **Finding:** [Contradiction, hallucination pattern matched, or search queries tried]
- **Source:** [URL or "None found"]
- **Action:** [Concrete next step]

## Verified

| ID | Claim | Source |
|---|---|---|
| C# | [Concise claim] | [Title](URL) *(primary/secondary)* |

## Internal Consistency
- [Contradiction between C# and C#]

## What Was Not Checked
- [Paywalled sources, private databases, or unfalsifiable subjective assertions]
```
