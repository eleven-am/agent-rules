# Enforcement: what tools should check instead of prose

Recommendations only. Nothing here has been applied, installed or configured. Under `AGENTS.md`: agent permission settings, harness hooks and hosting settings (branch protection, rulesets) are zone 3. In-repository gates (CI workflows, linter configs, baselines, Git hook configs, `verify`) are added or tightened only as part of an approved task about that gate, never as a side effect; lowering one is zone 3.

A rule the model must remember can be forgotten. A check that blocks the merge, or a server that refuses the push, cannot. Prose stays for judgment; tools take what a machine can decide.

**Tags.** **[V]** checked on 25 December 2026 against the tool's own documentation or release page. **[R]** from knowledge, not re-checked; confirm before relying on it.

## 1. What tools can and cannot enforce

| Standard | Tool-enforceable? | How |
| --- | --- | --- |
| Files that do not grow (500 cap) | Yes | File-length check |
| Function length, nesting, parameters, complexity | Yes | Length and complexity linters |
| Documentation on every export | Yes (Go and Rust fully; TypeScript with a selector) | revive `exported`, rustc `missing_docs`, `jsdoc/require-jsdoc` |
| Dead code, unused dependencies | Mostly | `unused` + `deadcode`, knip, rustc + cargo-machete |
| DRY | Partly | Copy-paste detectors find textual clones only, not duplicated policy |
| Dependency direction | Partly | Import rules; cannot judge whether an owner is complete |
| Honest errors | Partly | Catches ignored errors, empty catches, `unwrap`; not a fake fallback value |
| Tests that catch bugs | Partly | Mutation testing; nothing proves a test was seen failing first |
| KISS, YAGNI, names, right abstraction | No | The structure reviewer |

## 2. Where the gate lives

Three layers, weakest to strongest:

1. **Agent hook** after each edit: fast feedback.
2. **Pre-commit hook** (lefthook v2.3.3 or pre-commit v4.7.0 **[V]**): skippable with `--no-verify`, so a convenience only.
3. **CI required status check plus branch protection** on the default branch: the only layer an agent cannot talk its way past.

All three call one `make check` (or `just check`) target, so there is one definition of "passing".

**Suppressions, same rule in every language:** a suppression names the exact rule, sits on the smallest scope, and carries a written reason. Each language below has a linter that fails on a suppression without a reason, or one no longer needed.

## 3. The ratchet: new code meets the gates at once

Do not clean every repository before turning a gate on. Baseline the existing violations, gate everything new, and let the baseline only shrink:

- Files: a `.file-length-baseline` of `path linecount` for files already over 500. A baselined file may shrink, never grow. The profile's rule wins over the baseline: a baselined file that a pull request touches must be split in that change, so CI fails when a baselined file appears in the diff and is still over 500.
- Go: `issues.new-from-merge-base: main` reports only issues introduced since the merge base **[V]**. Remove it linter by linter as each becomes clean.
- TypeScript: `eslint --suppress-all` writes `eslint-suppressions.json`; a file with more violations than recorded reports all of them; fixed ones fail until `eslint --prune-suppressions` **[V]**. knip has `--suppress-all`, `--check-suppressions` and `--prune-suppressions` **[V]**.
- Rust: Clippy has no baseline. Put `#[expect(clippy::<lint>, reason = "baseline Dec 2026")]` on each existing failing function or item, never on a module or crate, so new code is still checked. Or adopt lints crate by crate with `lints.workspace = true` **[V for the lints, R for `expect` semantics]**.
- Copy-paste: jscpd `--baseline-from-ref origin/main` **[V]**, report-only (section 6).

## 4. File length, all languages

Rust has no file-length lint **[V]**, so one script keeps the rule identical everywhere:

```sh
#!/bin/sh
# scripts/check-file-length.sh: fails when a file passes 500 lines or a baselined file grows
git ls-files '*.go' '*.ts' '*.tsx' '*.rs' ':!:*.pb.go' ':!:*_gen.go' ':!:*.gen.ts' |
  xargs wc -l | awk -v max=500 -v base=.file-length-baseline '
    BEGIN { while ((getline line < base) > 0) { split(line, p, " "); allowed[p[1]] = p[2] } }
    $2 == "total" { next }
    { limit = ($2 in allowed) ? allowed[$2] : max
      if ($1 > limit) { printf "%s: %d lines (limit %d)\n", $2, $1, limit; bad = 1 } }
    END { exit bad }'
```

Hard fail at 500. In CI, also fail when a file listed in the baseline is changed by the pull request and is still over 500 (compare `git diff --name-only origin/main...` with the baseline). A warning at 300 may be printed, but never block at 300, or agents will split files by line count, which the profile forbids. Add other extensions (`*.py`, `*.svelte`) per repository.

## 5. Go

Tools: golangci-lint v2.16.0 with config `version: "2"` **[V]**; revive v1.18.0 **[V]**; `deadcode` from `golang.org/x/tools/cmd/deadcode` **[R]**; gremlins v0.10.2 for mutation testing **[V]**.

```yaml
# .golangci.yml
version: "2"
linters:
  default: standard        # errcheck, govet, ineffassign, staticcheck, unused
  enable: [revive, funlen, gocognit, nestif, unparam, errorlint, nilerr,
           nolintlint, depguard, exhaustive]
  settings:
    funlen:   { lines: 100, statements: -1, ignore-comments: true }
    gocognit: { min-complexity: 15 }
    nestif:   { min-complexity: 4 }
    errcheck: { check-type-assertions: true, check-blank: true }
    nolintlint: { require-explanation: true, require-specific: true, allow-unused: false }
    revive:
      rules:
        - name: exported
          arguments: [check-private-receivers, check-public-interface]
        - name: package-comments
        - name: file-length-limit
          arguments: [{ max: 500 }]
        - name: argument-limit
          arguments: [4]
        - name: flag-parameter
        - name: confusing-results
        - name: unused-parameter
        - name: early-return
        - name: deep-exit
    depguard:
      rules:
        domain:
          files: ["**/internal/domain/**"]
          deny:
            - { pkg: "net/http", desc: "domain must not know the transport" }
  exclusions:
    generated: strict
    warn-unused: true
    rules:
      - path: _test\.go
        linters: [funlen, gocognit]
issues:
  max-issues-per-linter: 0
  max-same-issues: 0
  new-from-merge-base: main   # rollout only; remove when the repository is clean
```

- `revive exported` and `package-comments`: documentation on every exported item and package **[V]**. This is stricter than the profile on constants and trivial getters; the profile says to write one line that adds meaning there.
- `funlen` at 100 matches the profile's "reason required past 100"; the 60-line "look" trigger is reported by the on-demand quality summary before a release. `gocognit` 15, `argument-limit` 4, `flag-parameter`, `early-return`: the readability triggers. funlen's defaults are 60 lines and 40 statements; gocognit's is 30 **[V]**.
- `unused` and `unparam`: dead unexported code and parameters. `deadcode -test ./...` as its own CI step finds exported functions nothing reaches from `main` **[R]**. It needs a `main` package and flags a library's public API, so run it blocking only in repositories with binaries, and report-only in libraries.
- Duplication: `dupl` (threshold 150 tokens) and jscpd run report-only, in the on-demand quality summary and as a pull request comment. They fire on the second copy; the profile extracts look-alike code on the third, so the structure reviewer blocks the third copy.
- `errcheck` with `check-blank`, `errorlint`, `nilerr`: errors handled once and honestly **[V]**.
- `depguard`: dependency direction **[V]**. `exhaustive`: every enum case handled.
- `nolintlint`: every `//nolint` names its linter and gives a reason (linter **[V]**, option names **[R]**). Example: `//nolint:funlen // state machine, one case per state`.

Traps:
- Do not enable the `comments` exclusion preset: it exists and silences missing-doc findings **[V]**.
- Listing `revive.rules` replaces revive's defaults with only those listed **[R]**.
- revive documents kebab-case arguments; confirm the bundled revive accepts them and `file-length-limit` **[V for the docs]**.
- `depguard` with no rules allows only the standard library everywhere **[V]**. Never enable it without a rule.
- `nestif` measures a complexity score, not raw depth; the profile's "nesting 3" is checked by review and by `nestif` 4 together **[R]**.

## 6. TypeScript and React

Tools: ESLint v10.17, typescript-eslint v8.77.0, eslint-plugin-jsdoc v65.10.0, eslint-plugin-sonarjs (SonarJS 14.7), eslint-plugin-import-x v4.20.4, knip v6.58.0, jscpd v5.4.4, dependency-cruiser v18.9.1, Stryker v10.2.0 **[V]**. Under Bun: `bunx eslint`, `knip-bun` **[V]**, `bunx tsc --noEmit`.

`tsconfig.json`: `"strict": true, "noUnusedLocals": true, "noUnusedParameters": true, "noUncheckedIndexedAccess": true, "noImplicitOverride": true, "noFallthroughCasesInSwitch": true` **[R]**.

```js
// eslint.config.mjs   (import shapes [R]: check each plugin's README)
import { defineConfig } from "eslint/config";
import js from "@eslint/js";
import tseslint from "typescript-eslint";
import sonarjs from "eslint-plugin-sonarjs";
import jsdoc from "eslint-plugin-jsdoc";
import { importX } from "eslint-plugin-import-x";
import comments from "@eslint-community/eslint-plugin-eslint-comments/configs";

const exported = "ExportNamedDeclaration > ";
export default defineConfig(
  js.configs.recommended,
  tseslint.configs.strictTypeChecked,
  comments.recommended,
  { languageOptions: { parserOptions: { projectService: true } },
    linterOptions: { reportUnusedDisableDirectives: "error" },
    plugins: { jsdoc, sonarjs, "import-x": importX },
    rules: {
      "max-lines": ["error", { max: 500 }],
      "max-lines-per-function": ["error", { max: 100, skipBlankLines: true, skipComments: true }],
      "max-depth": ["error", 3],
      "max-params": ["error", 4],
      "sonarjs/cognitive-complexity": ["error", 15],
      "import-x/no-cycle": "error",
      "no-empty": ["error", { allowEmptyCatch: false }],
      "@typescript-eslint/no-floating-promises": "error",
      "@typescript-eslint/no-explicit-any": "error",
      "@typescript-eslint/switch-exhaustiveness-check": "error",
      "@typescript-eslint/ban-ts-comment": ["error", { "ts-expect-error": "allow-with-description", "ts-ignore": true }],
      "@eslint-community/eslint-comments/require-description": "error",
      "@eslint-community/eslint-comments/no-unlimited-disable": "error",
      "jsdoc/require-jsdoc": ["error", {
        require: { FunctionDeclaration: false },
        contexts: [
          exported + "FunctionDeclaration[id.name=/^[a-z]/]",
          "ExportDefaultDeclaration > FunctionDeclaration[id.name=/^[a-z]/]",
          exported + "ClassDeclaration MethodDefinition[accessibility!='private']",
          exported + "VariableDeclaration > VariableDeclarator[id.name=/^[a-z]/] > ArrowFunctionExpression",
          exported + "ClassDeclaration",
          exported + "TSInterfaceDeclaration",
          exported + "TSTypeAliasDeclaration" ] }],
      "jsdoc/require-description": "error",
    } },
  { files: ["**/*.test.*"], rules: { "max-lines-per-function": "off", "sonarjs/no-duplicate-string": "off" } },
);
```

- **The React exemption is UNTESTED.** `jsdoc/require-jsdoc` has no React option **[V]**. The selectors above require docs on exported functions whose name starts lower-case (plain functions and hooks, `useX`), default-exported functions, public methods of exported classes, classes, interfaces and type aliases. PascalCase functions, that is components, are exempt. None of these selectors has been run **[R]**: test them on one file first. The lint exempts every component; the structure reviewer checks that an exempt component's purpose really is obvious from its name and props. Exported constants are not covered by lint; the reviewer checks those too.
- `jsdoc/require-description` stops an empty `/** */` from passing. Set `enableFixer: false` if `eslint --fix` runs in a hook, because the fixer inserts empty blocks **[V]**.
- `reportUnusedDisableDirectives`, `require-description`, `no-unlimited-disable`, `ban-ts-comment`: every suppression names its rule, gives a reason (`// eslint-disable-next-line complexity -- one branch per token kind`) and is still needed.
- `.tsx` uses the same 100-line function limit as the profile; a long component is split into sub-components. Test files are exempt from function length, as in the profile.
- Only `sonarjs/cognitive-complexity` is enabled from SonarJS. Its `recommended` set enables about 200 rules and overlaps typescript-eslint, so it is left out.

Separate CI steps:
- **knip** (`knip`, then `knip --production`): unused files, exports, types and dependencies; exits 1 on any issue **[V]**. Fix false positives with `entry` in `knip.json`, not a broad `ignore` **[V]**.
- **jscpd**: copy-paste detection, report-only (see Go above); v5 is one binary covering Go, Rust and TypeScript **[V]**. Threshold flag behaviour in v5 **[R]**.
- **Dependency direction**: dependency-cruiser `forbidden` rules, for example domain must not import UI or transport, and no cycles **[R]**.

Traps: `import-x/no-cycle` is slow; run it in CI only. Expect a noisy first run of `strictTypeChecked`; that is what the baseline is for. Biome and oxlint are faster, but documentation-on-exports support was not confirmed **[R]**; stay on ESLint for the gate.

## 7. Rust

Tools: Clippy, rustc lints, cargo-machete v0.10.1, cargo-udeps v0.1.61 (needs nightly), cargo-deny 0.22.3, cargo-mutants v27.1.0 **[V]**.

```toml
# Cargo.toml  (use [workspace.lints] plus `lints.workspace = true` in each crate)
[lints.rust]
missing_docs = "deny"
unreachable_pub = "deny"
unused_crate_dependencies = "allow"   # false positives across bins and dev-dependencies; cargo-machete covers this
unsafe_code = "forbid"

[lints.clippy]
too_many_lines = "deny"
too_many_arguments = "deny"
cognitive_complexity = "deny"
excessive_nesting = "warn"   # until tested on one crate, see below
missing_errors_doc = "deny"
missing_panics_doc = "deny"
unwrap_used = "deny"
expect_used = "deny"
todo = "deny"
unimplemented = "deny"
dbg_macro = "deny"
let_underscore_must_use = "deny"
map_err_ignore = "deny"
fn_params_excessive_bools = "deny"
struct_excessive_bools = "deny"
allow_attributes = "deny"
allow_attributes_without_reason = "deny"
```
```toml
# clippy.toml
too-many-lines-threshold = 100
too-many-arguments-threshold = 4
cognitive-complexity-threshold = 15
excessive-nesting-threshold = 3
max-fn-params-bools = 0
allow-unwrap-in-tests = true
allow-expect-in-tests = true
```

CI: `cargo clippy --all-targets --all-features -- -D warnings`, `cargo machete`, and `cargo doc --no-deps` with `RUSTDOCFLAGS="-D warnings"`.

- `missing_docs` covers every public item (stricter than the profile on trivial getters; write one line that adds meaning); `missing_errors_doc` and `missing_panics_doc` require `# Errors` and `# Panics` sections. Do not enable `missing_docs_in_private_items`: internal docs are optional.
- `unreachable_pub` forces `pub(crate)` where nothing outside uses an item: encapsulation, made mechanical.
- `allow_attributes` and `allow_attributes_without_reason` replace `#[allow]` with `#[expect(lint, reason = "...")]`, which also warns when no longer needed.
- Threshold keys and defaults are **[V]**; `excessive_nesting` is off until its threshold is set **[V]**. `cognitive_complexity` sits in Clippy's `restriction` group and scores roughly **[V]**; drop it to `warn` if it misfires. `excessive_nesting` probably counts every block, including `impl` and the function body, so a threshold of 3 may be far stricter than the profile's "nesting 3" **[R]**: keep it at `warn` until tested on one crate, then set the threshold that matches.
- Dependency direction: split layers into workspace crates, so the direction is in `Cargo.toml`.

## 8. Other languages

Not researched in depth **[R]**: Python with `ruff check`, `ruff format --check`, ruff pydocstyle rules `D100` to `D107` for public docstrings, `vulture` for dead code, `pyright`; shell with `shellcheck`; YAML with `yamllint`; Kubernetes manifests with `kubeconform`.

## 9. Mutation testing

Line coverage shows code ran; mutation testing shows a test would fail if the code were wrong. Run it on the pull request diff only: `gremlins unleash --diff origin/main` **[V]**, Stryker with `"incremental": true` and `"thresholds": { "break": 60 }` (the default `break` is null and never fails) **[V]**, `cargo mutants --in-diff pr.diff` **[V]**. Report-only for two weeks, then set the threshold near the measured score. No documented Stryker runner for `bun test` **[V]**; use the command runner or Vitest. It does not prove test-first: the fail-then-pass evidence still goes in the report.

## 10. Harness gates for runaway actions (Claude Code)

**Harness Bash rules are not a security boundary.** Claude Code's documentation says a Bash rule "covers the invocation Claude usually produces and isn't a security boundary around the program" **[V]**. `Bash(git push *)` does not match `git -C . push origin main`, a script that pushes, or `sh -c`. So the real gates are:

1. **Server side.** Branch protection on every default branch where the hosting plan allows it (on GitHub's free plan, public repositories only; private ones rely on the merging agent reading the check results, `AGENTS.md` zone 2): require a pull request and the CI checks, block force pushes and deletion. Tag and release protection for `v*`. Registry and cluster credentials that agent sessions do not hold. A token that cannot push to the default branch beats any pattern.
2. **A PreToolUse hook** on Bash, which sees the whole command, including subcommands, `$()` and backticks, and can refuse it.
3. **Permission rules**, as the everyday tripwire.

```json
{
  "permissions": {
    "deny": ["Bash(git push --force *)", "Bash(git push * main)", "Bash(git push * master)",
             "Read(./.env)", "Read(./.env.*)", "Edit(~/.claude/settings.json)"],
    "ask":  ["Bash(kubectl apply *)", "Bash(kubectl delete *)", "Bash(gh release *)",
             "Bash(git tag *)", "Bash(terraform apply *)"],
    "disableBypassPermissionsMode": "disable"
  },
  "attribution": { "commit": "", "pr": "", "sessionUrl": false },
  "hooks": {
    "PreToolUse": [ { "matcher": "Bash", "hooks": [
      { "type": "command", "if": "Bash(git *)", "onFailure": "block",
        "command": "~/.claude/hooks/guard-gates.sh" } ] } ],
    "PostToolUse": [ { "matcher": "Edit|Write", "hooks": [
      { "type": "command", "timeout": 60,
        "command": "~/.claude/hooks/lint-changed.sh" } ] } ]
  }
}
```

- The `deny` on default-branch pushes means even an approved change reaches the default branch through a pull request. That is intended.
- Rules are checked deny, then ask, then allow; the first match decides, and an allow cannot carve an exception out of a deny **[V]**. `disableBypassPermissionsMode` exists **[V]**; the value `"disable"` **[R]**.
- Keep zone 2 actions (branch pushes, pull requests, ordinary merges, image pushes) out of `ask` on machines that run unattended, or every session waits at a prompt. Put merges and image pushes in `ask` only for repositories that deploy by themselves.
- `PreToolUse` reads `.tool_input.command` from stdin and refuses with exit code 2, or with a `permissionDecision: "deny"` JSON answer **[V]**. `"onFailure": "block"` (v2.1.295 or later) makes a crashed or missing hook block rather than pass **[V]**. The same hook can check load and disk before heavy commands.
- `PostToolUse` on edits runs the fast linters and the file-length script, and exit 2 sends the problem back to the agent in the same turn **[V]**.
- The guard hooks live in the user's own settings folder, not in `.claude/` inside a repository, so an agent's in-repository edits cannot remove them. Changing them is zone 3.
- `PostToolUse` runs the fast checks only. The full `make check` runs as a Git pre-push hook and on demand, not in a `Stop` hook: Stop fires at the end of every turn, including questions and planning turns, and running the full suite there is slow and can trap the agent in a red loop. CI remains the gate that cannot be skipped.
- Scoped deletes (`rm -rf` of the agent's own recorded leftovers) are left to the PreToolUse hook rather than an `ask` rule, so unattended cleanup does not stall; the hook refuses `rm -rf` outside the agent's own worktree and scratch folder.
- For repositories that deploy by themselves, add `ask` rules for `gh pr merge *`, `docker push *`, `kubectl *`, `flux *` and `helm *`. Better still, agent sessions should not hold registry-push or cluster credentials for those repositories at all.
- Test every rule and hook in a throwaway session before relying on it.

**Attribution.** Use the object form above: `"attribution": { "commit": "", "pr": "", "sessionUrl": false }` removes the co-author trailer, the pull request footer and the session link **[V]**. `"attribution": false` does the same but needs Claude Code 2.1.281 or later, and older versions skip the whole settings file **[V]**, so the object form is safer. `includeCoAuthoredBy` is deprecated **[V]**. Add a CI check that rejects commits and pull requests containing `Co-Authored-By: Claude`, `noreply@anthropic.com`, `Claude-Session:`, `claude.ai/code` or `Generated with`, and branch names starting with `claude/`, so a miss is caught before merge.

**Codex** reads the same rules through its own instruction file and has its own approval and sandbox settings. Their names and syntax were not checked **[R]**.

**Secrets.** For every public repository, `gitleaks` (or similar) is a required pre-push check and a CI check, so a secret in a diff blocks the push **[R]**. It backs up, and does not replace, the agent's own diff check that `AGENTS.md` requires before any public push.

## 11. Order of adoption

1. Attribution object form (one line).
2. Branch and tag protection on default branches.
3. File-length script with baseline, in CI and as a PostToolUse hook.
4. Documentation rules on new code.
5. Dead-code gates.
6. Length and complexity linters with baselines.
7. Suppression-with-reason linters, before agents learn to reach for `nolint`.
8. PreToolUse guard hook in the user's settings folder, pre-push `make check`, deny and ask rules, secret scanning on public repositories.
9. jscpd and dependency-direction rules, once the layers are named.
10. Mutation testing on pull request diffs, report-only first.
