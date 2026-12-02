---
name: branch-review
description: Reviews a code change on two separate axes, Standards (does it break the project's written coding rules?) and Spec (does it do what the issue/spec asked, nothing missing and nothing extra?), and reports them side by side. Use whenever the user asks to review their branch, changes, diff, commits, work in progress or a PR, e.g. "review my branch", "review my changes", "review this against main", "check my branch against the spec", "is my branch ready?".
argument-hint: "[starting point, e.g. main] [path to spec]"
---

# Branch review: two axes

Review the change between a **starting point** and `HEAD` on two independent axes:

- **Standards**: does the change break a rule written down in the project?
- **Spec**: does the change do what the spec asked: nothing missing, nothing extra, nothing wrong?

They are separate because they hide each other. Clean code that builds the wrong feature passes Standards and fails Spec. A correct feature written messily passes Spec and fails Standards. **Never merge, re-rank or cross-reference the two axes.**

Arguments given: $ARGUMENTS

## Step 1: Find the starting point

The starting point is a branch, commit or tag to compare against (`main`, `develop`, `v1.2`, `a1b2c3d`, `HEAD~3`).

- If the user named one (in the arguments or their message), use it.
- If they didn't, **ask**: *"What should I compare against: a branch, commit or tag (for example `main`)?"* Then stop and wait. Don't guess, even if `main` exists.

## Step 2: Check before reviewing

Run these checks and **stop with a clear message** as soon as one fails. Don't start any review.

1. **Is this a git repository?** `git rev-parse --is-inside-work-tree`
   - Fails → *"⛔ Can't review: this folder is not a git repository."*
2. **Does the starting point exist?** `git rev-parse --verify --quiet "<start>^{commit}"`
   - Fails → *"⛔ Can't review: the starting point `<start>` doesn't exist. Existing branches are: … (from `git branch -a`)."* Stop.
3. **Are there changes?** `git diff --quiet <start>...HEAD` (exit code 0 means no changes).
   - No changes → *"⛔ Nothing to review: `HEAD` has no changes compared with `<start>`."* Also mention uncommitted work if `git status --porcelain` shows any: *"(You do have uncommitted changes. Commit them, or tell me to review the working tree instead.)"* Stop.

If all pass, record for the reviewers:
- the diff command: `git diff <start>...HEAD` (three dots = compare with the common ancestor)
- the commit list: `git log --oneline <start>..HEAD`
- the changed files: `git diff --stat <start>...HEAD`

## Step 3: Find the rules (Standards sources)

Search the repository for files that describe how code should be written. Always include these if they exist (any folder, any case):

- `CODING_STANDARDS.md`, `CONTRIBUTING.md`, `STYLEGUIDE.md` / `STYLE_GUIDE.md`, `CONVENTIONS.md`
- `CLAUDE.md`, `AGENTS.md`, `.github/CONTRIBUTING.md`
- `docs/` files whose name mentions standards, style, conventions or guidelines

Use Glob, for example `**/{CODING_STANDARDS,CONTRIBUTING,STYLEGUIDE,STYLE_GUIDE,CONVENTIONS,CLAUDE,AGENTS}.md`, while ignoring `node_modules`, `.git` and build output. Only **written rules** count. A rule enforced by a linter config isn't a written rule for this review.

If no rules file exists, the Standards axis is **skipped** (see the report format). Never invent rules.

## Step 4: Find the spec

The spec is the issue, ticket or document the change was meant to implement.

- If the user gave a path, read it. If the file doesn't exist, say so and ask again.
- If they didn't give one, **ask**: *"Which spec or issue was this change meant to implement? Give me a path, or say 'no spec'."* Then wait.
- You may suggest a candidate you spotted (e.g. `docs/spec.md`, or `.scratch/<branch>/spec.md`), but let the user confirm it.
- If the user says there is no spec, the Spec axis is **skipped**: say so visibly in the report and never make up requirements.

## Step 5: Run the two reviews independently

Start **two sub-agents in parallel** (Agent tool, both in one message), each with a fresh context, so findings on one axis can't influence the other. Neither sub-agent sees the other's brief or results. If an axis is skipped, don't start its sub-agent.

**Standards sub-agent brief.** Include:
- the diff command, commit list and changed-files list from Step 2
- the paths of the rules files from Step 3
- this task: *"Read every rules file in full, then the full diff. List every place where the change breaks a written rule. For each finding give: the file and line(s) in the change, a short quote of the offending code, the rule broken, cited as `<rules file> → <section or rule number>: "<quoted rule text>"`, and a severity (High/Medium/Low). Only report breaks of rules that are actually written in those files; no general opinions, no taste, nothing about whether the feature is correct. If there are no violations, say 'No violations found'."*

**Spec sub-agent brief.** Include:
- the diff command, commit list and changed-files list from Step 2
- the spec path (or its contents if it was fetched from somewhere)
- this task: *"Read the spec in full, then the full diff. Report three lists: (a) Missing or partial: requirements the spec asks for that are not implemented, or only partly; (b) Not requested: behaviour in the change that the spec didn't ask for; (c) Looks wrong: requirements that seem implemented but behave differently from what the spec says. For every finding, quote the spec line it relates to word for word (for (b), quote the closest relevant spec line, or the spec's scope/out-of-scope line, and say that no requirement asks for it). Give file and line(s) in the change and a severity (High/Medium/Low). Don't comment on code style or project conventions. If a list is empty, say 'None'."*

## Step 6: Report

Present the two reports **separately**, using exactly this structure. Copy the findings from each sub-agent, verbatim or lightly cleaned. Don't move findings between axes, don't merge duplicates across axes, and don't re-rank.

```markdown
# Branch review: `<start>`...`HEAD`

Commits reviewed: <n> · Files changed: <n>
Rules sources: <list of files, or "none found">
Spec: <path, or "none provided">

## Standards

1. **[High]** `path/file.js:42`: <what's wrong>
   Rule: `CODING_STANDARDS.md` → "<quoted rule>"
2. …

## Spec

### Missing or partial
1. **[High]** <what's missing>
   Spec: > "<quoted spec line>"

### Not requested
1. **[Medium]** `path/file.js:80`: <what was added>
   Spec: > "<closest spec line or scope line>". No requirement asks for this.

### Looks wrong
1. …

---
**Standards:** <n> findings · worst: <one-line description of the worst Standards finding, or "none">
**Spec:** <n> findings · worst: <one-line description of the worst Spec finding, or "none">
```

Rules for the report:
- **Skipped axis:** keep its heading and write one visible line under it, e.g. `## Spec` → `⏭️ Skipped: no spec was provided, so this axis was not reviewed.` or `## Standards` → `⏭️ Skipped: no written coding rules found (looked for CODING_STANDARDS.md, CONTRIBUTING.md, …).` The summary line then says `skipped`, not `0 findings`.
- The final two lines give a count and the worst finding **per axis**. Never name a single "worst issue overall", and don't add an overall verdict that combines both axes.
- Every Standards finding cites a rule file and rule. Every Spec finding quotes the spec. Drop any finding that can't meet this.
- This is a review only: don't fix the code unless the user asks afterwards.
