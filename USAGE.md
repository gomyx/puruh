# puruh guide

puruh: point it at your YAML documents, get a list of multi doc findings, nothing more.

```sh
npx puruh sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
