# tigr_datetime documentation

- [Parsing and formatting](parsing.md): ISO 8601 text, UTC offsets, what is not validated.
- [Arithmetic](arithmetic.md): Unix time, durations, differences, weekdays, leap years.
- [Troubleshooting](troubleshooting.md): import errors, traps, surprising results.

## Model

- A `datetime` is a civil date and time in UTC, with the fields `year`, `month`, `day`, `hour`, `minute`, `second`, `microsecond`. There are no time zone objects.
- The calendar is the proleptic Gregorian calendar.
- Use years 1 to 9999. Earlier years do not format correctly.
- The constructor, `datetime(year, month, day, hour=0, minute=0, second=0, microsecond=0)`, does not check ranges.
- `now()` is a stub: it always returns 2024-01-01T00:00:00Z, not the wall-clock time.

Both import forms work: `from datetime import parse`, or `import datetime` followed by `datetime.parse(...)`.

## Platforms

The tests are run on Windows x64. Other targets have not been verified.

## Where the code is

The [module map](../MODULE_MAP.md) lists the public names. To run the tests from a clone:

```
powershell -ExecutionPolicy Bypass -File tests\run_tests.ps1
```
