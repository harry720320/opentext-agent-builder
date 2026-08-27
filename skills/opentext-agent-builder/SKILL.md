---
name: opentext-agent-builder
description: Use when the user wants to design or draft a new OpenText Agentic Genome Library-style AI agent instruction (an "OpenText Agent") through conversation - gathers requirements interactively, then generates a complete agent instruction document in the library's exact structural format.
---

# OpenText Agent Builder

## Overview

Converses with the user to understand what enterprise AI agent they want,
then generates a complete OpenText Agentic Genome Library-style agent
instruction document — the same structural format used across
agm.opentext.com's real agent library.

## Language rule (hard requirement)

Conduct the conversation in whatever language the user writes in
(English or Chinese — follow their lead, switch if they switch). The
generated agent instruction document itself — every section, every
field — is **always written in English**, regardless of what language
the conversation used to get there.

## When to Use

- The user wants to design, draft, or generate a new "OpenText Agent" /
  Agentic Genome Library-style agent instruction.
- The user describes an AI agent idea and asks for it in this specific
  structured format.

## Workflow

Read `reference/template-schema.md` first — it defines every section and
field the generated document must contain, and is the authority for
correctness. Read both `reference/example-benefits.md` and
`reference/example-immigration.md` for tone and density calibration (both
are original illustrative content, not real customer data).

### Stage 1 — Core questions

Ask the user, one question at a time, conversationally (not as a form):

1. What task does this agent perform?
2. What industry or domain is it for?
3. What systems or data does it need to read from?
4. What actions or tools can it invoke?
5. Who is the human overseer for this agent?
6. What autonomy level is expected (fully autonomous, human-confirms-
   every-action, or somewhere in between)?

Don't ask about the specialized governance fields (regulatory citations,
risk tier, autonomy gate thresholds, evaluation cadence) here — that's
Stage 2's job.

### Stage 2 — Draft

Using `reference/template-schema.md` as the structural authority and the
two example files for tone, draft the complete agent instruction:

- Fill in the frontmatter (`sector`, `sub_category`, `vertical`, `path`,
  `role`, `value_chain`, `node_id: "PENDING"`) from the Stage 1 answers.
- Fill in all seven body sections and their sub-fields.
- For specialized fields the user didn't naturally supply (regulatory
  citations, EU AI Act-style risk tier, autonomy gate thresholds, human
  oversight owner, evaluation/memory cadence), draft reasonable,
  domain-appropriate content — don't stop to interrogate the user for
  each one.

**Corpus grounding:** if a `agm_data/instructions/` directory exists
under the current project, grep it for filenames or content matching
keywords from the user's stated domain/value-chain (e.g. `grep -rl
"<keyword>" agm_data/instructions/`) and read 1-2 of the closest matches
as additional grounding for phrasing and field content — on top of, not
instead of, the two reference examples. If the directory doesn't exist,
skip this step silently and proceed with the schema and reference
examples alone; this is the expected common case once the plugin is
installed outside this project.

### Stage 3 — Review

Show the complete draft to the user (in English, inside a fenced code
block so formatting is preserved) and ask for corrections. Iterate on
their feedback — re-show the updated draft — until they approve it.

### Stage 4 — Finalize

Once approved:

1. Derive a filename slug from the agent's name (lowercase, spaces to
   hyphens, strip punctuation).
2. Create `./generated-agents/` in the current working directory if it
   doesn't exist.
3. Write the final document to `./generated-agents/<slug>.md`.
4. Confirm the file path to the user.

## Non-goals

- Does not edit or update a previously generated agent file.
- Does not submit the generated agent to agm.opentext.com or any other
  system — output is a local file only.
