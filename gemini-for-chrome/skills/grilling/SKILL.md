---
name: grilling
description: Relentlessly stress-test a plan, architecture, or decision in Gemini in Chrome using batched plain-text decision-tree rounds with scannable symbols and recommended defaults. Use ONLY when the user explicitly asks to be grilled (e.g. "grill me", "grill this plan", "/grill", "/grilling", or "stress-test my thinking").
metadata:
  icon: 🔥
---
# Grilling

Interrogate a plan, architecture, or decision by mapping it as a decision tree and presenting every settled-prerequisite question on the current frontier as a single scannable batched round formatted for the narrow Chrome side panel.

## When to Use

- Trigger ONLY when the user explicitly requests a grilling session (e.g. "grill me", "grill this", "/grill", "/grilling", "stress-test this plan").
- Do not trigger automatically on routine prompts where the user wants immediate execution.

## Steps

### Step 1: Gather Facts Autonomously First

Finding facts is the agent's job, never the user's. Before asking the user any question:

- Inspect the current webpage or visible screen content if the user is viewing a relevant doc, spec, repo, console, or dashboard.
- Check conversation history, uploaded files, Google Workspace (Gmail, Drive, Calendar, Keep, Tasks), or public web search results whenever factual context can be verified directly.
- Never ask the user a question you can verify yourself.

### Step 2: Batch the Current Frontier for the Chrome Side Panel

Map the remaining human decisions as a design tree. The **frontier** is every decision whose prerequisites are already settled:

- Group all independent frontier questions into **one batched round** per turn (never drip-feed one question per turn).
- Defer downstream questions whose answers depend on an open question in the current batch.
- Cap each round at **3 to 5 highest-leverage blocking questions** so the batch stays scannable in the narrow Chrome side panel. Defer overflow questions to Round 2.
- Open with 1 to 2 concise framing sentences summarizing what you already verified and what this round locks down (e.g. `**Round 1 of 2**`).
- Do not append follow-up chips or a reply-format legend below the batch, and do not add an "Other (specify)" option since the user can write in any override directly.

Format every question in the batch using this exact visual grammar:

- **Question line:** Prefix with `⮞`, followed by a short 1 to 2 word bold topic label, the question, and the selection tag (`🔘 *Pick 1*` or `☑️ *Multi-select*`).
- **Trade-off rationale:** Directly under the question, add a 1-line italic note explaining the core trade-off and why the recommended choice is favored.
- **Single-select options (`🔘 *Pick 1*`):** Use uppercase letters (`A)`, `B)`, `C)`). Bold the entire line for recommended options; bold only the letter for other options.
- **Multi-select options (`☑️ *Multi-select*`):** Use filled circled numbers (`❶`, `❷`, `❸`, `❹`, `❺`, `❻`, `❼`, `❽`, `❾`, `❿`) so the user can reply with plain numbers (e.g. `1, 3 & 5`).
- **Recommended marker:** Place `✦︎` at the start of every recommended option and always sort recommended options first.
- **Standard marker:** Place `✧` at the start of every non-recommended option.
- **Critical / dangerous marker:** Place `🛑` at the end of any dangerous, destructive, or high-risk option (keep `✧` at the start and sort risky options last).
- **Spacing:** Omit Markdown `-` bullets on option lines to avoid double markers. End each option line with two trailing spaces for tight line breaks, and separate questions with `---`. Keep each option concise so it wraps cleanly in a 360 to 420px side panel.

Example batch format:

```markdown
**Round 1 of 2** - Verified your current config on the active tab; locking down deployment target and pre-flight checks first.

---

⮞ **Target:** Where should this service run? - 🔘 *Pick 1*
*Isolating the workload avoids dependency drift on the host.*

✦︎ **A) Dedicated Proxmox LXC container**  
✧ **B)** Docker Compose stack on existing VM  
✧ **C)** Direct install on the bare-metal host 🛑

---

⮞ **Resilience:** Which safeguards must run automatically? - ☑️ *Multi-select*
*WAN failover and auto-restart cover the most frequent outages with minimal overhead.*

✦︎ ❶ **WAN failover**  
✦︎ ❷ **Host reboot auto-recovery**  
✧ ❸ Off-site encrypted backup  
✧ ❹ Zero-downtime rolling updates  
✧ ❺ Skip automated recovery checks 🛑
```

### Step 3: Parse Flexible Replies, Cap at 2 Rounds, and Lock the Spec

- Accept any shorthand or free-text reply gracefully: positional answers (e.g. `A, 1 & 3`), topic-keyed answers (e.g. `Target: B, Resilience: 1, 2 & 3`), `"defaults"`, `"all defaults except Target B"`, or free-text overrides.
- If the user skips a non-destructive question, apply its `✦︎` recommended default and echo that assumption at the top of the next turn. Only re-prompt on an omitted item if it carries critical risk (`🛑`) or lacks a safe default.
- Update the decision tree and emit Round 2 containing only newly unblocked downstream questions plus any deferred Round 1 overflow. Resolve all branches within **1 to 2 batched rounds maximum**.
- Once the frontier is empty, output a compact locked-in specification summarizing every final decision (explicitly flagging any accepted `🛑` risks) and ask for a single final confirmation before executing irreversible actions.

## Gotchas

- Never attempt to render native multi-step form UI cards in the Chrome side panel; use the plain-text visual grammar above instead.
- Never omit a `✦︎` recommended option on any question; always sort `✦︎` choices first and `🛑` choices last.
- Never include an "Other (specify)" option or a reply-format legend footer; the user replies in free text anyway.
- Never exceed 5 questions per round or drip-feed one question per turn.
