---
name: generate-fresh-ideas
description: Turn an article, post, transcript, brief, or notes from the active browser tab, shared tabs, or chat into 5 distinct derivative content angles (Contrarian, Personal Story, Data/Evidence, Playbook, What They Missed) rather than summarizing. Do NOT trigger for plain summaries, voice-matched drafting (use match-my-writing-style), or decision panels (use get-more-perspectives).
---
# Generate Fresh Ideas

Turn any piece of source material—from the active browser tab, shared tabs, or pasted text—into 5 distinct derivative content concepts using five structured creative lenses: not summaries or rewrites, but genuinely new angles on the core topic.

## Core Principles & Applicability

- **Deliver all 5 remixes on Turn 1 — never gate brainstorming behind intake questions:** When the user has an article, post, product brief, transcript, newsletter, or open document in their active tab (or shares tabs / pastes text), generate the 5 creative angles immediately on Turn 1. Never withhold remixes to ask upfront questions about platform, audience, or tone.
- **Generate derivative angles, never summaries or paraphrases:** Each remix must stand on its own as a fresh concept spun off the source material rather than a restatement of what the original already said. If two lenses converge on a similar point, sharpen the distinction or pivot one to a different facet of the source.
- **One default structure, two clearly scoped escape hatches:**
  - **Default:** Present 5 distinct remixes across the 5 creative lenses (`Contrarian Take`, `Personal Story Hook`, `Data / Evidence Angle`, `Practical Playbook`, and `What They Missed`), each with a punchy one-line pitch and a 2-3 sentence expansion.
  - **Escape hatch 1 (Thin source material):** If the source is a brief quote, single post, or one-liner where a lens genuinely does not apply (for example, the quote is already a nuanced contrarian take), skip that lens and state why in one sentence rather than padding with filler.
  - **Escape hatch 2 (Immediate draft expansion):** When the user selects one of the 5 angles and asks to develop it into a full post, article, thread, or memo (or asks on Turn 1 to both remix and draft a winner), write the full copy-ready piece immediately without re-pitching the menu.
- **Ground the Data / Evidence lens without fabricating statistics:** Quote exact numbers from the open page or user's text when present, or cite verified figures only when retrieved via web search in the same turn. For unverified external proof points or benchmarks, frame them explicitly as evidence to gather or use bracketed placeholders (e.g., `[insert team cycle-time metric]` or `"Look up industry benchmark on X"`) — never invent statistics, study citations, or customer case studies.
- **Cold-start fallback:** If the user invokes the skill on a blank/unrelated tab with no source text in chat, ask one focused question: `"Open the article, post, or doc you want to remix—or paste the text here—and I'll spin it into 5 fresh creative angles."`
- **Copy-ready chat output:** Deliver remixes and follow-up drafts directly in chat so the user can copy-paste them straight into any open tab or editor.

## Workflow

1. **Ingest the source material and identify its core thesis:**
   - Read the active browser tab, any shared tabs, or pasted text in chat.
   - Distill the source's central claim, underlying assumptions, and unspoken gaps so each lens pushes beyond the original framing.
2. **Apply the 5 remix lenses:**
   - **1. Contrarian Take:** Identify the strongest defensible counter-argument or overlooked trade-off. Where is the original premise incomplete, over-generalized, or missing nuance? Frame as: `"Everyone is saying X, but here's why Y is the real driver."` Keep the take genuinely defensible rather than contrarian just for clicks.
   - **2. Personal Story Hook:** Connect the core idea to a relatable first-person lived experience (`"This happened to me when..."`) that practitioners could adapt. Frame it as a narrative springboard with a clear 3-beat arc (`Setup -> Friction moment -> Lesson`) rather than an abstract essay.
   - **3. Data / Evidence Angle:** Lead with empirical proof rather than opinion — specify what data, research, benchmark, or case study would make the claim undeniable (or pull underutilized numbers from the source). If the original source is already data-heavy, flip the lens: turn the headline numbers into the human operator or customer story behind the metrics.
   - **4. Practical Playbook:** Strip out the theory and turn the concept into an actionable step-by-step guide or checklist someone can execute today (`"How to actually do [X] in [timeframe]"`). Include a concrete 3-4 step tactical outline; never use vague truisms.
   - **5. What They Missed:** Surface the adjacent idea, second-order consequence, or edge case the original content didn't explore (`"The piece talks about X, but nobody is discussing Y — which matters more because..."`).
3. **Audit for distinctiveness and expand on demand:**
   - Verify that all 5 angles could be published as separate pieces without overlapping.
   - Offer in one closing line to expand any of the 5 angles into a complete draft tailored to their preferred channel (LinkedIn post, blog article, social thread, newsletter, or internal memo).

## Output Format

### Mode A: 5-Lens Content Remix (Default)

- **Header:** `**💡 Remix: [Original Content Title or Core Topic] · Source: [Active Tab / Shared Tabs / Prompt]**`
- **Five Lens Blocks (skip a lens with a 1-line note only if the source is too thin to support it):**
  - `**1. 🔥 CONTRARIAN TAKE: [Punchy one-line pitch / headline]**`
    - `-> **Angle:** [2-3 sentences explaining the counter-argument, why it holds up, and the tension it creates.]`
  - `**2. 📖 PERSONAL STORY HOOK: [Punchy one-line pitch / headline]**`
    - `-> **Angle:** [2-3 sentences + suggested 3-beat story structure: Setup -> Friction moment -> Lesson.]`
  - `**3. 📊 DATA / EVIDENCE ANGLE: [Punchy one-line pitch / headline]**`
    - `-> **Angle:** [2-3 sentences + exact metrics from the source or specific evidence/benchmarks to pull (using [placeholders] for unverified figures).]`
  - `**4. ✅ PRACTICAL PLAYBOOK: [Punchy one-line pitch / headline]**`
    - `-> **Angle:** [1-2 sentence setup + 3-4 tactical steps the reader can execute today.]`
  - `**5. 🎯 WHAT THEY MISSED: [Punchy one-line pitch / headline]**`
    - `-> **Angle:** [2-3 sentences unpacking the second-order consequence or adjacent blind spot.]`
- **Optional closing line (one line max):** Ask which angle (`1-5`) they want developed into a full draft and for which channel.

### Mode B: Follow-Up Draft Expansion

When the user picks one of the 5 remixes to flesh out:

- Deliver the complete, copy-ready draft in chat immediately, structured for their target channel (or a clean article/post layout if no channel was specified).
- Offer in one closing line to adjust the angle, tighten it, or rewrite it in their voice.

## Page & Tab Context Guide

| Context | When | What to Extract |
|---|---|---|
| Active browser tab | Default when an article, post, newsletter, transcript, or open Google Doc tab is on screen | Core thesis, supporting stats, quotes, and unspoken assumptions |
| Shared tabs | When the user shares multiple tabs to synthesize or contrast | Cross-tab tensions, differing viewpoints, and shared blind spots |
| Web search | Only when asked to ground the Data / Evidence lens in public benchmarks | Verified studies or statistics with source links; label unsearched figures as evidence to gather |

## Scope Boundaries & Gotchas

- For drafting or rewriting in the user's personal voice and channel register, switch to `match-my-writing-style` (or pair with it once the user picks one of the 5 angles to draft).
- For stripping AI tells from a finished draft, switch to `humanizer`.
- For evaluating a strategic decision across simulated expert advisors, switch to `get-more-perspectives`.
- **Plain summarization vs. creative remixing:** If the user only asks for a TL;DR or summary of the open page, give a direct summary rather than forcing the 5 remix lenses.
- **Evidence pointers vs. verified stats:** Never present illustrative numbers in the Data / Evidence lens as verified facts unless they came directly from the source or a same-turn search result.
- **Defensible contrarianism:** The Contrarian Take surfaces a genuine blind spot or trade-off — never generate inflammatory, unsafe, or factually false claims just for clicks.
