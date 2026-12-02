# GLOSSARY.md format

One `GLOSSARY.md` at the project root. Create it when the first term is agreed.

```md
# {Project or area name}

{One or two sentences: what this area is and why it exists.}

## Language

**Site**:
A physical construction location where workers check in and out.
_Avoid_: Project location, venue, place

**Check-in**:
The moment a worker registers that they have arrived at a Site.
_Avoid_: Clock-in, sign-in, login
```

## Rules

- **Be opinionated.** When several words exist for one concept, pick the best one and list the others under `_Avoid_`.
- **One or two sentences per definition.** Say what the thing **is**, not how the software handles it.
- **No implementation details.** No file names, classes, tables, endpoints, libraries, screens or field names. If a definition mentions code, rewrite it.
- **Project-specific terms only.** Skip general programming concepts (timeout, cache, error, API).
- **Group under subheadings** (`### Workers`, `### Sites`) only when natural clusters appear. A flat list is fine otherwise.
- **Edit in place.** When a definition changes, update the existing entry. Never add a duplicate.
