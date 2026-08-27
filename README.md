# opentext-agent-builder

A Claude Code plugin that conversationally designs and generates
OpenText Agentic Genome Library-style AI agent instructions.

## What it does

Ask for a new "OpenText Agent" and describe what you want it to do.
The skill asks a handful of clarifying questions, drafts a complete
agent instruction document matching the exact structural format used
by the Agentic Genome Library (agm.opentext.com), shows it to you for
review, and writes the final version to `./generated-agents/<slug>.md`.

The conversation can happen in English or Chinese — the generated
document is always English.

## Installation

```
/plugin marketplace add harry720320/opentext-agent-builder
/plugin install opentext-agent-builder@opentext-agent-builder-dev
```

Restart Claude Code after installing.

## Usage

Just describe the agent you want, e.g.:

> Design an OpenText Agent that monitors invoice approval delays and
> escalates ones stuck past SLA.

The skill will ask a few questions, draft the full instruction, and
let you review it before writing the final file.

## Structure

```
.claude-plugin/
  plugin.json          # plugin manifest
  marketplace.json      # local dev marketplace entry
skills/opentext-agent-builder/
  SKILL.md             # conversation flow and generation rules
  reference/
    template-schema.md      # the verified 7-section / 14-field schema
    example-benefits.md     # illustrative example (fictional names)
    example-immigration.md  # illustrative example (fictional names)
```

## License

No license file yet — internal/enterprise-oriented content.
