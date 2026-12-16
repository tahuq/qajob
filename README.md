# qajob

qajob validates calendar files for status cancel and reports problems in a stable, sortable format.

Status cancel checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about status cancel
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/qajob/releases) and [wiki](https://github.com/tahuq/qajob/wiki)

## The problem

UID collisions make clients merge unrelated events. That alone justifies a check. Add the fact that recurrence rules with time zones expand differently across DST changes.

## Quick start

```sh
npx qajob sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- VTIMEZONE blocks can disagree with the current IANA rules.
- All-day events use DATE values, not midnight date-times.

## Setup

```sh
npm install github:tahuq/qajob
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N events |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded.

## Example run

```
[WARN] qajob event=1 UID collisions make clients merge unrelated events
[WARN] qajob event=2 recurrence rules with time zones expand differently across D
[OK] qajob event=3 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] qajob event=4 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] qajob event=5 all-day events use DATE values, not midnight date-times
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qajob only handles status cancel for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
