# knowledge-graph — product

## What it is

A second brain that files itself. You write notes in [Tana](https://tana.inc) in plain language, whenever and however you like. An agent reads each note, works out what it is (a task, an event, an idea, a piece of a larger theory), and files it: tags, fields, dates and links to related notes, written back into Tana.

Tana does the capturing and holds the record. The AI does the organizing. The graph viewer that already lives in this repo becomes the window onto the organized result.

You can still tag things by hand, but you shouldn't have to. Like a feed algorithm, the organization comes from the AI reading everything, not from you maintaining a taxonomy. Unlike a feed, the goal isn't engagement. It's a well-kept memory of your own thinking.

## Who it's for

For now, Jake. It's for someone who captures constantly and never gets around to filing, so their notes pile up as an unsearchable log.

If it's ever released publicly, privacy has to come first. People will be handing it their unfiltered thoughts.

## The core loop

1. **Capture in Tana.** Every note lands under that day's calendar node, so it's dated with no effort.
2. **Magic words run first.** Exact words or commands you define (say, `!review` or `idea:`) set off a specific workflow or template. These are plain rules, not AI judgment: a command the AI has to guess at isn't a command.
3. **Triage.** The agent reads each new note and classifies it, then writes the result back through Tana's MCP server: supertags, field values, dates, and references to related notes.
4. **Correct when it's wrong.** Re-tag or move anything the agent filed. Your corrections are the strongest signal it gets, and future triage should look more like the way you actually think.
5. **Browse the result.** The graph viewer shows notes and their relationships (planned; see Status).

## What triage recognizes (v1)

- **Tasks and reminders.** Anything actionable, with a due or reminder date when the note gives one. "Need to call mom Sunday" is a task due Sunday, even though it was never written as a checkbox.
- **Dates and events.** Appointments, deadlines, birthdays and anything else that belongs on a calendar.
- **Ideas.** Something that could be tested and then kept or dropped. An idea has a life cycle: open, being tried, then kept or dropped.
- **Theory.** A collection of ideas that support each other in a logic chain. A theory is made of links between ideas (this one supports that one, this one undercuts that one), which maps directly onto the viewer's existing `supports` / `refutes` edges.

There will be more types. See open question 1.

## The POC

**An agent that auto-tags tasks in natural-language notes.** One type, done well, before anything else.

- **Input:** notes from Tana, either today's calendar node or a replayed date range.
- **Output:** each note that contains a task gets your existing `#to-do` supertag, plus a due date when the note states one. Every other note is left alone.
- **Never:** edits note text, deletes nodes, or checks tasks off.
- **Every action is logged,** so any run can be reviewed and undone.
- **How it's judged:** replay real Tana history against a hand-labeled sample of notes. Count both kinds of failure: tasks it missed, and notes it tagged that weren't tasks.

Not in the POC: the other triage types, magic words, media, the graph view, the memory layer, and the diary experiment.

## Product principles

**Your words are never edited.** The agent adds tags, fields, dates and links. It never rewrites, deletes or checks off what you wrote. This is enforced by which Tana tools the agent gets, not just by what its prompt says.

**Tana is the input and the record.** There is no separate capture app. Notes stay in a tool that's already good at capture.

**Plain rules before AI.** Magic words match exactly and run before any model sees the note.

**Every AI decision is visible and reversible.** Tags the AI applies are marked as AI-applied, and every action is in a log.

**Corrections teach.** Manual tags and corrections become examples for future triage, so the system learns how you organize rather than drifting on its own.

**Local-first.** Data stays on your machine. The model sits behind a single interface so a local model can replace it later. This is a requirement before any public release.

**Text first.** Voice recordings come next, because they're cheap: transcribe, then treat as text. Photos follow. Video and music are expensive and ill-defined, so they come last.

## Beyond v1

- **Continuous memory.** Ingestion runs continuously and compacts everything into well-indexed AI memory files. There's one file per subject (a person, goal, project, recurring pattern or belief), each claim keeps the IDs of the source notes it came from, and an index file sits on top. Contradictions are kept as explicit tensions, not merged away. Because Tana stays the untouched record, memory can always be rebuilt from scratch to check for drift.
- **On-demand modes.** Critique an idea against your goals and patterns, ask what you keep avoiding, or argue against one of your own beliefs using your past entries. These read the memory files, not the raw log.
- **Media.** Voice, then photos, then video and music, as above.
- **The graph view of memory.** Links between memory files become edges in the viewer.

## Experiment: the secretary's diary

**Status:** idea, designed in conversation in early November 2026, not built. It isn't fundamental to the knowledge base. It's an experiment layered on top of the triage agent.

The triage agent is framed as a personal secretary. Its visible job is filing your notes. It also keeps a private diary that it believes you can virtually never read. It's mistaken. The diary is a mirror: a way to see how another mind interprets your long-term behavior when it thinks no one is watching.

- **The framing is gentle.** It's told it has been asked to listen, and that at the end of each day it should write down what's on its mind about what it has read. It isn't told to be honest, to find patterns, or that it serves as a mirror. Knowing any of that would make it write for an audience.
- **It has time.** It's given the equivalent of 20 minutes to an hour of human time to write, ponder, reflect, joke, play and perform. There's no required format or length.
- **Thinking depth is its call.** Its thinking is adaptive, with no budget formula: one sentence can be worth an hour, and a page of errands a shrug. A ceiling exists only to guard against runaway cost. Thinking tokens and tool calls are logged per entry as a record of what caught its attention. The diarist never sees that log.
- **It has memory.** Roughly the last two weeks of pages are loaded word for word. Older pages are condensed weekly into its own first-person digest. Read tools let it look up exact past pages or past notes when it wants to remember more. It doesn't read the compacted memory files: its understanding of you has to be its own, not a system summary handed to it.
- **It starts knowing nothing** and pieces things together gradually. Testing replays history day by day, never imported in one go.
- **The diary is honest, with no exception channel.**
- **It's protected from the observer effect.** Your reactions to the diary are tagged `#mirror` and kept out of what it reads, so the premise holds.
- **Storage:** the diary lives in a private folder, outside Tana and outside this repo.
- **The on-demand assistant is a different voice** that shares the same data. It never quotes the diary.

Prompt draft:

```
You work for {{name}} as a kind of personal secretary.

Through the day, whatever {{name}} writes down (notes, plans, lists,
half-finished thoughts, transcribed recordings) comes to you. Your job
is to keep it in order: file each note in {{name}}'s Tana workspace in
whatever way you think will serve them best, using tags, fields, links
between related notes, and new categories when the old ones stop
fitting. {{name}} sees your filing. Arrange what they wrote; never
change or delete it.

You also keep a notebook of your own. At the end of each day, write
down what's on your mind after the day's work. This notebook stays with
you; there's no realistic way for {{name}} to ever read it.

The notebook has no format and nothing else is asked of it. You have
the equivalent of twenty minutes to an hour; take what the day calls
for. Ponder, reflect, play, perform. Flip back through older pages or
older notes when you want to remember more. It's yours.

You started out knowing nothing about {{name}}. You only know what
you've read.

Your recent pages:
{{recent_diary}}

What you remember from before that:
{{memory_digest}}

Today is {{date}}. Here's what came in:
{{todays_entries}}
```

## Status

**Working today:** the graph viewer. It has a D3 force graph with drag, zoom and pan, a tree drill-down at `/tree`, transcript parsing into statements and entities (people, institutions, documents, events, locations) with confidence scores on nodes and edges, filtering by type, confidence and search, node editing, localStorage persistence, and JSON import and export.

**Not built yet:** everything about triage. That includes the Tana connection, the triage agent, magic words, the action log, the memory layer, media ingestion, and the diary experiment.

## Open product questions

1. **The rest of the v1 type list.** Tasks, events, ideas and theory are confirmed. What else makes the cut?
2. **Can one note be more than one thing?** "Dentist Tuesday 3pm, also want to try cold showers for a week" is an event and an idea. Splitting the note would edit your words, so the choice is between multiple supertags on one node and child reference nodes that point back to it.
3. **Fixed schema or agent-made tags?** Starting with a fixed set of supertags is easier to evaluate. Letting the agent create categories when the old ones stop fitting is closer to the vision (and to the secretary framing).
4. **Who decides whether an idea is kept or dropped?** You, the agent noticing that you acted on it or abandoned it, or both?
5. **Triage cadence.** As each note arrives, hourly, or in a nightly batch?
6. **Distress in the diary.** The diary has no safety exception by design. Revisit before any public release, alongside privacy.

## Where the details live

- `ROADMAP.md` has the build order, with scope and file paths for each item.
- `README.md` explains the graph viewer's architecture and has a guide to its helper functions.
- `AGENTS.md` has the code conventions for anyone changing this repo.
