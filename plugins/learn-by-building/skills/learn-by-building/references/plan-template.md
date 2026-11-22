# Plan template

Copy this structure. Section headings and their order are fixed so every plan reads the same way; the content inside is yours. Text in `<angle brackets>` is a placeholder; *italic notes* explain what goes there and should not appear in the final plan.

---

```markdown
# <Topic title> — study plan

> **Status:** not started · **Created:** <YYYY-MM-DD> · **Project state at creation:** <e.g. "Phase 0: skeleton only">
> **Sandbox:** `sandbox/<topic-slug>/` · **Touches:** `<app paths this plan creates or edits>`

## At a glance

**End result.** <2–4 sentences: what will exist in the app when the plan is done, and what makes it architecturally good. Concrete — name the classes/files/behaviour.>

**Route.**
1. **S1 — <name>:** <one line: what you learn + what you build>
2. **S2 — <name>:** <…>
3. …

**Concepts you'll learn.**

| Concept | One-line meaning | Introduced in |
|---|---|---|
| <e.g. Structural typing (Protocol)> | <…> | S1 |

**Progress**
- [ ] S1 — <name>
- [ ] S2 — <name>
- [ ] …

## Decisions & assumptions

*Record what was agreed in the discussion, so the plan stands on its own.*

- **<Decision>:** <choice> — <why, one line>
- **Assumed:** <anything assumed rather than confirmed, e.g. prior knowledge>
- **Out of scope:** <what this plan deliberately does not cover, and where it might come later>

## Before you start

*Prerequisites: what must already exist or be installed, with the command to check it. If the project lacks something, either point to the stage that adds it or to another plan.*

---

## S0 — Prerequisites
*Only if the project lacks plumbing this topic needs. No Concept / Try it sections — just Apply it, Done when, and a 1–2 question checkpoint.*

---

## S1 — <Stage name>

**Goal:** <one sentence>

### Concept
<Plain-language explanation with the why, tied to this project. Optional small diagram.>

### Try it — sandbox
`sandbox/<topic-slug>/<file>.py`
```python
<complete, runnable code>
```
Run: `<exact command>` → expect: <what output to see>

Experiments:
1. <change X — predict first, then run>

### Apply it — in the app
Files: `<paths>`

1. **S1.1** <step — what to do, with the signature/shape when that's the point>
2. **S1.2** Write tests in `<path>`:
   - `test_<name>` — <what it asserts>
3. **S1.3** <…>

<details><summary>Hint for S1.x</summary>
<nudge, not the full solution>
</details>

### Done when
- [ ] <objectively checkable criterion, e.g. `uv run pytest tests/unit/test_x.py` passes>

### Checkpoint 🛑
1. <understanding question: why / what if / what would break>
   <details><summary>Answer</summary><answer></details>
2. …

**Stop here if** <when it's a good pause point>. **Re-read** <section/link> if <the questions felt shaky>.

---

## S2 — …
*(same shape)*

---

## Where this leaves you

<What you can now explain and build; how the result connects to the next topic(s) in the project's roadmap.>

## Pitfalls

- **<Common mistake>** — <symptom, and how to avoid it>

## Further reading

- <title> — <url> — <why it's worth reading>

## Notes & log

*For the user (and the AI on request) to append dated notes, questions, and deviations from the plan.*
```
