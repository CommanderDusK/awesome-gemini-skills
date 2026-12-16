# Gemini in Chrome Skills Pack

All skills have been adapted for **Gemini in Chrome** (`chrome://skills/yourSkills`):
- **No scripts or code files** (only `.md` files, passing Chrome's file-type and security checks).
- **Self-contained local references** (`doublecheck/references/full-report.md` and `humanizer/references/patterns.md` bundled; Voice Card embedded in `match-my-writing-style/SKILL.md`).
- **Browser-tab native** (rewritten from Workspace APIs, sandbox VM commands, and Web App XML widgets to operate on the active browser tab, shared tabs, and web search).
- **Sharpened YAML triggers** (all `name` values <= 64 chars, all `description` values <= 1,024 chars, no `user:` prefixes).

## How to Import into Gemini in Chrome

1. Clone the repo to a local folder.
2. Open `chrome://skills/yourSkills` in Google Chrome.
3. Click **Upload a skill** -> choose **a folder**, then select one individual skill folder at a time (e.g., `doublecheck/`, `humanizer/`, `grilling/`, etc.). Selecting the folder preserves nested `references/` subfolders automatically.
4. Repeat for each of the skill folders.

## Recommended Automatic Use Settings (`?` menu per skill)

Because Gemini in Chrome auto-applies **at most one skill per request**, consider disabling **Automatic use** (and invoking via `/` or `+` instead) on manual/mode-switching skills:
- **Disable Automatic use (manual `/` invoke):** `caveman`, `grilling`, `humanizer`, `verification-before-completion`
- **Keep Automatic use on (or manual if preferred):** `doublecheck`, `generate-fresh-ideas`, `get-more-perspectives`