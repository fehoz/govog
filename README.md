# govog

Need ipv6 guard for network identifiers without pulling in a framework? govog does that one job in plain Python.

govog: compact net utility for ipv6 guard (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ipv6 guard
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/govog/releases) and [wiki](https://github.com/fehoz/govog/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/govog
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m govog input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: zone identifiers such as %eth0 are part of link-local IPv6 text, and 4-byte ASNs can be written as plain integers or in asdot notation.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- IPv6 addresses have several valid textual forms for the same value.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value. Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Example report

```
govog: record 1: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
govog: record 2: warn - 4-byte ASNs can be written as plain integers or in asdot not
govog: record 3: warn - leading zeros in dotted IPv4 are octal to some libraries
govog: record 4: warn - CIDR blocks with host bits set are accepted by some tools an
govog: record 5: warn - IPv6 addresses have several valid textual forms for the same
govog: record 6: fix - private and reserved ranges change slowly but do change (RFC
govog: record 7: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
govog: record 8: fix - 4-byte ASNs can be written as plain integers or in asdot not
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
