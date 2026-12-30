# xogon

xogon grew out of a script I kept copying between projects to handle html guard in Markdown files.

xogon: compact md utility for html guard (typescript)


## Links

- [Releases](https://github.com/gomyx/musix/releases) and [wiki](https://github.com/gomyx/musix/wiki)

## Why

The tool exists because HTML blocks inside Markdown switch the parser into a different mode. A related trap is that setext headings (underlined with === or ---) are easy to miss with a regex.

## Usage

```sh
npx xogon input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Trailing double spaces create hard line breaks that editors often strip.
- Fenced code blocks can use backticks or tildes, and the fence length matters.

## Install

```sh
npm install github:gomyx/musix
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

HTML blocks inside Markdown switch the parser into a different mode. Setext headings (underlined with === or ---) are easy to miss with a regex. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip. Fenced code blocks can use backticks or tildes, and the fence length matters. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
xogon: file 1: warn - HTML blocks inside Markdown switch the parser into a differe
xogon: file 2: ok - setext headings (underlined with === or ---) are easy to mis
xogon: file 3: fix - heading anchors differ between renderers when titles contain
xogon: file 4: warn - trailing double spaces create hard line breaks that editors 
xogon: file 5: ok - fenced code blocks can use backticks or tildes, and the fenc
xogon: file 6: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
xogon: file 7: ok - HTML blocks inside Markdown switch the parser into a differe
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
