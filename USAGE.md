# Using qajob

This usage guide shows how to run qajob on calendar files, from a one-off status cancel check to a step in a CI job.

```sh
npx qajob sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N events |
| `--no-output` | only the exit status matters |
