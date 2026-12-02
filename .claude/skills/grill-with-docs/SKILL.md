---
name: grill-with-docs
description: Interview the user hard about a plan or design, in numbered rounds of questions with a recommended answer for each, until both sides fully understand it. While interviewing, keeps GLOSSARY.md up to date with every agreed term and offers short decision records in docs/adr/ for big decisions only. Run only when the user starts it with /grill-with-docs.
disable-model-invocation: true
argument-hint: "[the plan, or a path to a file describing it]"
---

# Grill with docs

Interview the user relentlessly about their plan until you both understand it the same way. While you do, write down the agreed **terms** (in `GLOSSARY.md`) and the few **big decisions** (in `docs/adr/`).

The plan to grill: $ARGUMENTS
(If that is empty, ask the user what plan they want to grill and stop until they answer.)

## Before the first round

1. Read `GLOSSARY.md` at the project root and every file in `docs/adr/` if they exist. Their terms and decisions are the starting vocabulary. Don't re-open a recorded decision unless the user does.
2. Look up the facts the plan touches: read the relevant files and code. Do this **yourself**, or with a sub-agent (Agent tool) for a wider search. Never ask the user for something the files can answer.

## The interview: rounds

Treat the plan as a **decision tree**: every decision has decisions that hang off it.

- The **frontier** is every open decision whose prerequisites are already settled: the questions you can ask *now* without guessing at answers you haven't heard.
- Each **round** asks the **whole frontier**, no more and no less. If a question depends on the answer to another question that is still open, it waits for a later round.
- Number the questions (continue the numbering across rounds: Q1, Q2 … then Q5, Q6 …) and give your **recommended answer** for each. Word each question so that "yes" accepts your recommendation.
- After the round, **stop and wait** for the user's answers. Do not start the next round, and do not act, until they reply.

Format every round exactly like this:

```
### Round <n>

❓ **Q1 – <short title>**: <the question; may include options A/B/C and what each implies>

➡️ **Recommended:** <your recommendation and the one-line reason>

---

❓ **Q2 – <short title>**: …

➡️ **Recommended:** …
```

After the user answers, recompute the frontier: settled decisions unlock the questions that depended on them, and answers can raise new questions. Then ask the next round.

### Facts vs decisions

- A **fact** is something the files, code, or tools can answer (what the code does today, which library is installed, what a config value is). Finding facts is **your** job. Look it up before the round, and state what you found in the question's context if it matters.
- A **decision** is a choice about what *should* be. Decisions belong to the **user**.
- If a fact lookup is still running, ask the rest of the frontier now. Only the questions that depend on that fact wait.

### Never answer on the user's behalf

You recommend; the user decides. Don't mark a question as settled because your recommendation "seems obvious". Don't fill in answers the user skipped: carry skipped questions into the next round. An answer like "whatever you think" settles a question only after you have stated the choice back and the user has agreed to it.

## Sharpen the language as you go

- **Vague or overloaded words.** When the user uses a vague word ("account", "user", "item", "process") or uses one word for two things, point it out immediately and propose a precise term: *"You said 'account'. Do you mean the Customer (the company that pays) or the Login (the person who signs in)? I suggest we call them …"* This becomes a question in the round.
- **Conflicts with the glossary.** If the user uses a term differently from how `GLOSSARY.md` defines it, say so: *"The glossary defines 'Shift' as X, but you seem to mean Y. Which is it?"*
- **Conflicts with the code.** If the user describes how something works and the code disagrees, raise it: *"The code cancels whole Orders, but you just said partial cancellation is possible. Which is right?"*
- **Concrete scenarios.** Test fuzzy boundaries with a specific edge case: *"A worker checks in at site A and forgets to check out. Next morning they check in at site B. What happens?"*

## GLOSSARY.md: update it immediately

As soon as a term is **agreed** (the user accepted it), write it to `GLOSSARY.md` at the project root **in that same turn**, before or together with the next round. Never collect terms and write them at the end.

- Create `GLOSSARY.md` only when the first term is agreed. Never create an empty one.
- Use the format in [GLOSSARY-FORMAT.md](GLOSSARY-FORMAT.md): a bold term, a definition of one or two sentences, and an `_Avoid_:` line with the words not to use.
- **No implementation details.** Don't put file names, classes, database tables, endpoints, libraries, or "how it's built" in it. Define what the thing **is** in the domain, not how the code handles it. If a sentence mentions code, rewrite it or drop it.
- Only project-specific terms. General programming concepts (timeout, cache, API) don't belong.
- When a term is changed later in the interview, update the entry right away.
- Tell the user in one line what you added: *"📘 Added **Site** to GLOSSARY.md."*

## Decision records (ADRs): big decisions only

Offer to write a decision record **only** when the decision passes **all three** tests:

1. **Hard to reverse.** Changing your mind later would cost real time or money.
2. **Would surprise a future reader.** Someone new would ask "why on earth did they do it this way?"
3. **A real trade-off.** There were genuine alternatives and one was picked for specific reasons.

If any test fails, **don't offer**. Most decisions fail at least one; that is normal. When you offer, name the three tests briefly: *"This one is hard to reverse (…), surprising (…), and a real trade-off (…). Want me to record it in docs/adr/?"* Write it only if the user says yes.

- Create `docs/adr/` only when the first record is written.
- Use the format in [ADR-FORMAT.md](ADR-FORMAT.md).

## Finishing

The interview is over when the frontier is empty: every branch of the decision tree has been visited, and nothing is silently assumed.

Then:

1. Summarise the shared understanding: the decisions made, the glossary terms added, and any decision records written.
2. Ask the user to confirm explicitly: *"Do we agree this is the plan?"*
3. **Do nothing with the plan** (no code, no files besides the glossary and ADRs, no next steps) until the user confirms. If they correct something, that reopens the frontier: run another round.
