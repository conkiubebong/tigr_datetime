# tigr_datetime

Dates and times for Tigr: parse and format ISO 8601, convert to and from Unix time, calendar arithmetic and durations. Everything is UTC. `now()` is a stub that always returns 2024-01-01T00:00:00Z. Tested on Windows x64.

## Install

```
daomai install tigr_datetime
```

The v0.1.0 release archive is currently not downloadable, so this command fails. Until it is published, clone this repository and pass it to the compiler:

```
daomai run --path path/to/tigr_datetime app.tg
```

## Quick start

```tigr
from datetime import parse, timedelta

def main() -> None:
    start = parse("2024-01-31T23:00:00+07:00")
    print(start.isoformat())                      # 2024-01-31T16:00:00
    print(start.add(timedelta(30)).isoformat())   # 2024-03-01T16:00:00

main()
```

## Imports

| Import | Gives | Page |
|---|---|---|
| `datetime` | `datetime`, `timedelta`, `parse`, `from_timestamp`, `now` | [Parsing and formatting](datetime/docs/parsing.md), [Arithmetic](datetime/docs/arithmetic.md) |
| `datetime` | `is_leap_year`, `days_in_month` | [Arithmetic](datetime/docs/arithmetic.md#calendar-helpers) |

`datetime` is also the name of a module built into the compiler. See [troubleshooting](datetime/docs/troubleshooting.md) if the compiler reports that `datetime` has no such method.

Full index: [datetime/docs/README.md](datetime/docs/README.md). Licence: MIT or Apache-2.0.
