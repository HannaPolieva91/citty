# Spec: List available subcommands in the unknown-command error

Spec ID: 2026-12-26-unknown-command-hint
Status: approved

## Problem and user

When a CLI user types a subcommand that does not exist, the error is only `Unknown command <name>` (src/command.ts:59). The user has to run `--help` to find the valid names. CLI authors who use citty get a more helpful error without writing code.

## Goals / Non-goals

Goals:

- The unknown-command error also names the subcommands the user can type.

Non-goals:

- Fuzzy matching or "did you mean" suggestions.
- New options, new error codes, new dependencies.
- Changing any other error message, including the `Default sub command ... not found in subCommands.` error (src/command.ts:76-79, same code `E_UNKNOWN_COMMAND`, but raised for a bad `default`, not for user input).
- Listing aliases (see Open questions).
- Changing how usage is printed before the error in `runMain` (src/main.ts:34-35).

## Requirements

| ID  | Requirement                                                                                                                                                                                                             | Priority | Source                                       |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | -------------------------------------------- |
| R-1 | When the user's explicit subcommand name matches no subcommand or alias, the `E_UNKNOWN_COMMAND` error message shall still contain `Unknown command <name>` and shall also list the names of the available subcommands. | must     | request; src/command.ts:56-60                |
| R-2 | The listed names shall be separated by commas and appear in the order the subcommands are defined in `subCommands`.                                                                                                     | must     | request                                      |
| R-3 | Subcommands with `meta.hidden: true` shall not be listed.                                                                                                                                                               | must     | request; src/types.ts:91                     |
| R-4 | If no visible subcommand exists, the message shall be exactly what it is today.                                                                                                                                         | must     | request                                      |
| R-5 | The error code shall remain `E_UNKNOWN_COMMAND` and the error shall still be a `CLIError`.                                                                                                                              | must     | request; AGENTS.md (Error Handling)          |
| R-6 | `subCommands` given as lazy values (function, promise, or per-entry lazy values) shall work as they do today; the list is built from the resolved definitions.                                                          | must     | AGENTS.md (Lazy Loading); src/usage.ts:80-84 |

## Contracts

The `CLIError` thrown to callers of `runCommand` and shown by `runMain`:

- `code`: `E_UNKNOWN_COMMAND` (unchanged).
- `message`: today `Unknown command <name>` (name in cyan). New format when at least one visible subcommand exists, proposed: `Unknown command <name>. Available commands: <a>, <b>, <c>` (see Open questions for the exact wording).

## Acceptance criteria

| ID   | Covers    | Criterion (EARS)                                                                                                                                                                                                                                         | Verify by                                  |
| ---- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| AC-1 | R-1, R-2  | WHEN the user runs a command that has subcommands `build`, `dev`, `test` (defined in that order) with an unknown name, the system shall throw an `E_UNKNOWN_COMMAND` error whose message contains the unknown name and `build, dev, test` in that order. | CLI output; error message via `runCommand` |
| AC-2 | R-2       | WHEN subcommands are defined in the order `zeta`, `alpha`, the system shall list them as `zeta, alpha` (definition order, not alphabetical).                                                                                                             | CLI output                                 |
| AC-3 | R-3       | WHEN a subcommand has `meta.hidden: true`, the system shall not include its name in the list, and shall list the other subcommands.                                                                                                                      | CLI output                                 |
| AC-4 | R-4       | IF every subcommand is hidden, THEN the system shall throw an error with the same message as today, `Unknown command <name>`.                                                                                                                            | CLI output; error message via `runCommand` |
| AC-5 | R-5       | WHEN the unknown-command error is raised, the system shall throw a `CLIError` with code `E_UNKNOWN_COMMAND`.                                                                                                                                             | error object via `runCommand`              |
| AC-6 | R-6       | WHERE `subCommands` or an entry is lazy (function or promise), the system shall list the visible subcommand names after resolving them.                                                                                                                  | CLI output                                 |
| AC-7 | R-1       | WHEN the unknown name is not a subcommand key or an alias, the system shall raise the error; WHEN the name matches an alias or a hidden subcommand's key, the system shall behave as today (run the subcommand, no error).                               | CLI behaviour                              |
| AC-8 | Non-goals | WHEN a `default` subcommand names a key that is missing from `subCommands`, the system shall raise the same message as today (`Default sub command <name> not found in subCommands.`).                                                                   | error message via `runCommand`             |
| AC-9 | R-1       | WHEN `runMain` handles the error, the system shall print usage and then the new message, as today's flow does for CLI errors.                                                                                                                            | CLI output                                 |

## Edge cases

- EC-1: Exactly one visible subcommand: the list contains that one name, with no trailing comma.
- EC-2: Subcommand names contain characters such as `-` or `:`: they are listed as written in `subCommands`.
- EC-3: Nested subcommands: the list contains only the direct subcommands of the command where the name failed to match, not those of parents or children.
- EC-4: A lazy entry resolves to a command whose `meta` is lazy: hidden status is read from the resolved meta (as usage does, src/usage.ts:83-84).
- EC-5: Many subcommands: all visible names are listed, with no truncation. No limit (decided 2026-12-26).
- EC-6: A user-typed name that matches a hidden subcommand key still runs it (unchanged); it is never shown in the error.
- EC-7: Color: the existing cyan on the unknown name stays. Whether the listed names are colored is undecided (see Open questions). `NO_COLOR` and the other color rules from AGENTS.md still apply.

## Non-functional requirements

- NFR-1: The error path shall add no new runtime dependency (AGENTS.md: zero dependencies).
- NFR-2: The existing happy path (a matching subcommand) shall do no extra work; the list is built only when raising the error.
- NFR-3: Resolving lazy subcommands for the list shall not change the time to run a valid command. No target beyond NFR-2 (decided 2026-12-26).

## Untrusted inputs

- The unknown name comes from `argv`. It is already echoed in the message today; this feature does not add new uses of it. Subcommand names come from the CLI author's definition and are trusted.

## Open questions

1. Exact wording and punctuation of the list (proposed: `Unknown command <name>. Available commands: a, b, c`). No existing test pins the full message; test/main.test.ts:245-246 only checks `Unknown command`.
2. Are subcommand aliases (`meta.alias`) listed? This spec lists only the keys of `subCommands`, as "names of the available subcommands" and the request were read. Usage lists aliases (src/usage.ts:87-90).
3. Should the listed names be colored (cyan) like the unknown name?
   Decided 2026-12-26: the proposed wording is used, aliases are not listed, the listed names have no colour.
