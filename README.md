# tozik-quote-escape

This repository holds tozik-quote-escape, a dependency-free Python helper that makes quote escape on CSV files predictable.

tozik-quote-escape: compact csv utility for quote escape (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about quote escape
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/tozik-quote-escape/releases) and [wiki](https://github.com/fehoz/tozik-quote-escape/wiki)

## Why

The tool exists because Excel adds a BOM and may use semicolons in some locales. A related trap is that header names often differ only in case, spaces or punctuation.

## Usage

```sh
python -m tozik-quote-escape input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Mixed line endings appear when files are concatenated.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Empty trailing columns change the field count per row.

## Install

```sh
pip install git+https://github.com/fehoz/tozik-quote-escape
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Mixed line endings appear when files are concatenated. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row.

## Example report

```
tozik-quote-escape: row 1: ok - Excel adds a BOM and may use semicolons in some locales
tozik-quote-escape: row 2: warn - header names often differ only in case, spaces or punctuatio
tozik-quote-escape: row 3: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
tozik-quote-escape: row 4: fix - mixed line endings appear when files are concatenated
tozik-quote-escape: row 5: warn - numeric-looking IDs lose leading zeros when opened in spread
tozik-quote-escape: row 6: warn - empty trailing columns change the field count per row
tozik-quote-escape: row 7: fix - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
