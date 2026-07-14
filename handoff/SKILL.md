---
name: handoff
description: Produces a compact handoff.md file that gives a fresh agent/session full working scope of the current conversation using as few tokens as possible. Use this whenever the user wants to continue work in a new chat, a new agent, or a new session — trigger on "handoff", "hand this off", "summarize for a new agent", "new chat", "continue this elsewhere", "context is full", "start fresh", "pick this up later", or similar. Prefers references (file paths, names, IDs) over pasted content to minimize tokens. Always saves output as a file, never just prints a summary in chat.
---

# Handoff

Creates `handoff.md`: the minimum text a new agent needs to pick up exactly where this conversation left off, with no re-reading of the full transcript.

## Core principle: reference, don't reproduce

The receiving agent can read files itself. Don't paste file contents, long code, or full documents into the handoff — point to them by path/name/URL/ID instead. Only inline something if it exists purely in conversation (a decision, a constraint, a number) and nowhere on disk.

## Process

1. **Scan the conversation** for:
   - The original goal/request (in the user's own words if short, else paraphrase in 1 sentence)
   - Decisions made and why (especially ones that overrode an obvious default)
   - Current state: what's done, what's in progress, what's not started
   - Files touched: uploaded files, created files, artifacts — paths/names only
   - Open questions or blockers
   - Constraints given by the user (formats, tools, preferences, things explicitly ruled out)
   - Next immediate step

2. **Check disk state** — `view` the working directory and `/mnt/user-data/outputs` to get accurate current file paths rather than relying on memory of what was created.

3. **Write handoff.md** using the template below. Be ruthless about brevity — this is a pointer document, not a transcript. Target under 300 words unless the task genuinely has many moving parts.

4. **Save to `/mnt/user-data/outputs/handoff.md`** and present it via `present_files`. Do not just print it in chat.

## Template

```markdown
# Handoff: <one-line task title>

## Goal
<1-2 sentences: what the user is trying to accomplish>

## Status
<1-3 bullets: what's done / in progress / not started>

## Key decisions
<bullet list, only non-obvious ones — skip anything a new agent would default to anyway>

## Files
- <path or name> — <one clause on what it is / why it matters>

## Constraints
<bullet list of hard requirements, preferences, or ruled-out approaches — omit section if none>

## Next step
<the single next action the new agent should take>
```

## Rules

- Omit any template section with nothing to put in it — don't write "None" placeholders.
- No pleasantries, no restating the whole conversation, no apologizing for context limits.
- If a decision's *reasoning* matters (e.g., "chose X over Y because Z"), keep the reasoning — that's exactly what a new agent can't infer from the file alone.
- If the conversation is short/simple enough that a new agent could just read it directly, still produce the file — the point is token savings, not conversation length.
- Do not include full code blocks, full document text, or long quotes. If code changed, name the file and the nature of the change ("added retry logic to fetch_data()"), not the diff itself.
