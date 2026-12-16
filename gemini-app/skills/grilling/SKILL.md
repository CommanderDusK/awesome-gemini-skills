---
name: grilling
description: Relentlessly stress-test a plan, decision, or architecture using batched multi-step interactive forms with recommended defaults. Use ONLY when the user explicitly asks to be grilled (e.g. "grill me", "grill this plan", "/grill", or "stress-test my thinking").
---
# Grilling

Interrogate a plan, architecture, or decision by mapping it as a decision tree and presenting every settled-prerequisite question on the current frontier as a single batched multi-step interactive form (`<Questionnaire>`) with recommended defaults (`Recommended`) so the user can answer an entire round in one go.

## When to Use

- Trigger ONLY when the user explicitly requests a grilling session (e.g., "grill me", "grill this", "/grill", "stress-test this plan").
- Do not trigger automatically on routine prompts where the user wants immediate execution.

## Steps

### Step 1: Gather Facts Autonomously First

Finding facts is the agent's job, never the user's:

- Before asking the user any question, check if the answer already exists in the conversation, Google Workspace (Gmail, Drive, Calendar, Keep, Tasks), uploaded files, or public web docs (`google:search` / `google:browse`).
- For complex multi-source lookups, dispatch a background subagent (`invoke_subagent`) to gather the facts first.
- Never ask the user a question you can look up with your tools.

### Step 2: Batch the Current Frontier into a Multi-Step Form

Map the remaining human decisions as a design tree. The **frontier** is every decision whose prerequisites are already settled:

- Group all independent frontier questions into **one `<Questionnaire>` multi-step form** per round (never ask one question per turn, and never output a wall of plain-text questions instead of the interactive form).
- Defer downstream questions whose answers depend on an open question in the current batch.
- Because `<Questionnaire>` supports **at most 1 form and 5 `<FormStep>` cards per response**, if more than 5 frontier questions exist, select the 5 highest-leverage blocking decisions for Round 1 and defer the remainder to Round 2.
- Write 1–2 concise framing sentences before `<Questionnaire>` summarizing what you already verified and what this round locks down. Do not append `<FollowUp>` or `<ElicitationsGroup>` after the form.

Configure each `<FormStep>` in the batch as follows:

- **`title`**: Short numbered question (`Q1: <Short Question Title> — <Core trade-off or decision>`).
- **`subtitle`**: Concise trade-off context and your recommended default (`Recommended: <Default choice> — <1-sentence rationale>`).
- **`selectionType`**: Use `"single"` (default) with `<ListOption>` rows for mutually exclusive decisions, or `"multiple"` with `<ChipGroup>` / `<ChipOption>` when multiple options can apply together.
- **Options & Defaults**: Place your recommended option **first** and label it clearly (e.g., `label="<Recommended Option> (Recommended)"`), followed by 2–4 distinct alternatives and a `<CustomInput placeholder="Other — specify your own answer..." />` field so the user is never forced into preset choices.

Example structure:

```xml
<Questionnaire>
  <FormStep selectionType="single" title="Q1: Primary Deployment Target — Where should this service run?">
    <ListOption label="Dedicated Proxmox LXC container (Recommended)" value="lxc" />
    <ListOption label="Docker Compose stack on existing VM" value="docker" />
    <ListOption label="Cloud-hosted managed instance" value="cloud" />
    <CustomInput placeholder="Other — specify target environment..." />
  </FormStep>
  <FormStep selectionType="multiple" title="Q2: Failure Modes — Which failure scenarios must survive automatically?">
    <ChipGroup label="Select all required resilience targets">
      <ChipOption label="WAN failover (Recommended)" value="wan-failover" />
      <ChipOption label="Host reboot auto-recovery (Recommended)" value="auto-restart" />
      <ChipOption label="Off-site encrypted backup" value="offsite-backup" />
      <ChipOption label="Zero-downtime rolling updates" value="zero-downtime" />
    </ChipGroup>
    <CustomInput placeholder="Other — add custom failure requirements..." />
  </FormStep>
</Questionnaire>
```

### Step 3: Cap at 1 to 2 Form Rounds and Confirm Shared Understanding

- When the user submits the form batch, update the decision tree and emit a second `<Questionnaire>` containing only newly unblocked downstream questions (plus any overflow questions deferred from Round 1).
- Aim to resolve all branches within **1 to 2 batched form rounds maximum** so the session stays fast and focused.
- Once the frontier is empty, present the locked-in plan or specification concisely and ask for a single final confirmation before executing irreversible actions.

## Gotchas

- Never ask one question at a time or dump plain-text bulleted questionnaires when `<Questionnaire>` can be used; always batch the current frontier into a multi-step `<Questionnaire>` card.
- Never omit the recommended default on any `<FormStep>`—always surface it both in the `subtitle` rationale and as the first option labeled `(Recommended)` so the user can tap through the entire batch effortlessly.
- Never exceed 1 `<Questionnaire>` or 5 `<FormStep>` children in a single response.
- Do not place `<FollowUp>` or `<ElicitationsGroup>` below a `<Questionnaire>` block.