# Troubleshooting

[Index](README.md)

## `module datetime has no method ...`

The compiler has a built-in module called `datetime`. It is used when this package is not found, so the error means the compiler did not see the package. Pass the clone with `--path`, or run from the project where `daomai install tigr-datetime` recorded the module.

```
daomai run --path path/to/tigr-datetime app.tg
```

## `trap: index out of range`

Usually `parse` got text that is too short or has an offset without a colon, or `days_in_month` got a month above 12. See [input is not validated](parsing.md#input-is-not-validated).

## `now()` returns 2024-01-01

It is a stub. Get the current Unix time from another source and pass it to `from_timestamp`.

## Two equal dates are not `==`

See [comparing](arithmetic.md#comparing).

## A time is off by the UTC offset

A fraction longer than 6 digits makes `parse` ignore the offset that follows it. See [parsing](parsing.md#input-is-not-validated).
