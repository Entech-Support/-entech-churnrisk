# AGENTS.md: start here

This folder is built so that any AI agent, from any vendor, can resume work with no access to
prior chat history. Everything a new session needs lives in the files below. If something is not
written here, assume it is unknown and ask the operator rather than guessing.

Operator: Jeff Hirth.

## Read order (every session, before doing anything)

1. `STATE.md`: where things stand right now, what is in flight, what is blocked.
2. `DECISIONS.md`: rulings already made. Do not re-open them without new evidence.
3. `ROADMAP.md`: what has been accomplished and what is still to do.
4. `NOTES.md`: learnings, gotchas, and context discovered along the way.

## What each file owns (one fact, one home)

| File | Owns | Does NOT hold |
|---|---|---|
| `STATE.md` | The current snapshot: active task, next step, blockers, open questions, last session summary | History, rationale |
| `DECISIONS.md` | Every decision: what was chosen, over what, why, who decided, date | Tasks, status |
| `ROADMAP.md` | Done and to-do work, grouped by phase | Rationale (link to a decision instead) |
| `NOTES.md` | Learnings: how things work, pitfalls, environment facts, references | Decisions, status |

If a fact fits two files, put it in one and link from the other. Duplicate copies drift.

## Session protocol

**Start of session**
- Read the four files in the order above.
- Verify anything in `STATE.md` that describes live state (files, branches, systems) before
  relying on it. It was true when written, not necessarily now.

**During the session**
- Log a decision in `DECISIONS.md` as soon as it is made, not at the end.
- When the operator makes a ruling, record it as an operator decision with the date.
- When you make a call yourself to resolve ambiguity, record it as an assumption (see the format
  in `DECISIONS.md`) so the operator can reverse it.

**End of session (required, every session)**
1. `STATE.md`: rewrite the snapshot to match reality. Update "Last updated" and the
   "Last session" summary.
2. `ROADMAP.md`: move finished items to Done (with date), add newly discovered work.
3. `DECISIONS.md`: confirm every decision made this session is logged.
4. `NOTES.md`: add anything learned that a future session would otherwise have to rediscover.
5. Append one line to the Session Log at the bottom of `STATE.md`.

A session is not finished until these files are updated.

## Writing rules for this folder

- Use absolute dates (YYYY-MM-DD), never "yesterday" or "last week".
- US English spelling.
- No em-dashes or en-dashes. Use a hyphen, colon, semicolon, or period instead.
- Mark claims as confirmed (with evidence) or inferred (with what would confirm it).
- Never store secrets, tokens, credentials, customer data, or PII in these files.
