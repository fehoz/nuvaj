# lezaz

lezaz checks Markdown files for word summary problems and prints a short, stable report you can diff in CI.

lezaz: compact md utility for word summary (typescript)


## Links

- [Releases](https://github.com/fehoz/nuvaj/releases) and [wiki](https://github.com/fehoz/nuvaj/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: heading anchors differ between renderers when titles contain punctuation or emoji, and CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Install

```sh
npm install github:fehoz/nuvaj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx lezaz input.md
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
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N files |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Trailing double spaces create hard line breaks that editors often strip.
- HTML blocks inside Markdown switch the parser into a different mode.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Heading anchors differ between renderers when titles contain punctuation or emoji. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. Trailing double spaces create hard line breaks that editors often strip. HTML blocks inside Markdown switch the parser into a different mode.

## Example report

```
lezaz: file 1: fix - heading anchors differ between renderers when titles contain
lezaz: file 2: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
lezaz: file 3: ok - fenced code blocks can use backticks or tildes, and the fenc
lezaz: file 4: fix - setext headings (underlined with === or ---) are easy to mis
lezaz: file 5: fix - trailing double spaces create hard line breaks that editors 
lezaz: file 6: warn - HTML blocks inside Markdown switch the parser into a differe
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
