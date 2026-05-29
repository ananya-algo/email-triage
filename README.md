# Inbox Triage Agent (Claude Code Skill)

An agentic inbox-triage system built as a Claude Code Skill + Subagents. Runs entirely inside Claude Code — no API key, no Node app, no deployment.

## What it does

Given a JSON file of emails, the agent triages each one:

- **urgent** → classify + summarize + draft a reply + self-critique the draft
- **fyi** → classify + summarize
- **newsletter** → classify only
- **spam-ish** → classify only

It outputs a markdown report grouped by tag and a JSONL trace of every subagent call.

## Architecture

Parent agent: **Claude Code itself**, driven by [`SKILL.md`](.claude/skills/triage/SKILL.md).

Subagents (each in its own context, dispatched via the `Task` tool):

| Subagent | Model | Job |
|---|---|---|
| `email-classifier` | Haiku | Tags one email + reports confidence |
| `email-summarizer` | Haiku | Two-line factual summary |
| `email-drafter` | Sonnet | Writes a reply draft |
| `draft-critic` | Haiku | Scores a draft 1–10 with suggestions |
| `sender-history` | Haiku | Looks up past context for a sender |

## Why this is agentic, not a pipeline

- Parent **decides** per email which subagents to call (not hardcoded routing).
- **Self-critique loop**: if `draft-critic` scores < 7, the drafter is re-invoked with the suggestions. Max 2 revisions.
- **Variable depth**: ambiguous classifications (confidence < 0.7) trigger a `sender-history` lookup before re-classifying. Clear cases terminate fast.
- **Goal-driven**: SKILL.md states the goal and rules; the parent chooses the path.

## How to run

Inside Claude Code, from this directory:

```
/triage fixtures/emails-tiny.json
```

Output lands in `runs/<timestamp>/`:
- `report.md` — human-readable triage
- `trace.jsonl` — every subagent call with timing + result

See [HOW_TO_RUN.md](HOW_TO_RUN.md) for the full run procedure, expected behavior, and troubleshooting. A sample of what the output looks like is in [examples/sample-report.md](examples/sample-report.md).

## Project layout

```
.claude/
  skills/triage/SKILL.md         # the orchestrator's playbook
  agents/                        # 5 subagent definitions
fixtures/
  emails-tiny.json               # 3 emails for smoke testing
  emails-realistic.json          # 12 emails across all tag types
data/sender-history.json         # seeded "past emails" lookup
examples/                        # sample report + sample trace
runs/                            # auto-created per run
HOW_TO_RUN.md                    # detailed run + troubleshooting guide
```

## Status

v1 — local-only, JSON-file inputs. Gmail integration deferred to v2.
