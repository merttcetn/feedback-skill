---
name: feedback-skill
description: End-of-session feedback extractor that captures reusable, actionable corrections, preferences, and learnings into FEEDBACK.md. Use when the user explicitly asks to save, extract, write, or persist feedback/learnings from the current conversation, including /feedback-skill, "save feedback", "extract feedback", "extract session learnings", "save what I taught you", or "what did I teach you today?" Do not run for general discussion about feedback systems unless the user asks to create/update FEEDBACK.md. Always use this when triggered — even for short sessions where only one or two corrections were made.
---

# Feedback Skill

Read the entire conversation and extract every correction, preference, and learning into a `FEEDBACK.md` file. This turns ephemeral session corrections into durable, reusable guidance. 

**Core Directive:** Extract only reusable, evidenced, future-actionable guidance. Write bullets as instructions to the future assistant, not as a session summary.

## Security & Privacy Guardrails
- **CRITICAL:** Do not store secrets, credentials, API keys, private tokens, personal addresses, health/legal/financial details, or sensitive personal attributes unless the user explicitly asks.
- Prefer workflow and coding preferences over personal facts.

## Context Window Limitation
- **Check context:** If the beginning of the conversation has fallen out of your context window, explicitly inform the user before proceeding: *"Note: I can only see the recent parts of our conversation, so older feedback may not be captured."*

## What to extract

Scan the full conversation from first message to last. You are looking for three categories of signal. 

### Corrections (Negative Constraints)
Mistakes to avoid. Focus on "what NOT to do" based on moments where the user pushed back or reverted your changes.
*Implicit corrections only when visible in the conversation, tool output, or file diff. Do not infer hidden corrections without evidence.*
- User rejecting a specific approach ("don't do that", "stop doing X").
- Repeated mistakes you made that required user intervention.

### Preferences (Positive Guidelines)
How the user proactively wants things done.
- Style, workflow, communication, and architectural choices.
- **Language Matching:** Write the FEEDBACK.md items in the dominant language of the conversation, keeping technical terms (commit, PR, lint) in their original format.

### Learnings (Domain Knowledge)
Facts about the system, API quirks, or non-obvious project context.
- Domain knowledge the user revealed that changes future approaches.
- Do NOT extract the model's own self-flagellation or behavioral errors here. 

## Quality Bar & Anti-Patterns

Only include feedback that is likely to be useful in future sessions. 

**Do NOT extract:**
- **Single-task constraints:** Do not treat task-specific instructions ("Use blue for the hero section") as permanent rules.
- **Politeness:** Do not confuse conversational pleasantries with strict preferences.
- **Basic agent duties:** Do not record "I should use tools correctly" or "Learned to read files before editing" as a learning.

**Good examples per category:**
- **Correction:** `Do not run heavy database migrations automatically without asking — it blocks the local test runner.`
- **Preference:** `For LinkedIn replies, prefer short, natural, low-corporate wording unless the user asks for a formal tone.`
- **Learning:** `The legacy auth service expects Bearer tokens with lowercase 'Bearer ' prefix — uppercase silently fails.`

## Process

### Step 1: Extract
Draft concise, actionable bullets. Max 1-2 sentences. Lead with the rule.

### Step 2: Locate or Create FEEDBACK.md
Find the project root. 
- *Rule:* Look up the directory tree for `package.json`, `.git`, `pyproject.toml`, or `README.md`. **In a monorepo or nested structure, use the closest (deepest) match.**
- **Fallback:** If no clear project root is found, **explicitly ask the user** where to write the file before proceeding. Do not silently guess the current working directory.

### Step 3: Deterministic Smart Merge
When merging with an existing FEEDBACK.md:
- Remove duplicates and combine near-duplicates into one stronger bullet.
- **Contradiction:** Keep the newest preference.
- **Garbage Collection:** Remove old items if the current session clearly invalidates them or makes them no longer relevant.
- Do not add weak observations.

### Step 4: Write
Write or update `FEEDBACK.md` with this structure:

```markdown
# Feedback

## Corrections
- item

## Preferences
- item

## Learnings
- item
```
Keep empty categories out of the file — only include sections that have items.

### Step 5: Confirm Metrics & Diff
Tell the user exactly what changed. Do not just output raw numbers. Provide a short summary or diff for modified/removed items.
Example:
> FEEDBACK.md updated in project root: 
> - **3 added** 
> - **1 updated** ('use Python 3.10' → 'use Python 3.12')
> - **1 removed** (obsolete rule about legacy deployment)
> - **5 unchanged**
