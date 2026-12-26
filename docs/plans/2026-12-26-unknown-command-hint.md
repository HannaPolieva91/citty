# Plan: List available subcommands in the unknown-command error

Status: approved
Spec: specs/2026-12-26-unknown-command-hint.md (Status: approved, line 3)
Execution: single-agent

## 1. Goal and non-goals

Goal: when the user types an unknown subcommand, the `E_UNKNOWN_COMMAND` error also lists the visible subcommand keys (R-1 to R-6).

Non-goals (from the spec): fuzzy matching, new options, codes or dependencies, changes to other messages (including `Default sub command ... not found` at src/command.ts:76-79), listing aliases, and changes to the usage printing in src/main.ts:34-35.

## 2. Assumptions and open questions

The spec's Open questions are not resolved. This plan uses the spec's own defaults, so a human must confirm them (see "Needs human approval"):

- A1 (Q1): wording is `Unknown command <name>. Available commands: a, b, c` (spec line 32).
- A2 (Q2): only `subCommands` keys are listed, not aliases (spec lines 8-16, 66).
- A3 (Q3): the listed names are plain, not colored. Only the unknown name stays cyan (EC-7). This is the least-risk default. If the human wants cyan names, only the join step in T1 changes.
- A4 (EC-5, NFR-3): no truncation, and no timing target beyond NFR-2.

## 3. Existing patterns to follow (file:line)

- Throw site to change: src/command.ts:56-60 (`_findSubCommand` returns undefined, then `throw new CLIError(...)`).
- Visible-name logic to mirror: src/usage.ts:81-86 (`resolveValue(sub)`, `resolveValue(subCmd?.meta)`, skip when `meta?.hidden`). This handles lazy entries and lazy meta (R-6, EC-4).
- Private helpers live under `// --- internal ---` in src/command.ts:148, with an `_` prefix (e.g. `_findSubCommand`, src/command.ts:150).
- `resolveValue` is already imported at src/command.ts:3.
- Test pattern: test/main.test.ts:235-248 (`commandModule.runCommand(command, { rawArgs: ["unknown"] })` with `rejects`). The only current assertion is `toThrow("Unknown command")`, so it stays valid.
- `meta.hidden` type: src/types.ts:91.

## 4. Decision

Add an internal helper `_listVisibleSubCommandNames(subCommands)` in src/command.ts. It is called only in the failure branch, so the happy path does no extra work (NFR-2). It iterates `Object.entries(subCommands)` in definition order (R-2) and skips entries whose resolved meta has `hidden: true` (R-3). It returns the keys as written (EC-2). The throw site then appends `. Available commands: ${names.join(", ")}` when `names.length > 0`. Otherwise the message is exactly as today (R-4).

The `explicitName` branch only runs for the user-typed name, so the `default` error is untouched (AC-8). Nesting (EC-3) is satisfied because `subCommands` is the failing command's own map.

Rejected:

- Reusing `renderUsage` internals: it builds colored lines and includes aliases.
- Adding a new exported util: it would widen the public API (src/index.ts).
- Sorting names: it violates R-2.

## 5. Contracts

`CLIError` from `runCommand` (class from src/_utils.ts):

- `code`: `"E_UNKNOWN_COMMAND"` (unchanged).
- `message`, at least one visible subcommand: `Unknown command ${cyan(name)}. Available commands: ${visibleKeys.join(", ")}`.
- `message`, no visible subcommand: `Unknown command ${cyan(name)}` (unchanged).

Internal helper, not exported from src/index.ts:
`async function _listVisibleSubCommandNames(subCommands: SubCommandsDef): Promise<string[]>`

No schema, data, dependency or public API change.
Needs human approval: yes (wording A1, alias exclusion A2, no coloring A3).

## 6. Tasks

### T1 — Build the available-commands list in the unknown-command error

- Wave: 1
- Depends on: none
- Owned files: src/command.ts, test/main.test.ts
- Read-only context: src/usage.ts:78-93, src/types.ts:85-95, src/_color.ts, src/_utils.ts, src/main.ts:25-40
- Skills: engineering-paved-path:typescript-expert (strict mode, `verbatimModuleSyntax`, explicit `.ts` import extensions); engineering-paved-path:unit-testing (assertions on message content; each test has an expected-behaviour comment; no snapshots of dynamic output)
- Requirements covered: R-1 to R-6; AC-1 to AC-9; EC-1 to EC-7; NFR-1, NFR-2, NFR-3
- Acceptance criteria:
  - Implement the helper and the throw-site change per sections 4 and 5. Do not touch the `Default sub command` throw.
  - Add tests in test/main.test.ts next to the existing test at line 235, using `commandModule.runCommand`. Each case checks the message and `code`, and `CLIError` instance for at least the first:
    1. `build, dev, test` defined in that order: message contains `Unknown command`, the unknown name and `build, dev, test` (AC-1, AC-5).
    2. `zeta`, `alpha`: message contains `zeta, alpha` (AC-2).
    3. One hidden entry among visible ones: the hidden key is absent and the others are listed (AC-3).
    4. All entries hidden: `error.message` equals the message with no `Available commands` text (AC-4).
    5. Alias and hidden-key matches (`i` for an aliased command, a hidden key) run the subcommand with no error (AC-7, EC-6).
    6. `subCommands` as a function or promise, and an entry as a function or promise with lazy `meta`, are listed after resolution (AC-6, EC-4).
    7. Single visible subcommand: `Available commands: only` with no trailing comma (EC-1).
    8. Names like `db:migrate` and `dry-run` are listed as written (EC-2).
    9. Nested: a parent has `child`, whose `subCommands` are `x` and `y`. A bad name at the child level lists `x, y` only, not the parent's keys (EC-3).
    10. Bad `default` key: message is still `Default sub command <name> not found in subCommands.` (AC-8).
    11. Aliases are not listed: a command with `alias: "i"` does not show `i` in the list (A2).
  - AC-9: add a `runMain` test that mocks the process exit and console in the same way as the existing tests in test/main.test.ts. It checks that usage is printed first and that the error message then includes the list.
  - The existing test at test/main.test.ts:235-248 still passes unchanged.
- Verification: `pnpm vitest run test/main.test.ts` → all pass. Then `pnpm test` (lint, `tsgo --noEmit`, `vitest run --coverage`) → exit 0.
- Out of scope: alias listing, coloring of the list, truncation, fuzzy matching, src/usage.ts and src/main.ts changes, public API additions.

### T2 — Update AGENTS.md

- Wave: 2
- Depends on: T1
- Owned files: AGENTS.md
- Read-only context: src/command.ts (final), AGENTS.md:59-61
- Skills: none
- Requirements covered: none directly. AGENTS.md says to keep it updated (line 5).
- Acceptance criteria: the "Error Handling" section states in one sentence that `E_UNKNOWN_COMMAND` for a user-typed name lists the visible subcommand keys. No other lines change.
- Verification: `pnpm lint` → exit 0 (`oxlint . && oxfmt --check`, package.json:19).
- Out of scope: any other documentation.

## 7. Final verification and coverage

Commands, from package.json scripts (lines 19, 24, 25) and AGENTS.md "Scripts":

- `pnpm test` runs lint, then `pnpm test:types`, then `vitest run --coverage`.
- `pnpm build` is optional (obuild). It is not needed, because there are no new exports.

| Requirement      | Task | How it is verified                                                                                       |
| ---------------- | ---- | -------------------------------------------------------------------------------------------------------- |
| R-1, AC-1, AC-9  | T1   | tests 1 and the `runMain` test                                                                           |
| R-2, AC-2        | T1   | test 2                                                                                                   |
| R-3, AC-3        | T1   | test 3                                                                                                   |
| R-4, AC-4        | T1   | test 4                                                                                                   |
| R-5, AC-5        | T1   | code and `CLIError` checks in test 1                                                                     |
| R-6, AC-6, EC-4  | T1   | test 6                                                                                                   |
| AC-7, EC-6       | T1   | test 5                                                                                                   |
| AC-8             | T1   | test 10                                                                                                  |
| EC-1, EC-2, EC-3 | T1   | tests 7, 8, 9                                                                                            |
| EC-5, EC-7       | T1   | no truncation and uncolored list, implemented per A3-A4; no dedicated test beyond the `toContain` checks |
| NFR-1            | T1   | `package.json` dependencies unchanged; no new imports                                                    |
| NFR-2            | T1   | helper is called only inside the `!subCommand` branch (code review)                                      |
| NFR-3            | T1   | no change on the happy path; not separately measured                                                     |
| AGENTS.md upkeep | T2   | `pnpm lint`                                                                                              |
