# wonik

This repository holds wonik, a dependency-free TypeScript helper that makes list diff on Markdown files predictable.

wonik: compact md utility for list diff (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: fenced code blocks can use backticks or tildes, and the fence length matters, and heading anchors differ between renderers when titles contain punctuation or emoji.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx wonik input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Trailing double spaces create hard line breaks that editors often strip.

## FAQ

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Fenced code blocks can use backticks or tildes, and the fence length matters. Heading anchors differ between renderers when titles contain punctuation or emoji. HTML blocks inside Markdown switch the parser into a different mode. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Trailing double spaces create hard line breaks that editors often strip. Setext headings (underlined with === or ---) are easy to miss with a regex.

## Example report

```
wonik: file 1: fix - fenced code blocks can use backticks or tildes, and the fenc
wonik: file 2: ok - heading anchors differ between renderers when titles contain
wonik: file 3: ok - HTML blocks inside Markdown switch the parser into a differe
wonik: file 4: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
wonik: file 5: fix - trailing double spaces create hard line breaks that editors 
wonik: file 6: fix - setext headings (underlined with === or ---) are easy to mis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
