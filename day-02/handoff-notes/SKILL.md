---
name: handoff-notes
description: Write or update a short HANDOFF.md so the next agent or tool can continue a job without the previous chat. Use when usage limits stop a run, when switching tools (for example Claude Code, Codex, Cursor or Antigravity), or when one agent must pass work to another. Do not use to invent missing decisions or to continue work that should stop for a person.
license: MIT
metadata:
  author: Agent Team Plan
  version: "0.1-draft"
  status: draft-not-published
  campaign: "24 Days of Agent Skills"
  source: "https://agentteamplan.com/blog/multi-agent-architecture-patterns"
---

# Handoff notes

Write a short, file-based handoff so the next session, tool or agent can continue the job from the decisions already made. Chat history does not carry over reliably between tools or when a usage limit stops a run. A short file in the working directory does.

This skill produces or updates `HANDOFF.md` (or a named equivalent the user already uses). It does not push to Git, post messages, or continue the underlying task past the point where a person should take over.

The file pattern is a practical convention, not an official standard. The contract idea — a written handoff with required fields, and a person taking over after two failed attempts — follows Agent Team Plan's guide [3 multi-agent architecture patterns for B2B teams, with input/output contracts](https://agentteamplan.com/blog/multi-agent-architecture-patterns) and the research-to-content handoff in [A useful workflow starts with a clear handoff](https://agentteamplan.com/learn/agent-team-workflows).

## When to use this skill

Use it when:

- A run is about to stop because of a usage limit, a session end, or a tool switch
- Work must move between tools or agents (for example a planner and an implementer) on the same repository or workspace
- The user asks how to hand context to the next agent without pasting the whole chat

Do not use it when the user only wants a chat summary for themselves, or when the next step is an irreversible action that still lacks approval.

## Required inputs

Collect these before writing the file. If they cannot be established after two attempts, stop.

1. The goal of the current job, in one or two sentences
2. What has already been decided, and why (only decisions that were actually made)
3. Open questions and blockers
4. The concrete next step, including who or which tool should take it
5. The file path to write (default: `HANDOFF.md` at the root of the working directory the user names)

Do not invent decisions, evidence, file changes or test results. If something was only discussed and not decided, list it under open questions.

## Instructions

### Step 1 — Read the existing handoff, if any

If `HANDOFF.md` (or the named file) already exists, read it first. Update it in place. Do not start a second handoff file unless the user asks for a separate job. Preserve earlier decisions that are still in force; mark superseded ones as superseded instead of deleting the history of what changed.

### Step 2 — Gather only what the next run needs

Prefer facts from the workspace (files, diffs, named artefacts) over memories of the chat. For each decision, note the reason in one line. If a reason is unknown, write `reason: not recorded` rather than guessing.

If two agents will continue the work, split the next step by job (for example plan and review versus implement), not by which tool still has quota. If there is no written spec or contract between them, add that as an open question and as part of the next step.

### Step 3 — Write the file using this structure

Use exactly these headings:

```markdown
# Handoff

Updated: <ISO date and time, with timezone if known>
Job: <short name>
Status: in-progress | blocked | ready-for-review | handed-to-person

## Goal

<one or two sentences>

## Decisions and why

- Decision: ...
  Why: ...

## Open questions

- ...

## Next step

- Owner: <person, agent or tool, if known>
- Do this: <one concrete action>
- Do not do: <irreversible actions that still need a person>

## Artefacts

- Path or name of each relevant file, with one line on what it contains

## Stop and ask a person if

- <conditions>
```

Keep the whole file short enough to read at the start of the next session. Aim for one screen. If the history is long, keep only current decisions in this file and point to a longer log path under Artefacts; do not paste chat transcripts.

### Step 4 — Point the next tool at the file

In the skill output (not as an unsolicited change to other files), tell the user to add one line to each tool's project rules or instructions file: read `HANDOFF.md` first, then continue from Next step. Do not invent a rules-file name. If you already see a rules file in the workspace, you may name that file; otherwise say "the project's rules or instructions file" and leave the edit to the user unless they explicitly ask you to draft the one-line change.

### Step 5 — Validate before you finish

Check all of the following:

- Every decision in the file was actually made
- Every artefact path exists or is clearly marked as not yet created
- Next step is a single concrete action, not a restatement of the goal
- Irreversible actions (send, publish, spend, delete, production changes, force-push) are under "Do not do" unless the user already approved them
- If a source, test or required input is missing, the status is `blocked` or `handed-to-person`, not `in-progress`

If you cannot write an honest next step after two attempts, stop and hand the case to a person.

## Output contract

Return:

1. The full Markdown contents of the handoff file, ready to save
2. The intended path
3. A short note on whether this is a new file or an update
4. The one-line reminder to add to each tool's rules file (a suggestion, not an applied edit, unless the user asked you to edit that file)
5. Any questions that remain for a person

Do not start the next step yourself unless the user explicitly asks. Do not send the handoff to anyone.

## Stop condition

- After two failed attempts to establish the goal, the decisions, or a concrete next step, stop. Return a partial handoff with `Status: handed-to-person` and list what is missing.
- If the next step would send, publish, spend, delete or change production systems and has no recorded approval, do not perform it. Put it under "Do not do" and stop.
- If workspace facts contradict the chat, stop adding new decisions, record the contradiction under open questions, and ask a person.

## Framework notes

This skill is instruction-only (no scripts).

- **ChatGPT / Codex.** Install this folder as an Agent Skill under `.agents/skills/` or `~/.agents/skills/`. When a Codex or ChatGPT coding session is about to hit a limit or you are moving the job to another tool, invoke the skill and save the file in the repo so the next tool can read it.
- **Claude.** Add this as a custom skill on the Claude surface you are using (Claude Code, the Claude apps, or the API). Skills do not sync across those surfaces. If you are leaving Claude Code because of a limit, write `HANDOFF.md` before the session ends and point the next tool at it. Do not put client secrets into the handoff file.
- **Grok Bot.** Grok Bot does not load `SKILL.md` folders. Ask the Bot to follow this procedure and to save it as a skill named "Handoff notes." If the Bot can write to a connected repo or file, have it update `HANDOFF.md` there; otherwise return the Markdown in chat for you to paste. Keep sending, publishing and production changes behind approval. This is not the same product as Grok Build, which does load Agent Skills files from skill directories.
- **n8n.** Upload this skill under Settings > Context > Skills (n8n 2.45.0 or later; feature in Preview; `SKILL.md` and Markdown references only). Use it when a workflow or agent run must leave a structured handoff for the next run. Persistence of the file depends on the workspace you give the agent; this skill does not itself create an n8n workflow JSON. n8n also documents human-in-the-loop approval before an agent runs a specific tool — use that for any send or publish named in "Do not do."
- **CrewAI.** Place this folder in the crew's skills directory and attach the directory on the agents that start or finish a handoff. Pair it with a written output contract between agents (the fields the next agent must receive). Skills do not grant tools; give the writer a file tool separately if it should save `HANDOFF.md`.
- **LangGraph.** On Deep Agents, load this skill from a parent skills directory via `create_deep_agent(..., skills=["./skills/"])`. In a plain LangGraph graph, run this procedure in a node that writes handoff state, and use an interrupt to pause when the stop condition is met or a person must approve the next action. LangGraph interrupts can save state and wait for input before resuming.

## Further reading

- [3 multi-agent architecture patterns for B2B teams, with input/output contracts](https://agentteamplan.com/blog/multi-agent-architecture-patterns)
- [A useful workflow starts with a clear handoff](https://agentteamplan.com/learn/agent-team-workflows)
- [Agent Skills specification](https://agentskills.io/specification)
