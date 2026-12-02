# Architecture vocabulary

Use these terms exactly, in the report and in the conversation.

| Term | Meaning | Avoid |
|---|---|---|
| **Module** | Anything with an interface and an implementation: a function, a class, a file, a folder. | unit, component, service |
| **Interface** | Everything a caller must know to use the module correctly: parameters and return values, but also required order of calls, error cases, required setup and side effects. | API, signature |
| **Implementation** | The code inside the module. | |
| **Deep module** | A lot of behaviour behind a small, simple interface. Easy to use, easy to test. | |
| **Shallow module** | An interface almost as complicated as what's behind it. Mostly passes things along. | |
| **Seam** | The place where a module's interface sits: where behaviour can be swapped without editing the callers. | boundary |
| **Adapter** | A concrete thing that fits a seam (e.g. the real HTTP client in production, an in-memory fake in tests). | |
| **Leverage** | What callers gain from depth: more capability per thing they have to learn. | |
| **Locality** | What maintainers gain from depth: changes, bugs and knowledge concentrate in one place. | |

## The deletion test

Imagine deleting the module and putting its code back into its callers.

- The complexity **reappears in every caller** (duplicated rules, repeated setup): the module **earns its keep**. It's deep enough.
- The complexity **just moves somewhere else** (callers make the same calls directly; nothing is duplicated): the module is **shallow**, a pass-through.

Every candidate in the report must state its deletion-test result.

## Principles

- **The interface is the test surface.** Tests should exercise the same interface callers use. If you have to test *past* the interface (mock internals, reach into private state), the module is the wrong shape.
- **One adapter is a hypothetical seam; two adapters is a real one.** Only put a seam where something actually varies (typically production plus test).
- **Depth is about the interface, not line counts.** A deep module may be built from small internal parts; they just aren't part of its interface.
- **Replace, don't layer.** When a module is deepened, tests at the new interface replace the old tests on the shallow pieces. Don't keep both.

## Dependency categories (decide where the seam goes)

1. **In-process**: pure computation or in-memory state. Merge freely and test through the new interface directly.
2. **Local stand-in available**: e.g. a local database, `localStorage`, an in-memory filesystem. Test the deepened module with the stand-in.
3. **Your own remote service**: put a seam at the edge. The real network adapter is used in production, an in-memory adapter in tests.
4. **Third-party service**: the deepened module receives the external service through the seam, and tests use a fake adapter.
