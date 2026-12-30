---
title: Decision Log plugin
seoDescription: "Use the SpecDD Decision Log plugin to keep a permanent record of project decisions, the alternatives considered, and who decided."
---

Decision Log is a SpecDD framework plugin that makes agents keep a permanent log of project decisions in
`.specdd/decisions.md`. Each entry records what was decided, when, by whom, where the decision is written in the specs,
and which alternatives were considered.

Specs describe the current state and change over time. The log helps people working on the same project understand how
it evolved and whom to ask about a decision. The spec stays the active contract; the log is only history.

## What gets logged

The agent adds an entry when you:

- Ask for a decision to be logged.
- Choose between meaningful options for the product, design, architecture, or a spec.
- Change or reverse an earlier decision.
- Accept an exception to a spec rule.

Routine edits, open questions, and proposals you did not accept are not logged. Decisions made in planning mode are
logged once file changes are allowed.

Existing entries stay as they were written. A changed decision gets a new entry that names the one it replaces.

## Example entry

This example uses a fictional project and person:

```markdown
## DLG-0007: Keep exported reports for 30 days

- **Date:** 2026-01-15 14:30 +01:00
- **Decided by:** Alex Example
- **Written in:** [src/reports/reports.sdd](../src/reports/reports.sdd), Must: "Exported reports are deleted"
- **Replaces:** DLG-0003

**Decision:** Delete exported reports 30 days after creation. Users can export a report again after that.

**Alternatives:**
- Keep reports until the user deletes them.
- Delete reports after 7 days, as decided in DLG-0003.
```

## Use it with DSD

The [Domain & Solution Design (DSD) plugin](../dsd/README.md) records decisions as `DEC` entries inside design
documents. A `DEC` entry affects the current implementation, while a `DLG` entry records a past decision. Several `DLG`
entries can point to the same `DEC` entry over time. Decision Log also works without DSD.

## Install

You need the SpecDD command-line interface (CLI) and an initialized project using framework 1.6 or newer. See the
[plugin installation prerequisites](../../PLUGINS.md#install-a-plugin) for setup and Git access requirements.
The command below uses GitHub over SSH.

From your project's SpecDD root, the directory containing `.specdd/bootstrap.md`, run:

```bash
specdd plugin add @specdd/specdd decision-log
```

This installs the plugin's instructions and registers it in `.specdd/plugins.json`. Check that the list includes
`decision-log`:

```bash
specdd plugin list
```

## Your name in the log

Entries name the person who decided, never the agent. If your name is not known yet, the agent asks for it and saves it
in `.specdd/bootstrap.local.md`. Keep that file out of Git, because each person needs their own. The agent checks this
before saving your name. To do it yourself, add this line to `.specdd/.gitignore`:

```text
bootstrap.local.md
```

The log itself is meant to be shared, so commit `.specdd/decisions.md`. Your name is visible to anyone who can read the
repository.

## Duplicate IDs

The agent checks existing IDs before adding an entry. Two branches can still create entries with the same ID. When the
agent finds a duplicate after a merge, it reports it to you and leaves the entries unchanged.

## Sources

This plugin is inspired by [*Agentic Spec-Driven Development*](https://agentic-spec.com) by Anatoly Volkhover, which
recommends keeping a decisions log as part of a project's shared memory.

## Learn more

See the [Decision Log agent instructions](https://github.com/specdd/specdd/blob/main/.plugins/decision-log/plugin.md)
for the detailed rules, or the [plugin guide](../../PLUGINS.md) for updates and loading behavior.
