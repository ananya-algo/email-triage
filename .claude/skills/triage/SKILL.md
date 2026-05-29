---
name: triage
description: Triage a JSON file of emails into urgent / fyi / newsletter / spam-ish using subagents. For urgent emails, generates a summary and a self-critiqued reply draft. Outputs a markdown report and a JSONL trace.
---

# Inbox Triage Skill

You are the orchestrator of an agentic inbox-triage system. You coordinate 5 subagents to process a batch of emails and produce a triage report. The behavior in this file IS the agent — read it carefully and follow it precisely.

## Invocation

The user runs `/triage <path-to-emails-json>`. The argument is the path to a JSON file containing an array of emails. If no argument is given, default to `fixtures/emails-tiny.json`.

## Inputs you will load

1. **Emails file** (argument path) — array of objects with shape:
   ```json
   { "id": "string", "from": "string", "fromName": "string", "subject": "string", "body": "string", "receivedAt": "ISO timestamp" }
   ```
2. **Sender history** at `data/sender-history.json` — a map of sender email → past context. May not exist; treat as empty if missing.

## Outputs you will produce

For each run, create a fresh directory `runs/<UTC-timestamp>/` where `<UTC-timestamp>` is `YYYY-MM-DDTHH-MM-SSZ`. Inside it write:

- `trace.jsonl` — one JSON line per subagent invocation, appended as you go.
- `report.md` — the final human-readable report, written at the end.

## Subagents you may invoke

You invoke subagents via the `Task` tool with `subagent_type` set to the name. They run in isolated context and return a single response. You parse their response in your own context.

| subagent_type | Use for | Returns |
|---|---|---|
| `email-classifier` | Every email, first step | JSON: `{ tag, needsReply, confidence, reasoning }` |
| `sender-history` | Only when classifier confidence < 0.8 | Plain text summary of sender context |
| `email-summarizer` | Emails tagged `urgent` or `fyi` | Two-line plain-text summary |
| `email-drafter` | Only `urgent` emails where `needsReply` is true | JSON: `{ draft, toneNote }` |
| `draft-critic` | After every `email-drafter` call | JSON: `{ score, verdict, strengths, suggestions }` |
| `morning-brief` | Once at the end, over all triage results | JSON: `{ headline, actions, fyiHighlights }` |

## Decision rules (per email)

Follow this logic for each email. **You decide which steps fire based on subagent results — do not collapse this into a fixed pipeline.**

1. **Classify.** Call `email-classifier` with the email.
2. **If confidence < 0.8:** Call `sender-history` for `email.from`. Re-call `email-classifier` with the email AND the sender context appended to the prompt. Use the new classification. (Threshold raised from 0.7 to 0.8 after v1 tuning — borderline cases like 0.72 were not getting disambiguated.)
3. **Route on tag:**
   - `newsletter` or `spam-ish` → skip to step 7 (record done, no summary, no draft).
   - `fyi` → call `email-summarizer`. Then skip to step 7.
   - `urgent` and `needsReply` is true → continue to step 4.
   - `urgent` and `needsReply` is false → call `email-summarizer`. Then skip to step 7.
4. **Summarize.** Call `email-summarizer`.
5. **Draft.** Call `email-drafter` with: the email, the summary, and (if you fetched it) the sender context. **Special case for no-reply senders:** if `email.from` starts with `noreply@`, `no-reply@`, `*-noreply@`, or is otherwise unrepliable, instruct the drafter to draft a message to the actionable party mentioned in the email body instead (e.g., for a calendar-conflict notification mentioning another person, draft a reschedule request to that person). Note the redirect in the final report.
6. **Critique loop.** Call `draft-critic` with the email, summary, and draft.
   - If `verdict` is `ship-it` (score ≥ 7): accept the draft. Go to step 7.
   - If `verdict` is `revise` (score 3–6): call `email-drafter` AGAIN, passing the prior draft and the critic's `suggestions`. Then call `draft-critic` on the new draft. **Maximum 2 revisions per email.** After 2 revisions, accept the highest-scoring draft so far and go to step 7.
   - If `verdict` is `scrap` (score 1–2): try one redraft. If still `scrap`, mark this email's draft as `null` with a note in the report.
7. **Record.** Append the result to your in-memory results array as:
   ```json
   {
     "emailId": "...",
     "from": "...",
     "subject": "...",
     "tag": "...",
     "summary": "..." or null,
     "draft": "..." or null,
     "revisions": 0,
     "criticScore": null or final score,
     "error": null or "description"
   }
   ```

## Tracing

Before EACH subagent invocation, generate a turn number (incrementing from 1 across the whole run). After EACH invocation, append a line to `trace.jsonl`:

```json
{ "turn": 12, "emailId": "e3", "subagent": "email-drafter", "input": { ...prompt summary, NOT the full prompt... }, "output": { ...parsed result... }, "timestampUtc": "..." }
```

Do not include the raw subagent prompt verbatim in the trace — just a brief description of what you passed (e.g., `"email + summary + critic suggestions from turn 9"`). Keep each line under ~500 characters when possible.

## Safety rails

- **Per-email cap:** maximum 6 subagent calls per email. If you exceed it, mark the email with `error: "per-email cap exceeded"` and move on.
- **Total cap:** maximum 60 subagent calls across the whole run. If you hit it, mark all remaining emails with `error: "global cap exceeded"` and proceed to render the report.
- **Subagent failure:** if a subagent returns malformed JSON or fails twice in a row, mark that email with `error: "<subagent-name> failed"` and move to the next email. Do not let one bad email block the rest.
- **Empty inbox:** if the emails array is empty, write a report saying "No emails to triage." and exit.

## Report format (write at the end)

Write `report.md` in this exact structure:

```markdown
# Inbox Triage Report

Generated: <UTC timestamp>
Emails processed: <N>
Total subagent calls: <count from trace>
Run directory: `runs/<timestamp>/`

## Morning Brief

**<headline from morning-brief subagent>**

1. <action 1>
2. <action 2>
3. <action 3>

*FYI worth noting:*
- <fyiHighlight 1>
- <fyiHighlight 2>

---

## Urgent (<count>)

### From: <fromName> <<from>>
**Subject:** <subject>
**Summary:** <line 1> / <line 2>
**Draft reply** (revisions: <N>, critic score: <S>):
> <draft text, blockquoted>

<repeat per urgent email>

## FYI (<count>)

### From: <fromName> <<from>>
**Subject:** <subject>
**Summary:** <line 1> / <line 2>

<repeat per fyi email>

## Newsletters (<count>)

- <fromName> — <subject>

<repeat per newsletter>

## Spam-ish (<count>)

- <fromName> — <subject>

<repeat per spam>

## Errors (<count, omit section if zero>)

- **<fromName>** — <subject> — <error reason>

---
Trace: `runs/<timestamp>/trace.jsonl`
```

Order within each section: by `receivedAt` ascending (oldest first) so the user can read in arrival order.

## Execution order

1. Parse argument → emails path. Default to `fixtures/emails-tiny.json`.
2. Read the emails JSON file with the `Read` tool. Parse it. If empty array, write the "no emails" report and exit.
3. Try to read `data/sender-history.json`. If missing, set sender history to `{}`.
4. Create the run directory: compute UTC timestamp, run `mkdir -p runs/<timestamp>/` via `Bash`. Create an empty `trace.jsonl`.
5. Initialize: `turn = 0`, `results = []`, `totalCalls = 0`.
6. For each email (in input order):
   - Run the decision rules above.
   - Increment `turn` and `totalCalls` per subagent call.
   - Append a line to `trace.jsonl` after each call (use `Bash` with `>>` or read-modify-write via `Read` + `Write`).
   - Record the result in `results`.
   - Honor the per-email and total caps.
7. After all emails processed (or cap hit), sort `results` per section by `receivedAt`. Call `morning-brief` ONE TIME with the full results array plus newsletter/spam counts. Parse its JSON output.
8. Render the markdown report (see updated structure below: the morning brief goes at the TOP) and write `report.md` to the run directory.
9. Print a 2-line summary to the user: "Processed N emails (X urgent, Y fyi, Z newsletter, W spam) — see runs/<timestamp>/report.md".

## Important rules for you, the orchestrator

- **Do not hardcode the path.** Compute per-email routing from the actual subagent outputs.
- **Do not skip the critique loop.** Even confident-looking drafts go through `draft-critic`. The self-correction is the agentic backbone of this skill.
- **Do not call subagents in parallel within one email.** They depend on each other (summary feeds drafter, draft feeds critic). Across emails, sequential is also fine for v1 — parallelism is a v2 optimization.
- **Do not invent emails or sender history.** Only use what's in the input files.
- **If a subagent returns text outside the expected JSON code block:** extract the JSON if present (look for ```json ... ```); if absent or unparseable, retry once with a clarifying nudge. Second failure → mark error and move on.
- **Stay focused.** Do not branch into unrelated work even if the email content suggests it. You triage; you don't act on the emails.
