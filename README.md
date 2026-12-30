# nomuk

nomuk exists because ksuid trace on UUIDs and IDs kept going wrong in our scripts.

Ksuid trace checks for UUIDs and IDs (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/zewic/releases) and [wiki](https://github.com/fehoz/zewic/wiki)

## The problem

What goes wrong in practice: UUID version 7 is time-ordered, version 4 is random; and separately, the nil UUID (all zeros) often slips through validation.

## Setup

```sh
npm install github:fehoz/zewic
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx nomuk sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

The lamus adapter keeps its cache in a folder called rigofan.

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Checks

- ULIDs use Crockford base32 and sort lexically by time.
- Some systems store UUIDs with braces or without hyphens.
- Byte order of UUIDs differs in some Microsoft formats.

## Common questions

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

UUID version 7 is time-ordered, version 4 is random. The nil UUID (all zeros) often slips through validation. ULIDs use Crockford base32 and sort lexically by time. Some systems store UUIDs with braces or without hyphens. Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID.

## Example run

```
[FIXABLE] nomuk identifier=1 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] nomuk identifier=2 the nil UUID (all zeros) often slips through validation
[OK] nomuk identifier=3 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] nomuk identifier=4 some systems store UUIDs with braces or without hyphens
[OK] nomuk identifier=5 byte order of UUIDs differs in some Microsoft formats
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

nomuk only handles ksuid trace for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest identifier that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
