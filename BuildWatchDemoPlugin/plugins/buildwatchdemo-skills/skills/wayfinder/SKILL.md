---
name: wayfinder
description: Plan a big, vague idea across several sessions. "start" turns a loose idea into an end goal plus a list of open questions saved in .plans/<name>/; "continue" picks the next open question, settles it with the user, records the decision and updates the plan. One question per session; decisions only, no building. Run only when the user starts it with /wayfinder.
disable-model-invocation: true
argument-hint: "start <loose idea> | continue [plan-name] [question number]"
---

# Wayfinder

Some ideas are too big and too vague for one session ("design a new training module", "rebuild our onboarding"). Wayfinder doesn't build them. It **plans** them: it records the open decisions as files and settles them **one per session**, together with the human, until nothing is left to decide.

Arguments: $ARGUMENTS

## Ground rules (apply in both modes)

- **Plan, don't build.** The output is decisions in markdown files. Don't write code, content, designs or other deliverables. When you feel the pull to "just do it", that's the signal the plan is ready to hand off.
- **The human decides.** You ask questions and may suggest options with a recommendation. You never answer a question on the user's behalf, never mark a question as decided without the user's explicit answer, and never fill in a decision the user skipped.
- **One question per session** (in Continue mode). After settling it and updating the files, **stop**, even if the next question looks easy.
- **The files are the memory.** Everything a fresh session needs must be in `.plans/<name>/`. Never rely on what was said in an earlier conversation.
- **Look up facts yourself.** If the files or code in the project can answer something, read them; only ask the user for decisions.

## Choose the mode

- Arguments start with `start`, or the user describes a new idea → **Start mode**.
- Arguments start with `continue`, or name an existing plan → **Continue mode**.
- No arguments: list the folders in `.plans/` (if any) and ask: *"Start a new plan, or continue one of these: …?"* Then wait.

## Files

```
.plans/<plan-name>/
├── OVERVIEW.md
└── questions/
    ├── 01-<slug>.md
    ├── 02-<slug>.md
    └── …
```

`<plan-name>` is a short kebab-case name (e.g. `new-training-module`). Question files are numbered in the order they were created, starting at `01`, and never renumbered.

### OVERVIEW.md: keep it short

The overview is an **index**, not a store. Each decision lives in **its question file only**. The overview gives one short line and a link; it never copies the reasoning, options or details.

```markdown
# <Plan title>

## End goal
<1–3 sentences: what "done" looks like for this plan, i.e. the decisions needed before someone can build it.>

## Decisions so far
- [Q01 – <question title>](questions/01-<slug>.md): <one-line gist of the decision>

## Open questions
- [Q02 – <question title>](questions/02-<slug>.md)
- [Q03 – <question title>](questions/03-<slug>.md) (waits for Q02)

## Out of scope
- <thing deliberately excluded>: <one-line reason>
```

- `Decisions so far` starts empty (`_None yet._`).
- `Out of scope` is optional. Use it for things the user ruled out, so later sessions don't re-open them.
- Keep the whole overview roughly one screen long.

### Question file (questions/NN-slug.md)

```markdown
# Q<NN> – <question title>

Status: open            ← open | decided | dropped
Depends on: none        ← or e.g. Q02, Q03 (must be decided first)

## Question
<The decision to make, stated precisely. 1–3 sentences.>

## Context
<Optional: short background, facts found, options known so far.>

## Decision
<Empty until settled. Then: the decision in the user's terms, the main reason, and the date (YYYY-MM-DD).>
```

## Interview style (both modes)

Use the same interview approach as grill-with-docs: questions in **numbered rounds**.

- A round asks every question that can be answered now. A question that depends on an answer you don't have yet waits for a later round.
- Each question gets your **recommended answer**, worded so that "yes" accepts it:
  ```
  ❓ **1 – <title>**: <question, with options if useful>
  ➡️ **Recommended:** <recommendation + one-line reason>
  ```
- After a round, **stop and wait** for the user's answers.
- Challenge vague words: if the user says something ambiguous ("better onboarding", "the users"), point it out and propose a precise wording.

## Start mode

The user gives a loose idea.

1. **Pin down the end goal.** Interview the user in rounds until the end goal is concrete: who it's for, what "done" looks like for this plan, what's explicitly out of scope, and any hard constraints (deadline, budget, tools). Stop after each round and wait.
2. **Map the open decisions.** Once the end goal is agreed, run one more round that surveys the whole idea **breadth-first** (don't go deep on any one topic). The aim is to surface the decisions that must be made before the idea can be built. You don't settle them now.
3. **Check it's big enough.** If only one or two small decisions come up, say so: *"This fits in one session; you may not need a plan."* Ask how the user wants to proceed.
4. **Write the files:**
   - Create `.plans/<plan-name>/OVERVIEW.md` with the agreed end goal, `Decisions so far: _None yet._`, every open question as a linked line (showing what it waits for), and `Out of scope` if anything was ruled out.
   - Create one `questions/NN-<slug>.md` per open decision, with `Status: open`, its `Depends on:` line, the precise question, and a short context. Order the numbers so that questions without dependencies come first.
   - If you can't phrase a future decision precisely yet, don't make a question file for it. Leave it out until a later decision makes it clear.
5. **Stop.** Show the file tree and the overview, and tell the user how to continue: `/wayfinder continue <plan-name>`. Don't start answering any question in this session.

## Continue mode

1. **Open the plan.** Find `.plans/<plan-name>/OVERVIEW.md`. If no name was given and there is exactly one plan, use it; if there are several, ask which. Read the overview **only**, not every question file yet.
2. **Pick one question.**
   - If the user named one (e.g. `continue new-training-module 3`), use it.
   - Otherwise take the **lowest-numbered open question whose dependencies are all decided**. Open its file to check its status and `Depends on:` line.
   - If no open question is left, say the plan is complete, summarise the decisions in one line each, and suggest the next step (hand off for building). Then stop.
   - Tell the user which question you're taking and why.
3. **Read what you need.** Open the chosen question file, plus any decided question files it depends on or that are clearly related. Look up relevant facts in the project yourself.
4. **Discuss it with the user** in numbered rounds (see Interview style) until the user has made the decision. Several rounds are fine; stay on this one question. If the discussion turns up a different decision, note it as a new question instead of settling it now.
5. **Record the decision.**
   - In the question file: fill in `## Decision` (the user's decision, the main reason, today's date) and set `Status: decided`.
   - In `OVERVIEW.md`: move the question's line from `Open questions` to `Decisions so far` as `- [QNN – title](questions/NN-slug.md): <one-line gist>`. Keep it to one line.
6. **Update the plan.**
   - New decisions that came up → new question files (next free number, `Status: open`) and new lines under `Open questions`.
   - Questions made pointless by this decision → set `Status: dropped` with a one-line reason in the file, and remove them from `Open questions` (add an `Out of scope` line if the user ruled them out).
   - Update `Depends on:` lines that this decision changes.
7. **Stop.** Show the changed files (the updated overview, and the decided question file), name the next open question, and tell the user to run `/wayfinder continue <plan-name>` in a new session. **Don't start the next question**, even if the user's last answer seems to cover it.
