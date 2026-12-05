# qecub

This repository holds qecub, a dependency-free TypeScript helper that makes overlap map on cron schedules predictable.

qecub: compact cron utility for overlap map (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about overlap map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/qecub/releases) and [wiki](https://github.com/fehoz/qecub/wiki)

## Usage

```sh
npx qecub input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: time zones must be explicit or the host clock decides, and some implementations accept seconds as a sixth field and others reject it.

## Install

```sh
npm install github:fehoz/qecub
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Daylight-saving transitions can skip or repeat a scheduled hour.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Quiet hours spanning midnight need wrap-around logic.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Time zones must be explicit or the host clock decides. Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers.

## Example report

```
qecub: expression 1: ok - time zones must be explicit or the host clock decides
qecub: expression 2: ok - some implementations accept seconds as a sixth field and oth
qecub: expression 3: warn - daylight-saving transitions can skip or repeat a scheduled h
qecub: expression 4: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
qecub: expression 5: ok - quiet hours spanning midnight need wrap-around logic
qecub: expression 6: ok - @reboot and other macros are not portable across schedulers
qecub: expression 7: ok - time zones must be explicit or the host clock decides
qecub: expression 8: ok - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
