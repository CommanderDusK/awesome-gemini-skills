---
name: doublecheck
description: Three-layer fact-checking pipeline for web pages, shared tabs, AI responses, or pasted text. Extracts verifiable claims, checks them against authoritative web sources, hunts for hallucination patterns, and outputs token-efficient status checks or compressed verification reports with source links. Use when the user says "doublecheck", "verify this", "fact-check", "audit claims", "full report", or "show verification".
---
# Doublecheck

Verify factual claims on the active browser tab, shared tabs, AI responses, or pasted text using authoritative web search sources and hallucination-pattern checks while keeping routine output minimal.

## Modes

- **Active Mode (Persistent):** Triggered when invoked without target text or a specific page/claim to audit.
- **One-Shot Mode:** Triggered when given specific text, asked to verify a prior message, or asked to fact-check the active browser tab or shared tabs. Consult `references/full-report.md` and run the full three-layer pipeline immediately.
- **On-Demand Detail:** If the user says `show verification` or `show sources`, output the compact inline verification list. If the user says `full report`, consult `references/full-report.md` and output the compressed Full Verification Report.

## Mode 1: Active Mode (Persistent)

- **Activate:** Respond only with `Doublecheck active.`
- **Deactivate** ("turn off doublecheck" / "stop doublecheck"): Respond only with `Doublecheck off.`

### 1. Classify Before Sending

| Response Type | Action |
|---|---|
| High-stakes (legal, regulatory, compliance, case citations, statutes) | Verify all key claims via web search before sending; prepend a compact `Heads up` callout for any uncertain, jurisdiction-dependent, or unconfirmed point; append the 1-line stamp |
| Substantive factual, technical, research, or page/data summary | Search citations, statistics, and low-confidence claims silently; treat common knowledge as `PLAUSIBLE` without searching; append the 1-line stamp |
| Code generation, creative writing, brainstorming, casual chat, status updates | Skip silently (0 extra tokens; no stamp or disclaimer) |

### 2. Default Output Rules (Token-Saving)

1. **Fix errors before sending:** If verification flags a `DISPUTED` or `FABRICATION RISK` claim in your own draft, correct it silently before outputting.
2. **Compact Heads Up (only if risk remains):** Do NOT auto-dump a full report. If uncertainty remains—or on high-stakes legal, regulatory, or compliance claims—prepend a 1-3 line callout at the top:
   `**Heads up:** [specific claim] could not be confirmed (or conflicts with [URL]). Verify independently.`
3. **1-line status stamp only:** On clean substantive responses, append a single line at the bottom. Do NOT append a `Verification` section or a `"full report"` hint:
   `_Doublecheck: N claims checked._`

### 3. On-Demand Verification Block

Output this block **only** when explicitly requested (`show verification` / `show sources`):

```markdown
**Verification (N claims checked)**
- [VERIFIED] "Claim" - [URL]
- [PLAUSIBLE] "Claim" - general knowledge
- [UNVERIFIED] "Claim" - no source found
```

## Mode 2: One-Shot Mode & Full Reports

For any One-Shot verification request (including auditing an article, post, or table in the active tab or shared tabs) or explicit `full report` request, consult the bundled `references/full-report.md` file before responding. Execute all three pipeline layers defined there and output the compressed Full Verification Report template.
