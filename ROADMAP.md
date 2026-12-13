# knowledge-graph — roadmap

This file is the forward-looking plan. For what exists today and the product's principles, see [`README.md`](README.md) and [`PRODUCT.md`](PRODUCT.md).

Items are ordered by dependency. Everything hangs off the triage runner the POC builds. After it come the pieces that make triage trustworthy (corrections, then the other v1 types, from the most mechanical to the ones that need the most judgment), then everything beyond v1.

---

## Shipped (reference)

The graph viewer is shipped. It has a D3 force graph, a tree drill-down at `/tree`, transcript parsing into statements and entities with confidence on nodes and edges, filtering, node editing, localStorage persistence, and JSON import and export. See [`README.md`](README.md).

## Rules for every item

- **Reach Tana through its local MCP server.** That's the Tana desktop app's MCP endpoint on this machine. The URL, auth token and workspace come from `.env.local`, which is already gitignored, so there's nothing to commit.
- **Keep the workspace out of the repo.** No note content, workspace IDs or tag IDs go in source, tests, fixtures, docs or commit messages. Look tags up by name at runtime, and refuse to run if a name is ambiguous. The workspace already has duplicate tag names.
- **Keep private data outside the repo.** Action logs, evaluation labels, exports and correction examples live under `TRIAGE_DATA_DIR`, which defaults to a folder in the home directory.
- **Use only the tools triage needs.** The Tana client exposes read calls plus tag and set-field calls. Edit, delete, move and check/uncheck are never reachable. That's the "your words are never edited" principle, enforced in code.
- **Default to a dry run.** A run prints what it would do and only writes to Tana with `--apply`.
- **Never fight a correction.** If the log says triage tagged a note and the tag is gone, you removed it. Triage never puts it back.
- **Plan for attended runs.** Every item needs the Tana desktop app running and a model API key, so they're built in attended sessions, not by the unattended roadmap runner. Item 8 is the exception once item 1 has defined the export format.

---

## Planned

### 1. Task-tagging POC

**Status:** Not built. Planned for an attended session (Jake + Claude), not an unattended run, because it needs the Tana desktop app and a model API key. Waiting on the product decisions below.

**What:** an agent that reads natural-language notes from Tana day nodes and tags the ones that are tasks with the existing `#to-do` supertag, plus a due date when the note states one.

**Why:** this is the smallest end-to-end loop that proves auto-triage. It covers reading from Tana, classifying, writing back, logging, and measuring the result against real notes.

**Scope:**
- Read a day's notes (the children of its calendar node) for one date or a date range, so history can be replayed.
- Skip notes that are already checkbox todos, already tagged `#to-do`, already in the action log, or ones you un-tagged.
- Classify each remaining note: whether it's a task, the due date when it states one, a confidence score, and a one-line reason. Due dates are resolved against the note's own day, not the day the run happens, so replays come out right.
- Keep the model behind one interface (`TriageModel`) so a local model can replace it later. Default to a current Claude model.
- Log every proposed and applied action to a JSONL action log, with enough detail to undo it.
- `npm run triage -- --from <date> --to <date> [--apply]`.
- `npm run triage:eval` compares the classifier's output for a date range against hand-labeled notes in `TRIAGE_DATA_DIR` and reports missed tasks and wrong tags separately. A `--label` mode writes a blank labeling file for a date range, ready to fill in.
- Non-goals: other note types, magic words, setting Priority, continuous running, the graph view.

**Product decisions (to confirm before the first `--apply`):**
- **Which tag.** Reuse `#to-do` (the default, since it's what you already use) or create a new tag.
- **Where due dates go.** `#to-do` has only a Priority field. Check whether Tana's built-in due-date field can be used before adding a custom `Due` field to the tag.
- **How AI-applied tags are marked in Tana.** Options: a checkbox field on the tag, or a small separate tag. PRODUCT.md requires the marker to be visible in Tana, not just in the log.
- **No schema changes without your OK.** Adding a field to `#to-do` changes its template for every existing `#to-do` node. The POC makes no schema change until you've approved it, and a dry run never touches the schema.

**Touchpoints:**
- `src/triage/tanaClient.ts` (new): MCP client over streamable HTTP, with the tool allowlist
- `src/triage/notes.ts` (new): read a day's notes and apply the skip rules
- `src/triage/model.ts` (new): the `TriageModel` interface and the Claude implementation
- `src/triage/taskClassifier.ts` (new): prompt construction and parsing of the structured result
- `src/triage/actionLog.ts` (new)
- `src/triage/runTriage.ts` (new): runs a date range in dry-run or apply mode
- `src/triage/eval.ts` (new)
- `src/types/triage.ts` (new)
- `scripts/triage.ts` (new): the command-line entry point
- `package.json`: the `triage` and `triage:eval` scripts, plus the `@modelcontextprotocol/sdk`, `@anthropic-ai/sdk` and `tsx` packages
- `src/__tests__/triage/*.test.ts`
- `README.md`: setup, environment variables, and how to run it

**Caveat:** `vitest.config.mts` runs every test under jsdom. Triage tests should opt into the node environment, either with a per-file `@vitest-environment node` comment or a separate test project.

### 2. Corrections as the training signal

**Status:** Not built. Depends on item 1's action log.

**What:** compare the action log with what's in Tana now. Removed tags, added tags and changed due dates become labeled examples that are fed back into the classifier's prompt.

**Why:** PRODUCT.md says corrections should teach. Without this, triage only ever reflects the model's defaults, never how you actually file.

**Scope:**
- Detect corrections on each run and store them as examples in `TRIAGE_DATA_DIR`.
- Add the most relevant few examples to the classifier prompt.
- Count corrections over time in `triage:eval`, as a measure of whether triage is getting closer to how you file.
- Non-goals: fine-tuning a model.

**Touchpoints:** `src/triage/corrections.ts` (new), `src/triage/actionLog.ts`, `src/triage/taskClassifier.ts`, `src/triage/eval.ts`.

### 3. Dates and events

**Status:** Not built. The workspace has no event tag. Needs Tana and a model API.

**What:** recognize appointments, deadlines and birthdays, and give them an event tag with a date and time.

**Why:** dates are the next most mechanical signal after tasks.

**Scope:**
- Turn the single task classifier into a multi-type one.
- Each type is a small definition: its tag, its fields, and its rules for when a note counts.
- Set the boundary between a task with a due date and an event.
- Non-goals: syncing to an external calendar.

**Blocked on:** PRODUCT.md Q2 (whether one note can be more than one type) and Q3 (fixed schema or tags the agent creates; creating an event tag is a schema change).

**Touchpoints:** `src/triage/classifier.ts` (generalizes `taskClassifier.ts`), `src/triage/noteTypes/task.ts`, `src/triage/noteTypes/event.ts` (new).

### 4. Ideas

**Status:** Not built. The `#idea` tag exists with no fields.

**What:** recognize ideas, meaning things that could be tested and then kept or dropped. Tag them `#idea` and track where each one is in its life cycle.

**Why:** this is the first v1 type that needs judgment rather than pulling a date out of the text.

**Scope:**
- A status field (open, trying, kept, dropped) on `#idea`. That's a schema change, so it needs your OK.

**Blocked on:** PRODUCT.md Q4 (who decides whether an idea is kept or dropped).

**Touchpoints:** `src/triage/noteTypes/idea.ts` (new), `src/triage/classifier.ts`.

### 5. Theory

**Status:** Not built. The `#theory` tag exists with no fields. Depends on item 4.

**What:** link ideas that support or undercut each other into a theory, a chain of reasoning, using Tana references.

**Why:** this is the first triage that needs context beyond a single note. It's also the type that most clearly needs a graph to view it.

**Scope:**
- Search past ideas for related ones.
- Propose `supports` or `refutes` links, added as references. The note's own text is never edited.
- The theory node collects the chain.

**Touchpoints:** `src/triage/noteTypes/theory.ts`, `src/triage/relatedNotes.ts` (new).

### 6. Magic words

**Status:** Not built.

**What:** words or commands you define (`!review`, `idea:`) that set off a specific workflow or template. They're matched exactly, before any model runs.

**Why:** they're predictable shortcuts for when you already know what you want.

**Scope:**
- Rules live in a private config file in `TRIAGE_DATA_DIR`.
- A rule can apply a tag or insert a template.
- The matcher has no AI in it and is unit-tested.

**Blocked on:** you choosing the words and what each one does.

**Touchpoints:** `src/triage/magicWords.ts` (new), `src/triage/runTriage.ts`.

### 7. Continuous runner

**Status:** Not built.

**What:** run triage without being asked, as notes arrive, hourly or nightly.

**Scope:**
- A `--watch` mode or a scheduled job.
- Runs must be safe to repeat; item 1's skip rules already make re-running a no-op.

**Blocked on:** PRODUCT.md Q5 (cadence).

**Touchpoints:** `scripts/triage.ts`, `src/triage/runTriage.ts`.

### 8. Graph view of triaged notes

**Status:** Not built. Needs item 1 to define the export format. After that it's code-only and can be unit-tested.

**What:** `npm run triage:export` writes triaged notes and their links as `KnowledgeGraph` JSON to `TRIAGE_DATA_DIR`, and you drop that file into the viewer.

**Why:** the viewer becomes the window onto the organized notes. Note content reaches the browser through a file you choose, never through the repo.

**Scope:**
- New node types for task, event, idea and theory.
- Theory links map onto the existing `supports` and `refutes` edges.

**Touchpoints:** `src/types/graph.ts`, `src/constants/nodeTypes.ts`, `src/constants/graphDefaults.ts`, `src/utils/data/tanaGraph.ts` (new), `src/utils/data/graphFiles.ts`, `scripts/triage.ts`.

---

## Beyond v1

These are described in [`PRODUCT.md`](PRODUCT.md). Each gets full fields when it moves up.

- **9. Memory layer.** Continuous ingestion compacted into indexed memory files, each claim keeping its source IDs, plus on-demand critique. New `src/memory/`.
- **10. Voice notes.** Transcribe recordings, then triage them as text.
- **11. The secretary's diary (experiment).** Layered on the triage agent. The prompt and the design decisions are in PRODUCT.md.

---

## Priority

| Bucket | Items |
| --- | --- |
| Near | 1. Task-tagging POC · 2. Corrections |
| Mid (completes v1) | 3. Events · 4. Ideas · 5. Theory · 6. Magic words · 7. Continuous runner · 8. Graph view |
| Later | 9. Memory · 10. Voice · 11. Diary experiment |

Items aren't mirrored into Linear yet. Mirror one when it's ready to be picked up.

## Related docs

| Doc | Role |
| --- | --- |
| [`PRODUCT.md`](PRODUCT.md) | What the product is, its principles, open product questions, the diary experiment |
| [`README.md`](README.md) | The graph viewer's architecture and helper-function guide |
| [`AGENTS.md`](AGENTS.md) | Code conventions for contributors and agents |
