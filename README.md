# huraq

Use huraq when you want rrule report on calendar files to fail loudly in CI instead of quietly in production.

Rrule report checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about rrule report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/huraq/releases) and [wiki](https://github.com/tahuq/huraq/wiki)

## The problem

Edge cases drive this project. Example one: VTIMEZONE blocks can disagree with the current IANA rules. Example two: recurrence rules with time zones expand differently across DST changes.

## Quick start

```sh
npx huraq sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- UID collisions make clients merge unrelated events.
- All-day events use DATE values, not midnight date-times.

## Setup

```sh
npm install github:tahuq/huraq
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N events |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken events; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

VTIMEZONE blocks can disagree with the current IANA rules. Recurrence rules with time zones expand differently across DST changes. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded.

## Example run

```
[OK] huraq event=1 VTIMEZONE blocks can disagree with the current IANA rules
[OK] huraq event=2 recurrence rules with time zones expand differently across D
[WARN] huraq event=3 exceptions to a recurrence are stored as separate RECURRENCE
[OK] huraq event=4 UID collisions make clients merge unrelated events
[FIXABLE] huraq event=5 all-day events use DATE values, not midnight date-times
[OK] huraq event=6 lines longer than 75 octets must be folded
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

huraq only handles rrule report for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
