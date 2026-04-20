# Proquitick

## About

Proquintic is a standalone HTML page that shows a clock that displays date and time as two proquint numbers.

The Proquint numbers are described in this page: https://arxiv.org/html/0901.4016

## Clock display example

This is how clock looks like:

```text
bizop-dabih
jibok-babik
```

Here the first line means the date 2026-04-20. The formula is `year << 16 + month << 10 + day` encoded as a proquint number.

The second line means the time 21:38:22. The formula is `(hours << 10 + minutes) << 16 + seconds`.
