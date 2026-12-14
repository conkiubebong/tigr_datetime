# Module map

**tigr-datetime**: dates and times in UTC.

- Distribution: `tigr-datetime`. Import name: `datetime`.
- Dependencies: none.

## Capabilities

| Task | Public API | Source owner |
| --- | --- | --- |
| Parse and format ISO 8601 | `parse`, `datetime.isoformat` | `__init__.tg` |
| Unix time | `datetime.timestamp`, `from_timestamp` | `__init__.tg` |
| Durations and differences | `timedelta`, `datetime.add`, `datetime.sub`, `datetime.diff` | `__init__.tg` |
| Calendar | `is_leap_year`, `days_in_month`, `datetime.weekday` | `__init__.tg` |
| Current time (stub, fixed value) | `now` | `__init__.tg` |

## Source ownership

- `datetime/__init__.tg`: the whole module.

## Public API

- `datetime(year, month, day, hour, minute, second, microsecond)`: `isoformat()`, `timestamp()`, `weekday()`, `add(delta)`, `sub(delta)`, `diff(other)`.
- `timedelta(days, seconds, microseconds)`: `total_seconds()`.
- Functions: `parse(s)`, `from_timestamp(ts)`, `now()`, `is_leap_year(year)`, `days_in_month(year, month)`.

## Documentation and tests

- `datetime/docs/`: user documentation; [index](docs/README.md).
- `tests/`: run `tests/run_tests.ps1`. There are no benchmarks.
