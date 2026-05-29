# How to Run the Inbox Triage Skill

## Prereqs

- You're inside Claude Code (CLI or IDE extension).
- Your working directory is this project folder.
- The `.claude/skills/triage/SKILL.md` and `.claude/agents/*.md` files are present.

## First-time check

Verify Claude Code can see the skill. In Claude Code, type:

```
/triage
```

Without arguments, the skill should load and default to `fixtures/emails-tiny.json`. If Claude Code says it doesn't know the skill, restart Claude Code so it re-scans `.claude/skills/`.

## Tiny smoke test (3 emails)

```
/triage fixtures/emails-tiny.json
```

Expected behavior:
- One run directory created under `runs/<timestamp>/`.
- `trace.jsonl` populated incrementally during the run.
- Final `report.md` written at the end.
- A 2-line summary printed to the chat.

Expected tags:
- `e1` (Sarah Chen, prod down) → **urgent** with high confidence. Should produce a summary AND a draft. Critic should score ≥ 7 on first pass for a clean draft.
- `e2` (Medium newsletter) → **newsletter**, no summary, no draft.
- `e3` (Raj Patel, cold outreach) → genuinely ambiguous. Expect classifier to return confidence < 0.7, triggering a `sender-history` lookup. Sender is not in `data/sender-history.json` → "NO HISTORY FOUND". Re-classify should likely land on **fyi** or **urgent** depending on interpretation. Either is acceptable.

## Full test (12 emails)

```
/triage fixtures/emails-realistic.json
```

Expected distribution:
- ~3 urgent (Sarah/prod, Alex/escalation, Calendar conflict)
- ~4 fyi (Jamie/weekly update, GitHub merge, Ops/maintenance, Priya/reply)
- ~3 newsletter (Medium, CloudVendor, Developer Roundup)
- ~1 spam-ish (lottery)
- ~1 ambiguous (Raj) — likely lands on fyi or urgent

## Reading the trace

`trace.jsonl` has one JSON object per line. Quick inspection:

```powershell
Get-Content runs/<timestamp>/trace.jsonl | ForEach-Object { $_ | ConvertFrom-Json | Select-Object turn, emailId, subagent }
```

Look for:
- **Variable depth per email** — newsletters should be 1–2 turns, urgent emails 4–6.
- **Critique loop firing** — at least one email should show `email-drafter` → `draft-critic` → `email-drafter` again (a revision).
- **Sender history called** — the Raj email should trigger `sender-history` before the second `email-classifier` call.

If every email follows an identical sequence of subagent calls, the orchestrator collapsed into a pipeline — that's a prompt-tuning issue in `SKILL.md`.

## Iteration loop

After each run:
1. Open `runs/<timestamp>/report.md` — does it read well?
2. Open `runs/<timestamp>/trace.jsonl` — did the agent make sensible decisions?
3. If not: tweak the relevant subagent's `.md` system prompt or `SKILL.md`'s routing rules. Save. Re-run.

The cycle should be fast (single command, ~30–90 seconds per run depending on fixture size).

## Adding your own emails

Drop a JSON file in `fixtures/` matching the schema:

```json
[
  {
    "id": "myid1",
    "from": "someone@example.com",
    "fromName": "Their Name",
    "subject": "Subject line",
    "body": "Body text...",
    "receivedAt": "2026-05-28T10:00:00Z"
  }
]
```

Then `/triage fixtures/your-file.json`.

## Troubleshooting

- **"Skill not found"** — Restart Claude Code so it picks up `.claude/skills/`.
- **Subagent returns prose instead of JSON** — That subagent's system prompt isn't strict enough about output format. Tighten the `.md` file and retry.
- **Same identical trace for every email** — The orchestrator collapsed into a pipeline. Reinforce in `SKILL.md` that routing depends on subagent outputs, and that the critique loop must fire conditionally.
- **Per-email cap exceeded errors** — Likely the critique loop isn't converging. Lower the score threshold or tighten the drafter's prompt so revisions actually move the score.
- **Token usage seems high** — Check `trace.jsonl`: are subagents being called more than needed? Newsletters should not hit the drafter.
