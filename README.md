# jafen

Need status hist for log files without pulling in a framework? jafen does that one job in plain Python.

jafen: compact log utility for status hist (python)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/jafen/releases)
- [Wiki](https://github.com/fehoz/jafen/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jafen
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m jafen input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |

## Why

Two details cause most bugs here. First, trace IDs may be hex, UUIDs or base64 depending on the tracer. Second, log rotation can split one event across two files.

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Time zones are often implied rather than written.
- Timestamps come in several formats in the same file once services are mixed.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
jafen: line 1: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
jafen: line 2: warn - log rotation can split one event across two files
jafen: line 3: warn - multi-line stack traces break line-oriented tools
jafen: line 4: ok - time zones are often implied rather than written
jafen: line 5: warn - timestamps come in several formats in the same file once ser
jafen: line 6: fix - ANSI colour codes end up in files when a TTY is detected wro
jafen: line 7: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- unreleased: initial version.
