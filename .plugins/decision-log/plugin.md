# Decision Log plugin for SpecDD

## Purpose

Keep a dated, permanent record of the decisions taken in this project: what was decided at that moment, where the
decision now lives in the specs, which alternatives there were, and who decided.

The log is needed when several people work on the same project, so that each of them can understand the reasoning in the
past: what was decided, what else was considered, and whom to ask about it.

Specs describe the current state and change over time. The log keeps each decision as it was when it was taken. When
the two differ, the spec is the active contract and the log is history.

## Relation to DSD decisions

The Domain & Solution Design (DSD) plugin records decisions as `DEC` entries inside design documents. A `DEC` entry
affects the current implementation. A `DLG` entry in this log records a past decision. This plugin works with or
without DSD.

When a decision is also held in a `DEC` entry, name that entry's ID in `Written in`. Several `DLG` entries can point to
the same `DEC` entry over time: `DLG-0001` to `DEC-1`, `DLG-0002` to `DEC-2`, then `DLG-0003` to `DEC-1` again.

## Log file

- The log is `.specdd/decisions.md`, unless `.specdd/bootstrap.project.md` names another path.
- If the file does not exist, create it with the heading `# Decision Log` when logging the first decision.
- This plugin authorizes agents to create the log file and append entries to it. Apart from saving the Operator name
  (see below), it grants no other edit permission. It does not change `.sdd` syntax.

## Operator name

Entries must show the real name the Operator goes by in their team, not a computer or Git user name.

- The name is stored in `.specdd/bootstrap.local.md` as `- **Operator name:** <name>`. Each person on the project has
  their own copy of that file, so it must stay out of Git.
- In a Git working tree, before saving the name, check that Git ignores the file and does not track it. If it is tracked
  or not ignored, tell the Operator and do not save the name there until this is fixed or the Operator agrees to save it
  anyway. Until then, use the name for this conversation only.
- When starting work in this project, check that the line exists. If it is missing or empty, ask in the first reply:
  "What is your real name, as your team knows you? It will appear in the decision log."
- Do not take the name from Git, the computer's user name, an email address, or a file path, and do not use a
  placeholder.
- When the Operator answers, save the name in that file without changing its other content. This plugin authorizes that
  edit. Do not ask again while a name is set.
- When the Operator says that their name is different or that someone else is now working here, update the line.
- Other work may continue while the name is missing, but do not write a log entry until it is known. Write any waiting
  entries as soon as it is.

## When to log

Log a decision when the Operator:

- Asks for a decision to be logged.
- Chooses between two or more meaningful options for the product, design, architecture, or a spec.
- Changes or reverses an earlier decision.
- Accepts an exception to a spec rule.

Only log what the Operator decided or explicitly approved. Do not log open questions, proposals that were not accepted,
formatting choices, routine edits, or debugging steps.

Once the Operator name is known, log without asking for permission, and mention the new entry's ID in the report. If the
decision changes a spec, update the spec first, within normal SpecDD authority, so that the entry can link to it.

Do not write to the log or save the Operator name in planning mode or whenever the Operator has asked for no file
changes. List the decisions waiting to be logged in the response, and write them once edits are allowed.

## Entries are permanent

- Agents only append new entries at the end of the file. They must not edit, reorder, or delete existing entries, even
  when the linked spec later changes, moves, or is removed.
- When a decision changes, append a new entry whose `Replaces` field names the earlier entry's ID.

## IDs and duplicates

IDs are sequential: `DLG-0001`, `DLG-0002`, and so on.

Before adding an entry:

1. Read the IDs of all entries in the log and check that each is used only once.
2. Check whether the same decision is already logged. If it is and nothing about it has changed, do not add another
   entry; mention the existing ID instead.
3. Use the highest existing ID plus one. Never reuse an ID.

Never renumber an existing entry. If the log already contains a duplicate ID, for example after a merge, report it to
the Operator and leave the entries unchanged.

## Fields

- **Date:** when the decision was taken, in the system's local time with its UTC offset, as `YYYY-MM-DD HH:MM +HH:MM`,
  for example `2026-01-15 14:30 +01:00`. Get the time from the system clock; do not guess it.
- **Decided by:** the person who took the decision: the Operator name, unless the Operator says that someone else
  decided. Never name the agent as the person who decided.
- **Decision:** the full decision as it stands now, understandable without opening the spec. Do not write only "see
  spec". Include exact values and limits, but never passwords or other secrets.
- **Written in:** a link to each spec or design document that holds the decision, followed by the section and, where it
  helps, the first words of the entry. Show the path from the content root as the link text, and make the link target
  relative to the log file, for example `[src/wifi/wifi.sdd](../src/wifi/wifi.sdd)`. Do not use line numbers, because
  they change. Write `Not in a spec` if there is none.
- **Alternatives:** the other options that were actually considered, including options the agent proposed and the
  Operator did not choose. Write `None recorded` if there were none. Do not invent alternatives afterwards.
- **Replaces:** the ID of the earlier decision this one changes. Leave the line out if there is none.

Missing alternatives never block logging, and the agent does not need to ask for them.

## Entry format

```markdown
## DLG-0001: <short title of the decision>

- **Date:** <YYYY-MM-DD HH:MM +HH:MM>
- **Decided by:** <name>
- **Written in:** [<path>](<relative path>), <section>: "<first words of the entry>"
- **Replaces:** <DLG-NNNN>

**Decision:** <full text of the decision as taken>

**Alternatives:**
- <option that was not chosen>
```
