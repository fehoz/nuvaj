# tuzoh

This repository holds tuzoh, a dependency-free TypeScript helper that makes html stats on Markdown files predictable.

tuzoh: compact md utility for html stats (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

Two details cause most bugs here. First, HTML blocks inside Markdown switch the parser into a different mode. Second, fenced code blocks can use backticks or tildes, and the fence length matters.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx tuzoh input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N files |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Trailing double spaces create hard line breaks that editors often strip.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

HTML blocks inside Markdown switch the parser into a different mode. Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
tuzoh: file 1: fix - HTML blocks inside Markdown switch the parser into a differe
tuzoh: file 2: fix - fenced code blocks can use backticks or tildes, and the fenc
tuzoh: file 3: warn - setext headings (underlined with === or ---) are easy to mis
tuzoh: file 4: warn - trailing double spaces create hard line breaks that editors 
tuzoh: file 5: ok - heading anchors differ between renderers when titles contain
tuzoh: file 6: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
tuzoh: file 7: warn - HTML blocks inside Markdown switch the parser into a differe
tuzoh: file 8: fix - fenced code blocks can use backticks or tildes, and the fenc
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
