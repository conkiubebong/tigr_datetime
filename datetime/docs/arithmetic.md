# Arithmetic

[Index](README.md)

## Unix time

`d.timestamp()` gives whole Unix seconds; the microseconds are dropped. `from_timestamp(ts)` converts back. Dates before 1970 have negative timestamps.

```tigr
from datetime import datetime, from_timestamp

def main() -> None:
    print(datetime(2024, 1, 1).timestamp())    # 1704067200
    print(from_timestamp(-1).isoformat())      # 1969-12-31T23:59:59

main()
```

## Durations

`timedelta(days=0, seconds=0, microseconds=0)` stores the three values as given; it does not normalise them. `total_seconds()` returns `days * 86400 + seconds` as an `int` and ignores `microseconds`.

`d.add(delta)` and `d.sub(delta)` return a new `datetime`; `d` is not changed. There are no month or year units.

```tigr
from datetime import datetime, timedelta

def main() -> None:
    d = datetime(2023, 12, 31, 23, 59, 59)
    print(d.add(timedelta(0, 1)).isoformat())    # 2024-01-01T00:00:00
    print(d.sub(timedelta(1)).isoformat())       # 2023-12-30T23:59:59

main()
```

Keep `delta.microseconds` between -999999 and 999999. Only one second is carried, so a larger value gives a `datetime` with an invalid `microsecond`.

## Differences

`a.diff(b)` is `a - b` as a `timedelta`. In the result `seconds` is 0 to 86399 and `microseconds` is 0 to 999999; only `days` can be negative.

```tigr
from datetime import datetime

def main() -> None:
    expiry = datetime(2024, 3, 1)
    today = datetime(2024, 1, 15, 12, 0, 0)
    left = expiry.diff(today)
    print(left.days)               # 45
    print(left.total_seconds())    # 3931200

main()
```

Because microseconds are kept separately, a difference of -0.000001 s is `days = -1`, `seconds = 86399`, `microseconds = 999999`, and `total_seconds()` is -1.

## Comparing

`==` on two `datetime` objects does not compare their values. Compare `timestamp()`, and `microsecond` when it matters.

```tigr
from datetime import parse

def main() -> None:
    a = parse("2024-01-15T12:00:00Z")
    b = parse("2024-01-15T19:00:00+07:00")
    print(a.timestamp() == b.timestamp())    # True
    print(a.timestamp() < b.timestamp())     # False

main()
```

## Calendar helpers

- `d.weekday()`: 0 is Monday, 6 is Sunday.
- `is_leap_year(year)`
- `days_in_month(year, month)`: `month` is 1 to 12; it is not checked.

```tigr
from datetime import datetime, days_in_month, is_leap_year

def main() -> None:
    print(datetime(2024, 1, 1).weekday())    # 0
    print(is_leap_year(2100))                # False
    print(days_in_month(2024, 2))            # 29

main()
```
