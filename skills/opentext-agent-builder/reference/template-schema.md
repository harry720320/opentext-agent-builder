# OpenText Agent Instruction — Template Schema

Verified against 3,850+ real agent instruction files downloaded from the
Agentic Genome Library (agm.opentext.com): every file uses exactly this
structure. Treat every section and label below as fixed — do not rename,
omit, or reorder them when generating a new agent.

## Frontmatter (YAML)

- `sector`: top-level industry sector, e.g. `"Public Sector"`.
- `sub_category`: sub-division within the sector, e.g. a country name.
- `vertical`: the named program area, e.g. `"Federal Government"`.
- `path`: full breadcrumb from the vertical root to this agent, segments
  joined with ` > `.
- `role`: short specialist title, conventionally `"<Agent Name> Specialist"`.
- `value_chain`: a short `X-to-Y` phrase naming the value chain this
  agent sits in, e.g. `"Application-to-Benefit"`.
- `node_id`: tree position id in the source library (dot-joined, e.g.
  `N1.6.1.5`). A newly generated agent doesn't belong to any existing
  tree — use the literal string `"PENDING"`.

## Body sections (in this order)

### `## Role:`
One line: `You are a helpful <Agent Name> assistant.`

### `## Task goal:`
A short paragraph naming the ongoing task and why it matters, then two
sub-bullets:
- **`Expected agent execution:`** a paragraph contrasting continuous
  agent execution against the periodic/manual alternative it replaces.
- **`Workflow steps:`** an ordered list; each step names the context
  source(s) or tool(s) it uses in `{{ double curly braces }}` and the
  action taken with them.

### `## Inputs details:`
- **`Context sources:`** bullet list of `{{ source name (system --
  static/temporal/transactional) }}` — read-only data the agent
  consults.
- **`Tools available:`** bullet list of `{{ tool name, Executable: <type>,
  what it does }}`.

### `## Tools and knowledge:`
Restates the same inventory as Inputs details, but framed by usage mode
rather than by category:
- **`Context sources (use as read-only truth unless a tool call updates
  a system):`** same entries, each followed by `— retrieve authoritative
  facts...` (or similar).
- **`Tools (use to execute actions, write records, trigger workflows,
  generate artefacts, or send notifications):`** same tool entries, each
  followed by `— Execute operation using ...`.

### `## Constraints and guardrails:`
Three fixed opening bullets (verbatim in every real file):
- `Do not fabricate facts, records, or decisions. Use the provided
  context sources and tools.`
- `Do not perform actions outside your permitted tool scope or authority
  boundaries.`
- `If information is missing or confidence is low, escalate to the
  designated human oversight owner.`

Then six labeled sub-fields:
- **`Regulatory and procedural compliance:`** citation-style references
  (act/regulation name + part/section).
- **`Risk assessment:`** a risk tier label (e.g. `Limited Risk`) plus one
  paragraph justifying it.
- **`Human-in-the-loop requirements:`** a paragraph describing the
  initial supervised mode and the condition under which it graduates to
  lighter-touch review.
- **`Autonomy gate / thresholds:`** specific numeric thresholds/
  conditions for acting without confirmation, and the fallback-to-
  supervised condition.
- **`Human oversight owner:`** a role title.
- **`Agent registry profile (identity, permissions, observability):`**
  four lines — `<Agent Name> Identity Type:`, `<Agent Name> Integration
  Mechanism:`, `<Agent Name> Permission Boundary:`, `Observability:`.
- **`Evaluation & memory requirements:`** a paragraph on how performance
  is reviewed/recalibrated and what history the agent retains.

### `## Output format:`
- **`Always respond using this structure:`** a fixed 7-item list:
  `Summary`, `Inputs consulted`, `Actions taken (tools used)`, `Outputs
  produced / records updated`, `Exceptions / escalations (if any)`,
  `Compliance notes`, `Recommended next steps`.

### `## Output example:`
The same 7 labels from Output format, each filled with one concrete
example line.

## Generation notes

- Every section above is present in every real file with no exceptions —
  never drop a section for brevity.
- `{{ double curly braces }}` mark a named context source or tool; keep
  this convention when drafting new ones.
- When the user hasn't supplied enough detail for a specialized field
  (regulatory citations, risk tier, autonomy thresholds), draft
  reasonable, domain-appropriate content rather than leaving it blank —
  and flag it clearly in the Stage 3 review as a assumption the user
  should confirm or correct.
