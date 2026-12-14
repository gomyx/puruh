# puruh

puruh: point it at your YAML documents, get a list of multi doc findings, nothing more.

puruh - multi doc for YAML documents, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Motivation

Background. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. On top of that, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Running it

```sh
npx puruh sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:gomyx/puruh
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
puruh [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
puruh [note] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
puruh [repair] document #3: a document can hold several streams separated by ---
puruh [pass] document #4: anchors and aliases can expand exponentially (the billion la
puruh [note] document #5: tabs are not allowed for indentation, only spaces
puruh [pass] document #6: the Norway problem: unquoted NO, off and y become booleans u
puruh [note] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
puruh [note] document #8: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
