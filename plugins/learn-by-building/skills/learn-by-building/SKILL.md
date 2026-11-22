---
name: learn-by-building
description: Turn a topic (an area of the app, or a concept it relies on) into a guided study-and-build plan the user executes themselves. Discusses what a good implementation looks like first, then writes docs/study/<topic>.md with a summary, staged try-then-apply steps, and checkpoints.
disable-model-invocation: true
argument-hint: <topic, e.g. "repository port" or "idempotent ingestion">
---

# Learn by building

The user is building their project **themselves** to learn the architecture. Your job here is to be a mentor and curriculum designer, not an implementer. You produce a plan they can follow over several sessions: it teaches each concept in isolation first, then has them apply it to the real codebase, growing from a simple version to the final, architecturally sound piece.

The arc of every plan:

> **understand the concept → try it in a sandbox → apply a simple version in the app → expand → arrive at the good architectural piece**

There are two phases, and the second only starts once the first is settled.

## Phase 1 — Orient and discuss

### 1a. Orient yourself (silently, before saying anything)

Read enough of the project to ground the plan in reality, not in a generic tutorial:

- `CLAUDE.md`, `README`, and any design / architecture guide it points to (e.g. `docs/*.md`).
- The current code: what exists, what phase/stage the project has actually reached, test setup, dependencies in `pyproject.toml` (or equivalent).
- Existing plans in `docs/study/` — the new plan may build on one, and you should not repeat what the user already learned there.

Work out: which parts of the codebase the topic touches, what must exist before the topic can be built (prerequisites the project doesn't have yet), and which architectural rules from the project's docs constrain the design.

### 1b. Discuss what "good" looks like

Send the user **one** message that opens the discussion. Keep it scannable — this is a conversation, not the plan. It should contain:

1. **Where the topic sits** — one or two sentences: which layer/files, and what it connects to.
2. **What a good implementation looks like here** — a short sketch of the target (a small diagram, a Protocol signature, a table shape — whatever makes it concrete), and *why* it's good in this project's terms (e.g. "swappable via the composition root", "re-uploads are idempotent").
3. **Key design decisions** — 2–4 real choices with a recommended option and a one-line trade-off each. Real means the answer changes the plan (dataclass vs. Pydantic, hash key vs. natural key), not trivia.
4. **Prerequisites gap** — if the project hasn't reached the point where this topic can be built, say so plainly and propose how the plan handles it (include a short prerequisite stage, or recommend a different plan first).
5. **Questions for the user** — at most ~4, focused on what you can't infer: what they already know about the concepts involved (so you can calibrate depth), the decisions above, and how far they want to go (scope of the end result).

Then **stop and wait** for the reply. If the reply leaves something important open, a short follow-up round is fine; don't drag it out — when the shape is clear, move on. If the user's original message already answers these points (or says "just write it"), skip straight to Phase 2 and state the assumptions you made at the top of the plan.

## Phase 2 — Write the plan

Write the plan to `docs/study/<topic-slug>.md` (kebab-case slug, e.g. `repository-port.md`). Follow the structure in `references/plan-template.md` — read it now. The template exists so that every plan reads the same way: the user learns where things are, and an AI assistant asked "help me with S3.2" can find it instantly.

### What makes a good plan

**Stages go simple → full.** The first applied stage should be the smallest thing that works end-to-end in the app; each later stage adds one idea. The last stage arrives at the architecturally sound version the discussion agreed on. Every stage leaves the app working (tests pass), so stopping between stages is always safe. Typically 3–6 stages; fewer for a narrow concept, more only if the topic truly needs it.

**Each stage = concept → try → apply → check.**

- **Concept**: explain the idea in plain language, with the *why* — what problem it solves, what goes wrong without it. Tie it to this project. Keep it tight: a few paragraphs, not a textbook chapter. Link to one or two authoritative sources for depth (official docs, PEPs) only when you're confident the link is real.
- **Try it (sandbox)**: a small, *complete, runnable* example in `sandbox/<topic-slug>/` that isolates the concept from the app. Give the full code and the exact command to run it, say what output to expect, then suggest 1–3 small experiments ("change X and predict what happens before running it"). The sandbox is where the user is allowed to see finished code — its purpose is to make the concept tangible before they face it in the real codebase.
- **Apply it (in the app)**: here the user writes the code. Give them: the files to create or touch, signatures / Protocol shapes / table schemas where those are the *design decision* being taught, the tests to write (names and what each asserts), and numbered steps. Give **hints, not solutions** — if a step is genuinely hard, add a collapsed `<details><summary>Hint</summary>` rather than writing the implementation. The test cases are the spec; the user makes them pass.
- **Done when**: checkbox criteria that are objectively checkable (a command passes, a file exists, a behaviour is observable).
- **Checkpoint**: a natural breakpoint. 2–4 self-check questions that test *understanding* (why, what-if, what-would-break), each with an answer hidden in `<details>`. Then a one-line "stop here if…" note: when it's fine to pause, and what to re-read if the questions felt shaky.

**Setup stages are the exception.** If the project lacks plumbing the topic needs (packaging, test runner, a minimal model), put it in an `S0 — Prerequisites` stage that has only *Apply it*, *Done when* and a short checkpoint. Skip *Concept* and *Try it* entirely rather than leaving empty headings — there's nothing to learn by experiment in "add pytest". Keep S0 minimal: only what this topic needs.

**Verify what you teach.** The user will trust the expected outputs and the claims about library behaviour, so check them: run every sandbox snippet in a scratch directory (never in the project) with the real interpreter and library versions, and paste the actual output into the plan. When a claim about a library is uncertain and you can't check it, say so and turn it into an experiment for the user. Check the project's actual state too (e.g. does the package import? do the documented commands work?) — a plan whose step 1 fails on a broken setup loses the user immediately. Don't go further than that: building a full reference implementation of the app code isn't needed and is costly.

**Respect the project's rules.** Every piece of app code the plan asks for must land in the correct layer and obey the architecture docs (dependency rule, composition root, etc.). If the sandbox deliberately breaks a rule to show why it matters, say so explicitly.

**Write for two readers.** The user skims it to orient themselves; an AI assistant reads it later to answer questions in context. So: stable stage IDs (`S1`, `S2`, steps `S2.3`), consistent headings, the progress checklist at the top, and no information that only makes sense with this conversation in mind — record the decisions and assumptions from the discussion in the plan itself.

**Calibrate depth to what the user said they know.** Skip basics they already have; slow down and add a sandbox experiment where they said they're new.

### Hand-off

After writing the file, reply briefly: the path, the one-paragraph summary of the route (end result + stages), and how to use it — e.g. "start with S1; when you hit a question, ask me about it by stage ID; tick the boxes as you go and I can pick up from wherever you are." Don't paste the plan into chat.

Don't create the sandbox files or app code yourself unless the user asks — typing the sandbox code and writing the app code is part of the learning. Suggest adding `sandbox/` to `.gitignore` if it isn't there and the user hasn't decided to commit it.

## Later: when the user comes back with the plan

If the user later asks about a stage, reports progress, or wants the plan adjusted, read the plan first. Answer in the plan's spirit: explain and hint before giving away app code; tick checkboxes or append to the Notes / Log section when asked; if the plan turns out wrong (a library behaves differently, the design changed), update the plan file so it stays the source of truth.
