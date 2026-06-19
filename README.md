# Team Email Skill

A Claude Skill that drafts professional, bilingual (English + Spanish) team emails — with automatic time-aware greetings, tone review, and an approval workflow before anything is finalized.

## What it does

When triggered, this skill:

1. Detects the current local time and selects an appropriate, **non-presumptuous** greeting (e.g. it deliberately avoids implying "after-hours work is normal" — anything after 6pm gets a neutral "Dear Team" / "Estimado Equipo" instead of "Good evening").
2. Pulls the sender's name automatically (no hardcoded names — works for any user).
3. Asks only for two things: **subject** and **content to communicate**.
4. Reviews your raw input for tone issues — micromanaging, accusatory, passive-aggressive, or overly demanding phrasing — and proposes a reworded version *before* drafting anything.
5. Produces English and Spanish versions together, side by side.
6. Asks for your approval before finalizing. Any requested changes apply to both language versions at once.

## Triggering the skill

Type a message containing both **"email"** and **"team"** in close proximity:

| Triggers | Does NOT trigger |
|---|---|
| `email team` | `team meeting` |
| `team email` | `how do I email?` |
| `email for my team` | unrelated uses of either word |
| `email to the team` | |

## Installation

> Skill management is web/desktop only — not available on mobile.

1. Download [`team-email-skill/SKILL.md`](./team-email-skill/SKILL.md) from this repo (or clone it).
2. In Claude.ai, go to **Settings → Capabilities** and confirm **Code Execution and File Creation** is enabled.
3. Go to **Customize → Skills**.
4. Click **"+"** → **"+ Create skill"**.
5. Zip the `team-email-skill` folder (must contain `SKILL.md`) and upload it.
6. Enable the skill. Done.

```bash
# Quick zip command if working locally
cd team-email-skill
zip -r ../team-email-skill.zip .
```

## Example usage

```
You: email team — subject is WFH policy update, content: starting next 
month, WFH is approved only on Fridays with manager sign-off

Claude: [Tone review — checks for any red flags]
        [Drafts English + Spanish versions]
        [Asks for approval before finalizing]
```

## Customization

The greeting/sign-off time table lives in `SKILL.md` under **Step 1**. Adjust the hour ranges or wording there if your team's working hours or tone preferences differ.

## License

All Rights Reserved — see [LICENSE](./LICENSE). Reuse, modification, or forking requires explicit written permission from the author. Contact details are in the LICENSE file.
