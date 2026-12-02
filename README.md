# 24 Days of Agent Skills

Free, reusable agent skill templates from [Agent Team Plan](https://agentteamplan.com). One skill per day, 1–24 December 2026, for English-speaking B2B founders and technical leaders.

Guides and the agent directory: [agentteamplan.com](https://agentteamplan.com).

Days 1 and 2 are in this repository now. Later days will be added on their calendar dates.

## How to use a skill

These skills are instruction-only (no scripts). Each skill is a folder with a `SKILL.md` file, in the open [Agent Skills](https://agentskills.io/specification) format. Read the files before you install them. A skill does not grant tool access.

- **ChatGPT / Codex.** Copy the skill folder to `.agents/skills/` in a repository, or to `~/.agents/skills/`.
- **Claude.** Add the folder as a custom skill on the Claude surface you are using. Custom skills do not sync across Claude Code, the Claude apps, and the API.
- **Grok Bot.** This product saves skills in the Bot UI; it does not load `SKILL.md` folders. Paste or run the procedure, then ask the Bot to save it as a skill. This is not the same product as Grok Build.
- **n8n.** Settings → Context → Skills, from n8n 2.45.0 (feature in Preview). Upload the folder or `SKILL.md`. n8n does not run skill scripts. GitHub import is documented from 2.47.0.
- **CrewAI.** Put the folder inside a skills directory and attach that directory on the agent with `skills=["./skills"]`.
- **LangGraph / Deep Agents.** Pass a directory of skill folders to `create_deep_agent(..., skills=["./skills/"])`. A path that points at a single `SKILL.md` is not loaded. In a plain LangGraph graph, use the instructions as a node prompt.

Vet every skill before installing it, including these ones.


## The 24 days

| Day | Date | Skill | What it does |
| --- | --- | --- | --- |
| 1 | Tue 1 December 2026 | [Skill or agent?](day-01/skill-or-agent/SKILL.md) | Decide whether new work is a skill on an existing agent or a new agent |
| 2 | Wed 2 December 2026 | [Handoff notes](day-02/handoff-notes/SKILL.md) | Write a short HANDOFF.md before a run stops or you switch tools |
| 3 | Thu 3 December 2026 | [Freshness check](day-03/freshness-check/SKILL.md) | Alert if the last successful publish is older than N hours |
| 4 | Coming 4 December 2026 | Claim and evidence review | Check that a draft’s claims are supported by supplied evidence |
| 5 | Coming 5 December 2026 | Output contract and stop condition | Write the output contract and two-failure stop condition |
| 6 | Coming 6 December 2026 | Support triage | Route a ticket, draft a cited reply, hand hard cases to a person |
| 7 | Coming 7 December 2026 | Sales account brief | Account brief and discovery agenda for a human seller; no send |
| 8 | Coming 8 December 2026 | Content with editorial approval | Draft from an approved evidence table; stop before publish |
| 9 | Coming 9 December 2026 | Self-improve loop | Worker, read-only verifier, coach, and human approval; no fine-tuning |
| 10 | Coming 10 December 2026 | Permission boundary | List what tools can actually do; a skill does not grant access |
| 11 | Coming 11 December 2026 | Usage-limit audit | Audit routines and schedules that burn usage |
| 12 | Coming 12 December 2026 | Skill drift review | Owner, review date, and stale reference data |
| 13 | Coming 13 December 2026 | Research evidence table | Claim, source URL, passage, uncertainty, and date |
| 14 | Coming 14 December 2026 | Invoice match (propose only) | Propose a match only; never post entries or pay |
| 15 | Coming 15 December 2026 | Job-split spec | Written spec between a planning role and an implementation role |
| 16 | Coming 16 December 2026 | Skill vetting | Read every file in a downloaded skill before installing it |
| 17 | Coming 17 December 2026 | Seven-day pilot | One metric, draft-only permissions, go-or-stop on day seven |
| 18 | Coming 18 December 2026 | First skill draft | Write the first skill for the task you keep rewriting |
| 19 | Coming 19 December 2026 | Prompt, template or workflow | Choose a prompt, bot template, or workflow, and what still needs setup |
| 20 | Coming 20 December 2026 | Answer-key builder | Living answer key from real Q&As; worker and coach cannot edit it |
| 21 | Coming 21 December 2026 | Approval gate | Design a human gate for send, publish, spend, or production changes |
| 22 | Coming 22 December 2026 | Agency skills handover | Buyer checklist: skills as files in your repo, with your owner |
| 23 | Coming 23 December 2026 | Lead agent setup | One lead plus a few specialists, with your approval on irreversible actions |
| 24 | Coming 24 December 2026 | Tool-loop cap | Cap identical consecutive tool calls; stop and ask if the agent is looping |

## License

MIT License. Copyright (c) 2026 Miklos Kovacs. See [LICENSE](LICENSE).

