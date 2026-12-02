---
name: diagnosing-bugs
description: Disciplined debugging. First reproduce the bug with one command, then rank 3-5 theories with predictions, test them one at a time with tagged debug logs, write a failing test before the fix, and clean up afterwards. Use whenever the user reports something broken, failing, crashing, throwing, wrong or slow, e.g. "this is broken", "debug this", "why does this fail", "this doesn't work", "diagnose this", "there's a bug in …".
---

# Diagnosing bugs

A strict order of work for bugs. **Do not skip or reorder the phases.** The usual failure is: read code → grab one theory → change things → nothing is fixed → debug logs everywhere. This skill exists to prevent exactly that.

At the start, announce the phase you're in, and do so at every phase change: `🔁 Phase 1: Reproduce`.

## Always: hide secrets

Never show a password, token, API key, cookie, connection string or private key in anything you print: commands, output, logs, files, test code or commit messages. Write `<REDACTED>` in its place. For example:

`curl -H "Authorization: Bearer <REDACTED>" …` · `DB_URL=postgres://app:<REDACTED>@localhost/db`

Pass credentials through environment variables (`$API_TOKEN`) instead of literals, so they stay out of commands. When quoting a captured request or log, quote only the lines that matter. If the redacted output isn't enough to diagnose, say so and ask the user.

## Phase 1: Reproduce (before any theory)

Build **one command** that shows the user's exact symptom. In order of preference:

1. a failing test at the level that reaches the bug (unit, integration, end-to-end)
2. a small script (`node repro.js`, `python repro.py`) that calls the buggy code path and checks the result
3. a `curl` / HTTP call against the running app
4. a command-line run with a fixed input, compared against the expected output
5. a headless-browser script (Playwright/Puppeteer) for UI bugs
6. last resort, when a human must click: copy `scripts/hitl-loop.template.sh` (in this skill folder), edit the steps and run it, so the human-in-the-loop part is still one repeatable command

**Run it** and show the command and its (redacted) output in a block like:

```
▶ Reproduction command: npm test -- cart.test.js
✖ Output: expected total 90.00, got 100.00
```

The command must **assert the symptom** (fail when the bug is present, pass once it's fixed). "It runs without crashing" isn't enough. Keep it fast (seconds) and deterministic. For flaky bugs, loop the trigger (e.g. 100×) until it fails reliably.

🚫 **Gate:** until this command exists and you've run it, **don't form or state theories** and don't edit source code. If you notice you're reading code to come up with a cause, stop and go back to building the reproduction. (Reading code to find *how to trigger* the bug is fine.)

### When you can't reproduce it: stop

If you can't make the symptom appear, **stop and say so**. Don't guess at a cause, and don't apply a "probable fix". Report:

- ❌ "I could not reproduce this."
- What you tried: each command and its result (redacted).
- What you need: the exact steps, input data, environment/version, a log or error capture (with secrets removed), or access to the environment where it happens.

Then wait for the user.

## Phase 2: Confirm it's the right bug

Check that the reproduction shows **the failure the user described**, not a different failure that happens to be nearby:

- the same error message, wrong value, or behaviour that the user reported?
- in the same place, through the same path?
- the same result on repeated runs (run it at least twice)?

If it shows a different failure, it is **not** the reproduction. Note it as a separate issue and go back to Phase 1.

Then make it as small as you can: remove inputs, steps and setup one at a time, re-running after each cut, and keep only what's needed for it to stay red. Write down the exact symptom; you'll check against it later.

## Phase 3: Theories (shown before any testing)

Now read the code. List **3 to 5** possible causes, **ranked from most to least likely**. Each must include a **prediction** that can prove it wrong:

```
🧪 Theories (most likely first)
1. <cause>. Prediction: if this is the cause, then <changing/checking Y> will make the bug disappear (or <Z> will show <value>).
2. …
3. …
```

A theory without a testable prediction is a hunch. Sharpen it or drop it.

**Show this list to the user and wait for their reaction before testing.** They may know something that changes the order ("we changed #3 yesterday") or rules one out. Ask: *"Anything you know that changes this order? Otherwise I'll test them top-down."* Proceed when they reply. If they've told you up front to work autonomously, state that you're proceeding with your order.

## Phase 4: Test one theory at a time

- Test theories in the agreed order. **Change one thing per test.** Every test maps to one prediction from Phase 3.
- Pick **one** unique debug tag for this session: `[DEBUG-` + 4 random hex characters + `]`, e.g. `[DEBUG-a4f2]`. **Every** debug log you add carries it:
  `console.log('[DEBUG-a4f2] total before discount', total)` · `print("[DEBUG-a4f2] rows:", len(rows))`
- Prefer a debugger or REPL check over logs when possible. Log at the points that tell theories apart. Never "log everything".
- After each test, say which theory was tested, what happened, and whether the prediction held: ✅ confirmed, or ❌ ruled out.
- Put throwaway scripts in one clearly named place (e.g. `debug-tmp/` or the scratchpad) so they're easy to delete.
- For performance problems: measure a baseline first (timings or a profiler), then change one thing and measure again.
- If every theory is ruled out, go back to Phase 3 with what you learned. If you're stuck, stop and ask the user (see "When you can't reproduce it").

## Phase 5: Test first, then fix

1. Write a **regression test** that fails *because of this bug*, using the smallest reproduction from Phase 2. Put it in the project's normal test location and use its test runner. If there is none, use a minimal test script and say so.
2. **Run it and show it failing** (red), with the expected failure message.
3. Apply the fix: the smallest change that addresses the confirmed cause.
4. **Run the test again and show it passing** (green).
5. **Run the original reproduction command from Phase 1 again** and show it now passes.
6. Run the rest of the test suite (if one exists) to check nothing else broke.

If there's no sensible place to put a test that really exercises the bug (the code's structure makes it impossible), say so explicitly. That is a finding in itself.

## Phase 6: Clean up

Before you say you're done:

- [ ] Remove **every** debug log with your tag. Then search for the tag (e.g. Grep for `DEBUG-a4f2` across the project) and show that it returns **no results**.
- [ ] Delete every throwaway script and temporary file you created (including `debug-tmp/` and the reproduction script, unless it became the regression test).
- [ ] The regression test stays and passes.
- [ ] Record **which theory was correct** and why:
  - in a git repo: in the commit message, e.g. `fix: apply discount after tax (theory 2: discount applied to pre-tax total was correct)`. Only commit if the user asks; otherwise propose the message.
  - not a git repo: in your final summary to the user.

Finish with a short summary: the symptom, the reproduction command, the theories with their outcomes (✅/❌), the cause, the fix, the regression test, and confirmation that the search for the debug tag is clean.
