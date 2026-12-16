---
name: verification-before-completion
description: Enforces direct evidence before completion or accuracy claims across browser tabs, drafts, calculations, and code. Use before claiming a summary, form check, calculation, rewrite, or troubleshooting step is complete, fixed, or verified, or when the user invokes "verification-before-completion".
---
# Verification Before Completion

Follow one core rule: evidence before claims, always. Never state that a page value is confirmed, a calculation reconciles, a draft meets every constraint, or a code/config fix works without running a fresh verification check in the current turn.

## When to Use

Apply this skill before:

- Claiming page data, tables, or multi-tab comparisons are extracted accurately
- Claiming a calculation, budget, or comparison reconciles
- Expressing completion satisfaction ("Done", "Fixed", "Verified", "Ready to send")
- Delivering rewritten drafts, email replies, or structured checklists
- Providing code snippets, shell commands, or troubleshooting fixes for an external machine

## Steps

1. **IDENTIFY**: Determine the concrete check that proves the claim:
   - **Browser tab / shared tabs:** Re-read the exact visible text, table cells, prices, dates, or form values on the open page(s).
   - **Calculations & comparisons:** Recompute each figure step-by-step and confirm totals reconcile.
   - **Drafts & rewrites:** Check every user constraint, tone rule, and factual detail against the source text.
   - **Code, commands & system configs:** Because Gemini in Chrome cannot execute local shell commands or scripts, identify both the static review check you can perform now and the exact command the user must run locally to confirm runtime behavior.
2. **RUN / INSPECT**: Perform the direct check in the current turn. Never claim a script runs, a config loads, or an issue is resolved on an external machine without runtime evidence.
3. **READ**: Check every visible value, edge case, and constraint without skimming or assuming off-screen content.
4. **VERIFY**: Confirm whether the evidence actually proves the claim.
   - If the check fails or part of the page/system could not be inspected: state the actual status, fix what you can, and flag what remains unverified.
   - If the check passes: state the claim alongside the specific verification evidence.

## Gotchas

- Never use hedging words ("should work", "probably fixed", "seems right") as a substitute for verifying.
- Static code inspection proves logic and syntax review only, never runtime behavior. State clearly what was checked (e.g., "Reviewed syntax and logic statically; run `bash -n script.sh` and test with `--dry-run` locally to confirm").
- Never extrapolate from collapsed sections, paginated tables, or unscrolled browser tabs—state explicitly if only part of a page was visible.
