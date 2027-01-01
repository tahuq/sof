# sof

sof is a TypeScript utility that inspects measured quantities for kibibyte rollup issues and returns a precise exit code.

sof - kibibyte rollup for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/sof/releases) and [wiki](https://github.com/tahuq/sof/wiki)

## Getting it

```sh
npm install github:tahuq/sof
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sof sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. US customary and imperial gallons differ by about 20 percent. On top of that, the abbreviation m can mean metre or minute depending on context.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
sof [note] quantity #1: US customary and imperial gallons differ by about 20 percent
sof [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
sof [note] quantity #3: dimensionless ratios still need a stated base to compare
sof [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
sof [repair] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

sof only handles kibibyte rollup for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
