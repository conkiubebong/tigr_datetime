# Parsing and formatting

[Index](README.md)

## Parse ISO 8601

`parse(s)` returns a UTC `datetime`. It accepts:

- `YYYY-MM-DD`
- `YYYY-MM-DDTHH:MM:SS`
- the second form with a fraction of up to 6 digits, `.ffffff`
- the second form, with or without a fraction, followed by `Z`, `+HH:MM` or `-HH:MM`

An offset is applied, so the result is in UTC. A time without an offset is taken as UTC.

```tigr
from datetime import parse

def main() -> None:
    print(parse("2024-01-15").isoformat())                   # 2024-01-15T00:00:00
    print(parse("2024-01-15T18:00:00+05:30").isoformat())    # 2024-01-15T12:30:00
    print(parse("2024-01-15T07:30:45-05:00").isoformat())    # 2024-01-15T12:30:45
    print(parse("2024-01-15T12:30:45.1Z").isoformat())       # 2024-01-15T12:30:45.100000

main()
```

## Format

`d.isoformat()` returns `YYYY-MM-DDTHH:MM:SS`, and adds `.ffffff` when `microsecond` is not zero. It writes no `Z` or offset; add `"Z"` yourself if the reader needs one.

```tigr
from datetime import datetime

def main() -> None:
    print(datetime(2024, 1, 15, 12, 30, 45).isoformat() + "Z")    # 2024-01-15T12:30:45Z
    print(datetime(2024, 1, 15, 12, 30, 45, 5).isoformat())       # 2024-01-15T12:30:45.000005

main()
```

## Input is not validated

`parse` reads digits at fixed positions. Validate untrusted text before you pass it in:

| Input | What happens |
|---|---|
| Shorter than the form needs, such as `2024` or `2024-01-15T12:30` | the program traps (`index out of range`) |
| Offset without a colon, `+0530` | the program traps |
| Out-of-range values, `2024-13-40` | kept as they are |
| Other characters instead of digits or separators | a meaningless date, or `/` accepted in place of `-` |
| Other text after the seconds | ignored |
| More than 6 fraction digits followed by an offset | the extra digits **and the offset** are ignored |

Shorten a nanosecond fraction to 6 digits before parsing, or the offset is lost.
