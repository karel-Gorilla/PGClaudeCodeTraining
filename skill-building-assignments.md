# Skill-Building Assignments

Five assignments, ordered from easiest to hardest. Each one asks you to build a Claude Code skill: a `SKILL.md` file (plus any supporting files) in `.claude/skills/<skill-name>/`.

For every assignment:
- Give the skill a clear `name` and `description` in its frontmatter. The description decides when Claude uses the skill, so write it with care.
- Test the skill in a fresh session, not the one you built it in.
- Hand in the skill folder and the demo the assignment asks for.

---

## Assignment 1: Grill with docs

### The problem
When you plan something with an agent, two things tend to go wrong:
- The agent accepts your plan too easily and starts building on assumptions you never checked.
- The words you use drift during the conversation. "Account" means one thing at the start and something else by the end, and none of it gets written down.

Build a skill that **interviews the user hard about a plan** until both of you fully understand it. While it does that, it **writes down the agreed terms and important decisions**.

### What the skill must do
1. **Ask questions in rounds.** Each round contains every question that can be asked right now. Number the questions and give a recommended answer for each. Wait for the user's answers before starting the next round.
2. **Respect the order of questions.** If a question depends on the answer to another open question, it waits for a later round.
3. **Look up facts yourself.** If the answer is in the files or the code, the agent finds it. It only asks the user for **decisions**, never for facts it could look up.
4. **Never answer on the user's behalf.** The agent recommends; the user decides.
5. **Keep a glossary.** When a term is agreed, the agent adds it to `GLOSSARY.md` straight away, during the conversation, not at the end. Each entry is a one- or two-sentence definition plus the words to avoid. The glossary contains no implementation details.
6. **Challenge vague words.** If the user uses a vague or conflicting term, the agent points it out and proposes a precise one.
7. **Record big decisions, but only big ones.** The agent offers to write a short decision record in `docs/adr/` only when a decision meets all three of these tests:
   - It's hard to reverse.
   - It would surprise a future reader.
   - It was a real trade-off between alternatives.
8. **Finish with confirmation.** The interview ends when no open questions are left. The agent does nothing with the plan until the user confirms you both agree.

### Constraints
- The skill only runs when the user starts it.
- Create `GLOSSARY.md` and `docs/adr/` only when there's something to put in them.

### What to hand in
- `SKILL.md`
- A demo on a real plan: the conversation, plus the `GLOSSARY.md` and any decision records it produced.

### How it will be judged
- Questions come in numbered rounds with a recommendation each, and the agent waits between rounds.
- The agent never asks the user something it could have looked up.
- The agent never answers its own questions.
- The glossary is updated during the conversation, not in one batch at the end.
- The glossary contains no implementation details.
- A decision record is only offered for decisions that pass all three tests, not for every decision.

---

## Assignment 2: Code review

### The problem
A code change can go wrong in two separate ways:
- It **breaks the project's rules**: naming, structure, conventions.
- It **does the wrong thing**: it misses requirements, or adds things nobody asked for.

A normal review mixes these together, so one kind of problem hides the other. Clean code that builds the wrong feature looks fine. A correct feature written messily gets rejected for the wrong reason.

Build a skill that **reviews a code change on two separate axes** and reports them side by side.

### What the skill must do
1. **Find the starting point.** The user names what to compare against: a branch, commit or tag, such as `main`. If they don't name one, the skill asks.
2. **Check before reviewing.** The skill confirms the starting point exists and that there are changes to review. If not, it stops with a clear message.
3. **Find the rules.** The skill looks for files that describe how code should be written, such as `CODING_STANDARDS.md` or `CONTRIBUTING.md`.
4. **Find the spec.** The user passes the path to the issue or spec the change was meant to implement. If they don't, the skill asks. If there is no spec, the skill says so and skips that axis.
5. **Review the Standards axis.** List every place where the change breaks a written rule. Cite the rule: which file and which rule.
6. **Review the Spec axis.** List:
   - requirements that are missing or only partly done
   - behaviour nobody asked for
   - requirements that seem to be implemented but look wrong

   Quote the line from the spec for each finding.
7. **Report both axes separately**, under `## Standards` and `## Spec`. Don't merge or re-rank the findings. End with one line per axis giving the number of findings and the worst one.

### Constraints
- Each axis is reviewed independently, so findings on one axis don't influence the other.
- The skill should trigger by itself when the user asks something like "review my branch", so write the description with that in mind.

### What to hand in
- `SKILL.md`
- A small test project containing:
  - a `CODING_STANDARDS.md`
  - a spec
  - a branch with **planted problems**: at least one rule violation, one missing requirement and one unrequested extra
- The review the skill produced on that branch.

### How it will be judged
- All the planted problems are found and land on the right axis.
- Every Standards finding cites a rule, and every Spec finding quotes the spec.
- The two axes are reported separately, with no single "worst issue overall".
- A starting point that doesn't exist, or a branch with no changes, stops the skill with a clear message.
- With no spec, the Spec axis is visibly skipped, not made up.
- The skill triggers on "review my branch" without being named.

---

## Assignment 3: Diagnosing bugs

### The problem
When an agent meets a hard bug, it usually reads some code, comes up with one theory and starts changing things. Often the theory is wrong, the "fix" fixes nothing, and the code ends up full of leftover debug logs.

Build a skill that makes the agent **debug with discipline**. First it makes the bug happen on demand. Then it tests theories one at a time, and only then does it fix anything.

### What the skill must do
1. **Build a reproduction first.** Before forming any theory, the agent creates **one command** that shows the user's exact symptom. That might be a failing test, a script or a curl call. The agent runs it and shows the command and its output. It goes no further until this exists.
2. **Check it's the right bug.** The reproduction must show the failure the user described, not a different failure nearby.
3. **Come up with several theories.** The agent lists 3 to 5 possible causes, ranked by likelihood. Each one includes a prediction: "If X is the cause, then changing Y will make the bug disappear." The agent shows the list to the user before testing, because the user may know things that change the order.
4. **Test one theory at a time.** Change one thing per test. Every debug log the agent adds is tagged with a unique prefix, such as `[DEBUG-a4f2]`, so all of them can be found and removed later.
5. **Write the test before the fix.** Write a test that fails because of the bug, watch it fail, apply the fix, then watch it pass. Then run the original reproduction command again.
6. **Clean up.** Remove every tagged debug log and delete any throwaway scripts. Write down which theory turned out to be correct, for example in the commit message.
7. **Stop when stuck.** If the agent can't reproduce the bug, it says so, lists what it tried and asks the user for help. It doesn't guess.
8. **Hide secrets.** Never show passwords, tokens or keys in output. Write `<REDACTED>` instead.

### Constraints
- The skill should trigger by itself when the user says something like "this is broken" or "debug this".

### What to hand in
- `SKILL.md`
- A small project with a **planted bug** that isn't obvious from the error message.
- The session where the skill finds and fixes it.

### How it will be judged
- No theorising before the reproduction command exists and has been run.
- Several theories, each with a prediction, are shown before any testing.
- The test fails before the fix and passes after it.
- No tagged debug logs remain at the end. Search for the prefix to check.
- When the bug can't be reproduced, the skill stops and asks instead of guessing.
- The skill triggers on "debug this" without being named.

---

## Assignment 4: Improve codebase architecture

### Background
A **module** is anything with an interface and an implementation: a function, a class or a folder.
- A **deep module** hides a lot of behaviour behind a small, simple interface. It's easy to use and easy to test.
- A **shallow module** has an interface almost as complicated as what's behind it. It mostly passes things along, and to understand it you have to jump between many files.

The **deletion test** tells the two apart. Imagine deleting the module:
- If its complexity would reappear in every place that uses it, the module was earning its keep.
- If the complexity would just move somewhere else, the module was shallow.

### The problem
Codebases slowly fill up with shallow modules. They make the code harder to understand, harder to test and harder for an AI to find its way around. Nobody notices until changing anything becomes painful.

Build a skill that **scans a codebase for shallow modules**, proposes a few improvements and then talks through the one the user picks.

### What the skill must do
1. **Decide where to look.** If the user names an area, look there. Otherwise, start with the files that have changed most in recent commits. Improving those pays off soonest.
2. **Look for friction**, including:
   - places where understanding one concept means jumping between many small files
   - modules whose interface is nearly as complex as their implementation
   - code that's hard to test through its current interface
3. **Present the candidates** in a markdown report. For each candidate, include:
   - the files involved
   - the problem
   - the proposed change, in plain language
   - the benefits
   - a strength rating: `Strong`, `Worth exploring` or `Speculative`

   End with a top recommendation and the reason for it.
4. **Stop and ask.** Don't design new interfaces or change any code yet. Ask the user which candidate to explore.
5. **Talk it through.** Once the user picks a candidate, interview them about it: constraints, what the improved module should look like, and which tests would still work. Ask questions; don't start refactoring.

### Constraints
- The skill only runs when the user starts it.
- The report must not end up inside the project folder.

### What to hand in
- `SKILL.md`
- The report it produced on a real codebase, and the conversation about one candidate.

### How it will be judged
- Every candidate names specific files, not vague areas.
- The reasoning uses the deletion test, not just "this file is long".
- The report ends with a clear top recommendation.
- No code is changed and no interfaces are designed before the user picks a candidate.
- After the pick, the agent asks questions instead of refactoring.

---

## Assignment 5: Wayfinder

### The problem
Some ideas are too big and too vague to finish in one agent session, like "design a new training module" or "rebuild our onboarding process". If you tell an agent to just do it, it guesses at decisions it should have asked about. It also loses track once the session ends.

Build a skill that **plans** this kind of work across several sessions. It records the open decisions in files and settles them one by one by talking with the human.

### What the skill must do
1. **Two modes**
   - **Start:** the user gives a loose idea. The skill asks questions to pin down the end goal. It then writes down the open decisions as a list of questions and stops.
   - **Continue:** the skill opens the plan, picks the next open question and discusses it with the user. It writes down the decision and updates the plan.
2. **Saved in markdown files**, in a folder such as `.plans/<name>/`. Keep one overview file and one file per question. A new session must be able to continue using only these files.
3. **The overview file** holds:
   - the end goal
   - the decisions made so far, each as one line linking to its question file
   - the questions still open
4. **Each question file** holds the question and, once it's settled, the decision.
5. **The human decides.** The agent asks questions and may suggest options, but never answers on the user's behalf.
6. **Plan, don't build.** The output is decisions, not working results.

### Constraints
- Each session settles **one** question.
- The skill only runs when the user starts it.
- Tip: you can reuse your skill from Assignment 1 for the conversations.

### What to hand in
- `SKILL.md`
- A demo on a real idea: one start session and two continue sessions. Show the files after each one.

### How it will be judged
- A fresh session can continue using only the files.
- The agent stops after one question.
- The agent asks questions and doesn't answer them itself.
- The overview stays short and doesn't copy the details from the question files.
