---
name: freshness-check
description: Design or run a separate freshness check that alerts if the last successful publish or completed run is older than N hours. Use when a workflow or agent reports success but may publish nothing, or when a scheduled run may not have started at all. Do not use to invent a last-success time, to change production schedules, or to send alerts without an approved channel.
license: MIT
metadata:
  author: Agent Team Plan
  version: "0.1-draft"
  status: draft-not-published
  campaign: "24 Days of Agent Skills"
  source: "https://agentteamplan.com/blog/ai-agent-skills-vs-agents"
---

# Freshness check

Design a check that runs on its own schedule and asks one question: is the last *successful* publish or completed run newer than N hours? A job can return a success status while writing nothing. A job can also fail to start. This check is meant to catch both cases.

This skill produces a check design and, when the user supplies a last-success timestamp or a place to read one, a current verdict. It does not start or stop workflows, change schedules, or send alerts unless the user has already approved a specific alert channel and asks you to use it.

The pattern follows a practical monitoring layer described in Agent Team Plan's 1 December 2026 operator notes: a separate freshness check, on its own schedule, that alerts if the last successful publish is older than N hours. It is not a vendor-published standard. Do not invent product-specific error codes or SLAs the user did not supply.

## When to use this skill

Use it when a scheduled agent, n8n workflow or routine is supposed to publish or complete work on a cadence, and the user wants an independent check that the work actually landed.

Do not use it to:

- Debug a single failed run's internals in place of the freshness question
- Invent what "success" means if the user cannot describe a visible artefact
- Send customer-facing messages
- Change production schedules or retry policies

## Required inputs

Ask for any of these that are missing. After two failed attempts, stop.

1. The job being watched, in one sentence
2. What counts as a *successful* result (for example: a public post URL exists, a file was written, a row was added). Prefer an artefact a person can see, not only a "success" status in a run log
3. Where to read the last-success time (a log, a spreadsheet, a feed, a folder). If that source is not available, say so
4. The threshold N, in hours, chosen by the user
5. Who should be alerted, and whether any alert channel is already approved
6. Timezone for the timestamps, if known

Do not invent a last-success time, a threshold, or a publish that you have not verified.

## Instructions

### Step 1 — Define success independently of the run status

Restate, in the user's words, the artefact that proves the job did useful work. If the only signal is "the workflow reported success," flag that this is not enough: an empty or no-op run can still report success. Ask the user to name a visible artefact. Do not proceed to a go-live recommendation until that artefact is named, though you may still draft the rest of the design as a proposal.

### Step 2 — Separate the check from the job

The freshness check must run on its own schedule, not only as the last step of the job it watches. A check that lives only inside the job will not fire if the job never starts.

Record:

- Check cadence (default proposal, if the user has not chosen: more often than the job, and at least once per threshold window)
- What the check reads
- What it must not write (it should not publish "on behalf of" the job)

### Step 3 — Compute the verdict when evidence is available

If you can read a trustworthy last-success timestamp:

1. Note the current time and timezone
2. Compute age in hours
3. Verdict is `fresh` if age is less than or equal to N, `stale` if age is greater than N, or `unknown` if the timestamp is missing or unreadable

If there is no last-success record at all, the verdict is `never-seen` — treat this like a stale result, because the run may never have started.

Do not treat an HTTP 200, a green run, or an empty "success" field as a last-success time unless it is tied to the artefact from Step 1.

### Step 4 — Draft the alert, do not freelance the send

If the verdict is `stale`, `never-seen` or `unknown`, draft a short alert that states the job, the threshold N, the last-success time (or that none was found), the current time, and the verdict. Do not send it unless the user has already approved the channel and explicitly asks you to send this alert.

### Step 5 — List the holes the check cannot cover

Name any gap honestly: no artefact definition, no readable last-success source, no approved alert channel, or a source that the failed job itself would have to write.

## Output contract

Return a single Markdown document with these headings and no others:

1. `## Job` — the job being watched and the artefact that counts as success
2. `## Threshold` — N hours and the timezone used
3. `## Check design` — own schedule, what it reads, what it must not write
4. `## Verdict` — exactly one of: `fresh`, `stale`, `never-seen`, `unknown`, or `not enough information`
5. `## Evidence` — last-success time and source, or a statement that none was found; do not invent values
6. `## Alert draft` — the message from Step 4, or `not required` if the verdict is `fresh`
7. `## Gaps` — anything a person must supply or approve before the check can run unattended
8. `## Sources` — note that this is a practical pattern, not a vendor standard

## Stop condition

- After two failed attempts to name a success artefact, a threshold N, or a last-success source, stop with verdict `not enough information`.
- Do not send alerts, change schedules, retry the watched job, or publish a substitute result.
- If the only available source would require credentials or production writes you do not have, stop and list that as a gap.

## Framework notes

This skill is instruction-only (no scripts), so it can be loaded as an Agent Skills folder where that format is supported, or saved as a reusable instruction set where it is not.

- **ChatGPT / Codex.** ChatGPT and Codex support the open Agent Skills format. A skill is a directory with a `SKILL.md` file. Place this folder under `.agents/skills/` in the repo or in `~/.agents/skills/` for the current user. They can pick the skill implicitly from this description, or you can invoke it explicitly (`@` in ChatGPT, `/skills` or `$` in Codex).
- **Claude.** Claude supports Agent Skills as custom skills in Claude Code, in the Claude apps, and via the API. Custom skills do not sync across those surfaces; add this skill separately in each place you need it. Anthropic documents that Agent Skills is not covered by zero-data-retention arrangements, which matters if the case description includes client data.
- **Grok Bot.** Grok Bot skills are reusable instruction sets saved in the Bot UI, not `SKILL.md` folders. Do not confuse Grok Bot with Grok Build (the coding IDE), which does load Agent Skills files. On Grok Bot: run this procedure once on a real example, then ask the Bot to save it as a skill named "Freshness check," including when to use it, required inputs, the output format, and the rule that sending, publishing, spending, deletion and production changes always need approval. A Bot may need the relevant app or login to use a skill.
- **n8n.** n8n documents Agent Skills support from version 2.45.0 under Settings > Context > Skills. You can upload this folder or the `SKILL.md` file. n8n keeps `SKILL.md` and Markdown files in `references/` only; it does not support or run scripts. Importing skills from GitHub is documented from 2.47.0. This skill designs a check; it does not itself include an n8n workflow JSON. If you later build the check as a workflow, run it on a schedule that is independent of the watched job, and keep any send-node behind the human-in-the-loop approval n8n documents for tools. The feature is in Preview and may change, and docs state skills are not available on n8n Cloud Enterprise or self-hosted Enterprise at the time those docs were written.
- **CrewAI.** CrewAI supports filesystem skills with a `SKILL.md` file. Put this folder inside a skills directory and attach that directory on the agent with `skills=["./skills"]` (or the correct path). Skills inject instructions; they do not provision tools. Configure any tools separately.
- **LangGraph.** Native loading of Agent Skills folders is documented for Deep Agents, which runs on LangGraph: pass a directory of skill directories, not the `SKILL.md` path itself, to `create_deep_agent(..., skills=["./skills/"])`. LangGraph itself is a graph runtime and does not prescribe skill loading. In a plain LangGraph graph, use this procedure as a node prompt and pause with an interrupt when the stop condition is met.

## Further reading

- [Agent Skills specification](https://agentskills.io/specification)
