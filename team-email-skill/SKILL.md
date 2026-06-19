---
name: team-email
description: >
  Compose professional bilingual (English + Spanish) team emails when the user types anything closely combining the words "email" and "team" — such as "email team", "team email", "email for my team", or "email to the team". ALWAYS trigger this skill for those exact keyword combinations. Do NOT trigger on unrelated uses of either word alone.
---

# Team Email Skill

## Purpose
Draft professional bilingual (English + Spanish) emails for the user's team. Greeting and sign-off are generated automatically based on the time of the prompt. Only required inputs from the user are **subject** and **content to communicate**.

---

## Trigger Keywords
Trigger when the user's message contains both words: **"email"** + **"team"** in close proximity.

Examples that trigger: `"email team"`, `"team email"`, `"email for my team"`, `"email to the team"`

Do NOT trigger on: `"how do I email?"`, `"team meeting"` (no "email"), or unrelated uses.

---

## Step 1 — Get Current Time and User Name

**Before doing anything else:**

1. Call the `user_time_v0` tool to retrieve the current local hour.
2. Retrieve the user's name from memory. Use it as `[USER_NAME]` in the sign-off. If no name is found in memory, use `[Your Name]` as a fallback and do not ask the user.

Use the hour to assign the time-of-day slot:

| Hour (24h) | Slot | English Greeting | Spanish Greeting |
|---|---|---|---|
| 05:00–11:59 | Morning | Good morning, Team | Buenos días, Equipo |
| 12:00–17:59 | Afternoon | Good afternoon, Team | Buenas tardes, Equipo |
| 18:00–04:59 | After hours | Dear Team | Estimado Equipo |

Sign-off is always:
- **English**: `Best regards, [USER_NAME]`
- **Spanish**: `Saludos cordiales, [USER_NAME]`

These are fixed. Do not ask the user for greeting or sign-off.

---

## Step 2 — Collect Required Inputs

Only two inputs are needed from the user:

| Field | Description |
|---|---|
| **Subject** | The email subject line |
| **Content** | What the user wants to communicate (WFH notice, office attendance, tardiness policy, operational updates, etc.) |

If both are provided in the trigger message and are unambiguous → proceed directly to Step 3.

If either is missing → ask for both at once before proceeding.

---

## Step 3 — Validate Clarity

Apply these checks:

1. **Missing input** → Ask explicitly. Do not assume or invent content.
2. **Ambiguous content** → Flag and clarify before proceeding. Example: "You mentioned 'the update' — which project or policy does this refer to?"

Do not proceed until all ambiguities are resolved.

---

## Step 3.5 — Content Tone Review (Mandatory)

Before drafting, **always** analyze the user's raw content input for tone issues.

### Tone Red Flags — Detect and Rephrase

| Red Flag | Example Input | Reworded |
|---|---|---|
| **Micromanaging** | "I need everyone to log their hours every single hour" | "Please ensure your hours are logged consistently throughout the day" |
| **Disrespectful / condescending** | "This should be obvious by now" | "As a reminder for our team" |
| **Threatening** | "Anyone late again will face consequences" | "Please be mindful that punctuality is essential for our team's operations" |
| **Accusatory** | "Some of you are not following the policy" | "I'd like to remind everyone of our policy to ensure we're all aligned" |
| **Passive-aggressive** | "As I've mentioned before…" | "I want to reiterate…" |
| **Overly demanding** | "You must all respond immediately" | "Please respond at your earliest convenience" |
| **Vague authority** | "I expect better from this team" | Remove entirely or reframe as a forward-looking goal |

### If red flags are detected — show this before drafting:

---

⚠️ **Tone Review**

I noticed the following in your input that could come across as [micromanaging / disrespectful / unprofessional]:

> *[Quote the specific phrase(s) from the user's input]*

**Suggested reword:**
> *[Reworded version]*

Does this work, or would you like to adjust it?

---

- If the user **approves** → use the reworded version as the email body basis.
- If the user **adjusts** → apply their version and confirm before drafting.
- If **no red flags detected** → proceed directly to drafting without interruption.

---

## Step 4 — Draft Both Versions Together

Produce the English and Spanish versions in a single output using this format:

---

### 📧 English Version

**Subject:** [Subject]

[Time-based greeting],

[Body — professional, clear, human tone. Structure: context → message → next steps if applicable]

[Sign-off],
[USER_NAME]

---

### 📧 Versión en Español

**Asunto:** [Subject translated to Spanish]

[Saludo según hora],

[Body — professional Spanish. Translate meaning, not words. Use natural business phrasing.]

[Despedida],
[USER_NAME]

---

## Step 5 — Approval Gate

After presenting both versions, ask:

> "Does this look right, or would you like any changes before we finalize?"

Apply any requested changes to **both** versions simultaneously. Repeat until approved.

---

## Tone Guidelines

- **Register**: Professional but human. Not stiff or bureaucratic.
- **Structure**: Context → Core message → Action or next steps (if any) → Close.
- **Spanish**: Natural business Spanish. Examples of correct mappings:
  - "Please be advised" → "Les informamos"
  - "As a reminder" → "Les recordamos"
  - "Thank you for your understanding" → "Agradecemos su comprensión"
- **Avoid**: Clichés, passive-aggressive phrasing, redundant filler sentences.

---

## Workflow Summary

```
Trigger → Get time (user_time_v0) → Collect subject + content →
Validate clarity → Tone review (show reword if needed, get approval) →
Draft English + Spanish together → Approval loop
```
