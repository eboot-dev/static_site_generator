# Python Datetime Operations

## Summary
Python's `datetime` represents dates and times as values you can parse, adjust, compare, and sort. Timestamp strings don't support any of that reliably, so converting them to `datetime` objects is usually the first step.

`datetime.strptime(text, format)` parses text with a known format. The format string has to match the input exactly, or it raises a `ValueError`. Common directives:

| Directive | Meaning | Example |
| --- | --- | --- |
`%Y` | 4-digit year | 2026`
`%m` | zero-padded month | `05`
`%d` | zero-padded day | `28`
`%H` | hour on a 24-hour clock | `14`
`%M` | minute | `30`
`%S` | second | `00`

A `timedelta` is a duration:

- Subtracting one `datetime` from another gives a `timedelta`.
- Adding a `timedelta` to a `datetime` (or subtracting one) gives a new datetime.

`datetime` values compare with `<`, `>`, `==`, and friends, and they sort chronologically. *Timezone-aware and naive (no timezone) datetimes can't be ordered against each other*: comparing them with `<` raises a `TypeError`.

### Docs
[`datetime` module](https://docs.python.org/3/library/datetime.html)
[`strftime()` and `strptime()` format codes](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes)
[`timedelta` objects](https://docs.python.org/3/library/datetime.html#timedelta-objects)

## Examples
Parsing two formats for the same day:
```Python
from datetime import datetime, timedelta

us_date = datetime.strptime("01/15/2024", "%m/%d/%Y")
iso_date = datetime.strptime("2024-01-15", "%Y-%m-%d")
print(us_date == iso_date)
# True
```
Durations and date math:
```Python
shipped_at = datetime(2026, 5, 25, 14, 30)
delivered_at = datetime(2026, 5, 29, 9, 0)
in_transit = delivered_at - shipped_at
print(in_transit)
# 3 days, 18:30:00
print(in_transit.days)
# 3
print(in_transit.total_seconds() / 3600)
# 90.5
print(shipped_at + timedelta(days=2))
# 2026-05-27 14:30:00
```
Sorting:
```Python
dates = [datetime(2026, 3, 1), datetime(2026, 1, 1), datetime(2026, 2, 1)]
print(min(dates))
# 2026-01-01 00:00:00
print(sorted(dates)[-1])
# 2026-03-01 00:00:00
```

A format mismatch fails:
```Python
datetime.strptime("2024-01-15", "%m/%d/%Y")
# ValueError: time data '2024-01-15' does not match format '%m/%d/%Y'
```