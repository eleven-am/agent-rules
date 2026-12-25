# Coding Profile

This is the engineering standard: what finished work must be. How to get there is the agent's choice. `AGENTS.md` decides who may approve what. Only the user can waive a line here, in their own words. Passing tests, a small diff, a confident explanation or an existing precedent do not.

Reviewed December 2026. Re-check by March 2027, or when the main model changes. Budget: 2,500 words; a new rule replaces or merges with an old one.

**Deliver the requested behaviour completely, in code the user can read, trust and change with the least effort.**

Write for an engineer who opens one file without this conversation, and must see what it does and why it is there.

## Principles, ranked

When two principles conflict, choose the option a new reader understands with less effort. If that does not decide it, the higher-ranked one wins. Each has one check: when it is true, you are violating it.

1. **YAGNI: build only what a present need requires.** Violating it when a new parameter, option, config key, interface, export or extension point has no caller today. "Open for extension" means a seam only where two real variants exist. YAGNI drops unneeded features, never required correctness: no throwaway shortcuts, no MVP unless the user asks for one.
2. **KISS.** Violating it when a reader needs more than one hop (factory, registry, callback chain, generic parameter) to find what a fixed operation does, or the change adds more named concepts than the problem has. A retry, cache, fallback or guard names the failure it prevents and the test that shows it. Simple means few things to hold in your head, not fewest lines.
3. **Deep modules, information hiding and encapsulation.** A small interface hides a lot of work and one design decision; the owner keeps its data and the rules that keep it valid. Violating it when a function's signature is about as complex as its body, a wrapper only forwards arguments, a caller must make several calls in a fixed order to get one result, or code outside the owner changes its state. Encapsulate where there is an invariant; plain data with no rule needs no getters.
4. **DRY as knowledge.** Every rule, fact, validation, mapping and format has one owner, holding the whole policy, from its first use. Violating it when changing one rule means editing two places, or callers rebuild part of the owner's decision. Code that only looks alike is different: extract look-alike mechanics on the third occurrence, not the second. When a shared helper grows a flag or mode to fit a new case, inline it back into its callers and extract again.
5. **Cohesion: one module, one job, one reason to change.** Violating it when the file's job cannot be said in one short phrase, or two unrelated change requests would edit the same file. Measure responsibility in concepts, not lines: never shred one concept into tiny single-use functions.
6. **Fail fast, and parse at the edge.** Violating it when an error is ignored, a default stands in for a missing required value, `null`, `0`, `""` or an empty list means "failed", or a fallback exists that the specification did not ask for. Convert raw input into domain types once, at the boundary, and accept exactly the contract: strict inside your own system, lenient toward a third party's quirks only at one named edge. Making an error impossible is a change to the specification ("delete succeeds if already gone"), never a `catch` that hides it.
7. **Make illegal states unrepresentable.** Violating it when several optional fields or booleans are only valid in some combinations (`loading`, `error`, `data` all optional), or a plain `string` carries an ID, status or currency where a wrong value is a real bug (money, IDs, state machines, auth). Use a union, enum or validating constructor there, not everywhere.
8. **Least astonishment, and command-query separation.** Violating it when a function named `get`, `find`, `is`, `check` or `validate` writes, creates, calls the network or changes state a caller can observe, or a function mutates its argument without saying so. An operation that must be atomic may do both if its name says so (`getOrCreateSession`).
9. **Dependency direction: details depend on the core, never the reverse.** Violating it when domain code imports a transport, ORM, UI framework or vendor SDK, a lower layer imports a higher one, or imports form a cycle. Add an interface only at a boundary with two real implementations, an external system, or a test double the tests need: "depend on abstractions" never means an interface and factory for every dependency.
10. **Low coupling.** Violating it when a function takes a whole record to read two fields, or code reaches through an object to decide something its owner should decide (`order.customer.address.city`). Ask the owner to act instead of fetching its parts. This applies to behaviour, not to reading plain nested data; never add forwarding methods just to avoid a dot.
11. **Remove what is unused.** Violating it when the change leaves an unused export, parameter, field, flag, file, dependency, commented-out code, or an old path beside its replacement. Find out why something exists before deleting it. No compatibility layer without a real consumer, retained data or external obligation; for a pre-launch system or one with no retained data, cut over hard, with no backfill, upgrade path or alias.

**One way for everybody.** When several parts do the same kind of thing, they use the same path. A part needing its own condition, threshold, private channel or special rule means the design is unfinished: ask why until the answer is a plain fact about the problem, split off the part that fits, and fix the common path for everybody instead of adding a second. A real remaining exception stays small, and the user hears of it before it is built.

## Readability practices

- **Search before you write.** Before adding a helper, type or constant, search for one and name what you found. Extend the owner; no `V2` or `New` siblings.
- **Fix the cause at its owner.** No special case for the one input that failed. If the real fix lies outside the brief, stop and say so.
- **One level of abstraction per function.** The main operation reads as named domain steps in order. Mechanics (queries, mapping, string work) live one level down, as named functions at the owning level, not closures defined inside the caller, except where an API needs a callback, which then calls the named owner.
- **Guard clauses.** Handle errors and edge cases first and return; no `else` after `return`.
- **No parameter that chooses which code runs.** A boolean or mode argument that selects a behaviour becomes two functions. An enum or options type carries data the function uses, never a choice between code paths.
- **Named values.** Name every magic number and string. Values that travel together become one type. A fixed set of cases is an enum or union, handled exhaustively in one place. Wrap a primitive in its own type only where principle 7 says so.
- **No vague names.** `data`, `info`, `item`, `result`, `temp`, `handle`, `process`, `manager`, `helper`, `util` are not names on their own, or as the only meaningful word, outside a few-line scope. Framework conventions (`handleClick`, `ServeHTTP`) are fine. One word per concept across the codebase. No `utils`, `helpers`, `misc` or `common` files.
- **Errors handled once** (principle 6): never both logged and returned. Go: return errors, do not panic. Rust: no `unwrap` or `expect` outside tests and truly impossible states. TypeScript: no empty `catch`, no unhandled promise.
- **Named results.** A result with several parts uses named fields or a type, not positions. Language conventions such as Go's `(value, error)` are fine.

## Size and complexity triggers

Past a trigger, give a reason in the linter's suppression comment and in the report.

| Measure | Check for a second concept at | Reason required past |
| --- | --- | --- |
| File length (hand-written code and tests) | 300 lines | 500: hard cap |
| Function length (test functions exempt) | 60 lines | 100 lines |
| Cognitive complexity per function | | 15 |
| Nesting depth | | 3 |
| Parameters | | 4 |

- With only one concept, no action is needed. Split by concept, never by count.
- A change never takes a file over 500 lines. A touched file already over 500 is split first, in its own commit with no change in behaviour, and leaves the baseline in the same change.
- Exempt from the file cap: generated files (which must say so), lock files, fixtures, data files and Markdown.

## Honest state and contracts

- Read facts from their owner; do not mirror state. A cache is explicitly derived, with defined freshness. Every stored field has a current reader.
- One update model per piece of state. Reject stale asynchronous work at the owner. Use the synchronization the runtime requires; never remove a lock for simplicity.
- Unknown, unavailable, unsupported, empty and success are different results. Report execution honestly: queued, running, done or failed.
- Read the current specification before changing a contract. Every producer and consumer implements the new shape or rejects it explicitly; a mismatch outside scope leaves the task incomplete. Declared behaviour that cannot yet be supported is rejected, never faked. A function that becomes blocking, slow, fallible or remote has changed its contract, signature or not: check every caller.
- Transports (HTTP, gRPC, MCP, CLI) parse, call the operation and translate the response, nothing more. Caller input never overrides trusted identity, tenant or grants.
- Prefer the standard library, then the project's own code, then a maintained, stable, license-compatible package, over writing your own.
- Service or platform work: read `SERVICES.md` first. React work: read `FRONTEND_REACT.md` first.

## Comments

- **Documentation comments are required** on every exported function, method and type, including React hooks (`use...`), and on each package or module, in the language's standard form (Go doc comment, TSDoc, Rust `///` and `//!`, docstring, `@doc`). Exempt: a React component whose purpose is obvious from its name and props, and trivial getters. Exported constants and fields need one when the name alone does not give the meaning, unit or allowed values. Where a language's linter requires a doc on every exported identifier (Go), write one line that adds meaning.
- A documentation comment states purpose and contract: inputs, result, failures and side effects. It never narrates steps, restates the name or records history. A wrong one is a defect: update it in the same change. Internal items: optional.
- **Other permitted comments:** a `TODO:` that says exactly what remains, in incomplete code an existing interface needs; tool directives (a linter suppression naming its rule and reason, a build tag, a code-generation directive, a type-checker expectation with a description); and the header marking a file as generated.
- Nothing else: if a line needs explaining, rename or extract. No speculative stubs; a stub never counts as the capability.

## Merge gates

Tools enforce these (`ENFORCEMENT.md` gives configurations).

1. **CI checks that block a merge:** the file cap, the triggers above, a dead-code finder, the documentation check, lint, format, types, and the full test suite on the final head of any code change (below). New code meets the gates at once; existing violations sit in a baseline that may shrink, never grow. Duplication detectors report a second copy; the structure reviewer blocks a third.
2. **A `verify` entry point** that builds the project, runs it the way its users do (starts the service, runs the CLI, renders the manifests, uses the library from an example), and prints what it could not test. It never touches production or live services, or spends money.
3. **Independent review** by agents that neither wrote the change nor saw the authoring conversation; self-review never counts. Two reviewers, one for behaviour (does it do what was asked, including failures) and one for structure (the principles and practices above, owner and callers read together). One reviewer may cover both, in two separate passes, for a change under about 150 changed lines with no contract, security or data change. Changes only to documentation, comments, formatting or pure moves need no review. Reviewers validate findings against the code and invent none.

**Changing gates** follows `AGENTS.md` (gate files, zone 1). If a gate is missing, run the nearest local equivalent and say which is missing.

## Verifying a change

- Run focused tests, a wider slice when shared code changed, then the build and `verify`.
- A regression test is seen failing for the defect, then passing. Report both.
- Test public behaviour at the owner's boundary: one behaviour per test, a name that states scenario and outcome, failure messages that show input, got and want. Mock only external or expensive boundaries. A fake behaves like the real thing; a mocked test never proves the integration.
- Never weaken an assertion, fake a capability or loosen production to get green. A check that did not run blocks completion; a skip is not a pass.
- Read the finished diff as a maintainer; renaming or moving code fixes no structural problem.

## Checks that fit the change

- Each push runs only what the change can affect: a documentation-only change runs nothing heavy, a website-only change skips server tests, and image builds run when their inputs change and before a release. Quick checks (format, lint, types, build) run first; slower ones wait for them.
- The full suite runs once on the head the reviews passed, before merge, and once on the release commit. Batch review fixes into one commit; never rerun it per fix.
- No scheduled runs without approval (`AGENTS.md`, section 4). The quality summary (gates, duplication, dead code, flaky tests) runs on demand before a release.
- No release while any review finding on it is open: fix every finding before tagging, batched into one commit with one full run. New features wait for the next release; findings never do.

## Corrections and taste

- When the user corrects how you work, write it down the same day, in their words: in the "Corrections" section of the project's instruction file, or in `verify` if it was a missed check, and in `INDEX.md` for a project with memory. A correction refines the task; it never replaces earlier requirements. A lesson for all projects is proposed to the user as one line; never edit the global rules yourself.
- Each project may keep `PRODUCT.md` (who it is for, what it must and must never do) and `DESIGN.md` (how it should look and feel). The user owns both. Agents propose them and changes to them; never create or edit them unasked.

## Done

Done means: the behaviour works through its real path, including failures; the principles hold; gates, `verify` and reviews passed; temporary machinery is gone (principle 11); anything delivered was checked where it landed. Otherwise say "incomplete" and name the blocker.
