---
name: improve-codebase-architecture
description: Scan a codebase for shallow modules, report a few concrete deepening candidates (files, problem, proposed change, benefits, strength rating, top recommendation) in a Markdown report saved outside the project, then interview the user about the candidate they pick. Never changes code. Run only when the user starts it with /improve-codebase-architecture.
disable-model-invocation: true
argument-hint: "[optional: area, folder or pain point to focus on]"
---

# Improve codebase architecture

Find **shallow modules** and propose ways to make them **deep**, so the code is easier to understand, easier to test and easier for an AI to find its way around. Then talk through the one the user picks.

Use the vocabulary in [VOCABULARY.md](VOCABULARY.md) exactly: **module, interface, implementation, deep, shallow, seam, adapter, leverage, locality, deletion test**. Read it before you start. Don't drift into "component", "service", "API", "layer" or "wrapper".

Focus requested by the user: $ARGUMENTS

## ⛔ Hard rules for this skill

- **No code changes.** Don't edit, create, move or delete any project file during the whole skill. That includes "small" fixes.
- **No interface design before the pick.** The report says *what* would change in plain language. No type signatures, method lists or code sketches until the user has picked a candidate, and even then you ask; you don't design.
- **The report never goes inside the project folder.** It goes to the OS temp folder (Step 3).

## Step 1: Decide where to look

- **The user named an area** (folder, module, feature, pain point): look there, and skip the rest of this step.
- **No area named:** find the files that changed most recently.
  - In a git repo, find the hot spots of the last ~100 commits:
    ```bash
    git log -n 100 --name-only --pretty=format: | grep -v '^$' | sort | uniq -c | sort -rn | head -25
    ```
    Start with the files and folders at the top. If changes are spread out with no clear hot spot, widen the net.
  - **Not a git repo** (or no history): say so in one line, then use the most recently modified source files instead, skipping `node_modules`, build output, assets and lock files. For example:
    ```bash
    find . -type f \( -name '*.js' -o -name '*.ts' -o -name '*.tsx' -o -name '*.py' -o -name '*.cs' -o -name '*.java' -o -name '*.go' \) -not -path '*/node_modules/*' -not -path '*/.git/*' -not -path '*/dist/*' -not -path '*/build/*' -printf '%TY-%Tm-%Td %p\n' | sort -r | head -25
    ```
- If `GLOSSARY.md` or `docs/adr/` exist, read them. Use the glossary's domain terms when you name things, and don't propose changes that an ADR has already ruled out unless the friction is serious (then say *"contradicts ADR-000X, but worth reopening because…"*).

Tell the user in one or two lines where you're looking and why.

## Step 2: Look for friction

Explore the chosen area. For a large area, use a sub-agent (Agent tool) with a fresh context and give it the vocabulary and the friction list below. Explore the way a newcomer would, and note where it hurts:

- **Bouncing:** understanding one concept means jumping between many small files.
- **Shallow modules:** the interface (everything a caller must know) is nearly as complex as the implementation behind it, e.g. functions that mostly pass arguments through, or classes whose methods each just call one other thing.
- **Hard to test:** behaviour can't be tested through the current interface without mocking internals, reaching into private state, or setting up half the app.
- **Leaking:** knowledge that should live in one module (a rule, a format, a state machine) is spread across several modules that must change together.
- **Extracted for testability only:** small pure functions split out so they can be unit-tested, while the bugs live in how they're wired together.

Apply the **deletion test** to every suspect: *"If I deleted this module, would its complexity reappear in every caller (it earns its keep), or would it just move somewhere else (it's shallow)?"* Use the deletion test as the main argument for each candidate. "This file is long" or "this file is small" is **not** a reason.

Pick the **3 to 6** strongest candidates. Each must name **specific files** (paths, and functions where useful), never vague areas like "the UI code".

## Step 3: Write the report (outside the project)

Write a Markdown file to the OS temp folder, **never** inside the project:

```bash
REPORT_DIR="${TMPDIR:-${TEMP:-/tmp}}"
REPORT="$REPORT_DIR/architecture-review-$(date +%Y%m%d-%H%M%S).md"
```

(PowerShell: `Join-Path $env:TEMP "architecture-review-$(Get-Date -Format yyyyMMdd-HHmmss).md"`.) Check that the resolved path is **not** inside the project folder before writing.

Use this structure:

```markdown
# Architecture review: <project name>
Date: <YYYY-MM-DD> · Scope: <area, and how it was chosen (user-named / git hot spots / recently modified)>

## Candidate 1: <short name of the deepening, e.g. "Merge the OTP helpers into one Verification module">
**Strength:** Strong | Worth exploring | Speculative

**Files involved**
- `path/to/a.js` (`fnA`, `fnB`)
- `path/to/b.js`

**Problem**
<What hurts today, in 2-4 sentences. Include the deletion test result: "Deleting `b.js` would just move its three pass-through calls into `a.js`: shallow.">

**Proposed change**
<Plain language: what would be merged, moved or hidden behind which seam. No signatures, no code.>

**Benefits**
- Locality: <where change and bugs would concentrate>
- Leverage: <what callers get from the smaller interface>
- Tests: <what could now be tested through the interface, and which tests would become unnecessary>

---
## Candidate 2: …

## Top recommendation
**Candidate <n>: <name>.** <Why this one first: size of the friction × how often these files change × how safe the change is. 2-3 sentences.>
```

Strength ratings:
- **Strong**: clear friction, the deletion test clearly shows shallowness, and the files change often.
- **Worth exploring**: real friction, but the payoff or the right shape is less certain.
- **Speculative**: a hunch worth noting, with weak evidence so far.

Then, in chat:
1. Give the **absolute path** of the report, and offer to open it (`start "" "<path>"` on Windows, `open` on macOS, `xdg-open` on Linux).
2. Show a short summary table: candidate, files, strength. Then the top recommendation.

## Step 4: Stop and ask

End your turn with: **"Which candidate would you like to explore?"**

Don't design interfaces, sketch code or change anything while waiting.

## Step 5: Talk it through (questions, not refactoring)

Once the user picks a candidate, **interview** them about it. Don't refactor, and don't write the new interface yourself.

Ask in **numbered rounds**. Each round asks every question that can be answered now (questions that depend on an unanswered question wait for a later round). Give your recommended answer for each, then wait for the user's answers before the next round:

```
❓ **Q1 – <title>**: <question>
➡️ **Recommended:** <your recommendation + one-line reason>
```

Cover at least:
- **Constraints:** what must not change (callers outside this area, public behaviour, persistence formats, deadlines, performance).
- **Dependencies:** what the module talks to (in-process, local stand-in available, own remote service, third-party), and so where the seam should sit. See VOCABULARY.md.
- **Shape of the deepened module:** what the caller should need to know (the interface), and what gets hidden behind it. Ask what the user wants; offer options; let them decide.
- **Tests:** which current tests would still work through the new interface, which would become unnecessary, and which new tests at the interface are needed.
- **Migration:** in one step or gradually, and whether the old and new paths may live side by side for a while.

Look up facts (who calls what, which tests exist) yourself instead of asking. The user decides; you recommend. If the user rejects the candidate for a lasting reason, offer to note it as a decision record in `docs/adr/` so future reviews don't suggest it again. Create it only if they say yes.

The conversation ends when no open questions are left. Summarise the agreed shape and ask the user to confirm. **Only start refactoring if the user explicitly asks for it after that.**
