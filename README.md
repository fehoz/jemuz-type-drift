# jemuz-type-drift

jemuz-type-drift grew out of a script I kept copying between projects to handle type drift in CSV files.

jemuz-type-drift: compact csv utility for type drift (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about type drift
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/jemuz-type-drift/releases) and [wiki](https://github.com/fehoz/jemuz-type-drift/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jemuz-type-drift
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m jemuz-type-drift input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N rows |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because Excel adds a BOM and may use semicolons in some locales. A related trap is that empty trailing columns change the field count per row.

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Header names often differ only in case, spaces or punctuation.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
jemuz-type-drift: row 1: fix - Excel adds a BOM and may use semicolons in some locales
jemuz-type-drift: row 2: warn - empty trailing columns change the field count per row
jemuz-type-drift: row 3: ok - mixed line endings appear when files are concatenated
jemuz-type-drift: row 4: warn - header names often differ only in case, spaces or punctuatio
jemuz-type-drift: row 5: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
jemuz-type-drift: row 6: ok - numeric-looking IDs lose leading zeros when opened in spread
jemuz-type-drift: row 7: ok - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
