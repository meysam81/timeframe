<h1 align="center">timeframe</h1>

<p align="center">
  <strong>A span of time between two datetimes as a Python object that can tell you whether it contains, overlaps, merges with or is cut by another one, so you stop hand-writing interval comparisons.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/timeframe/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/timeframe/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/timeframe/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/meysam81/timeframe?label=release&logo=github&style=flat-square"></a>
  <a href="https://github.com/meysam81/timeframe/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/timeframe?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/timeframe"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
  <br>
  <a href="https://pypi.org/project/timeframe/"><img alt="PyPI version" src="https://img.shields.io/pypi/v/timeframe?logo=pypi&logoColor=white&style=flat-square"></a>
  <a href="https://pypi.org/project/timeframe/"><img alt="Supported Python versions" src="https://img.shields.io/pypi/pyversions/timeframe?logo=python&logoColor=white&style=flat-square"></a>
  <a href="https://codecov.io/gh/meysam81/timeframe"><img alt="Coverage" src="https://img.shields.io/codecov/c/github/meysam81/timeframe?style=flat-square&logo=codecov&logoColor=white"></a>
</p>

The standard library gives you `datetime` and `timedelta` but no object for an interval. So "does
this booking overlap that one", "what is left of this window after removing that one" and "how long
is the union of these two" end up as hand-written comparisons every time. `TimeFrame` holds a start
and an end and answers those with `in`, `*`, `+` and `-`. It has no dependencies.

## Quick start

```sh
pip install timeframe
```

```python
>>> from datetime import datetime
>>> from timeframe import TimeFrame
>>> shift = TimeFrame(datetime(2021, 1, 26, 19), datetime(2021, 1, 26, 20))
>>> meeting = TimeFrame(datetime(2021, 1, 26, 19, 30), datetime(2021, 1, 26, 19, 40))
>>> meeting in shift
True
>>> shift - meeting
2021-01-26T19:00:00#2021-01-26T19:29:59.999999
2021-01-26T19:40:00.000001#2021-01-26T20:00:00
```

The last line is what is left of the shift once the meeting is removed: two frames. The
microsecond offsets are explained under [Subtraction](#subtraction).

## Operations

The examples below continue that session under shorter names, with a third frame added. Their
output is what the release on PyPI prints.

```python
>>> tf1, tf2 = shift, meeting
>>> tf3 = TimeFrame(datetime(2021, 1, 26, 19, 45), datetime(2021, 1, 26, 21, 30))
```

| You want                               | Write             | You get                              |
| -------------------------------------- | ----------------- | ------------------------------------ |
| Is a datetime or frame inside another  | `x in tf`         | `bool`                               |
| How long it is                         | `tf.duration`     | seconds, as a `float`                |
| The overlap of two frames              | `a * b`           | a frame, or an empty frame           |
| The union of two frames                | `a + b`           | one frame, or a `BatchTimeFrame`     |
| What is left of `a` after removing `b` | `a - b`           | a frame, a `BatchTimeFrame` or empty |
| Is one entirely after the other        | `a > b`, `a >= b` | `bool`                               |

### Inclusion and duration

```python
>>> tf2 in tf1
True
>>> tf3 in tf1
False
>>> datetime(2021, 1, 26, 19, 30) in tf1
True
>>> tf1.duration
3600.0
>>> tf3.duration
6300.0
```

### Comparison

`a > b` is true only when `a` starts after `b` ends, so two frames that overlap are not greater
than each other. `a >= b` is true when `a` is after `b` or overlaps it.

```python
>>> tf1 > tf2
False
>>> tf3 > tf2
True
>>> tf3 >= tf2
True
>>> tf1 == tf2
False
```

### Overlap

```python
>>> tf1 * tf2
2021-01-26T19:30:00#2021-01-26T19:40:00
>>> (tf1 * tf2).duration
600.0
>>> tf2 * tf3
Empty TimeFrame
>>> (tf2 * tf3).duration
0.0
```

### Union

Frames that overlap or touch merge into one. Frames with a gap between them come back as a
`BatchTimeFrame`, which you can iterate and ask for its `duration`.

```python
>>> tf1 + tf2
2021-01-26T19:00:00#2021-01-26T20:00:00
>>> tf1 + tf3
2021-01-26T19:00:00#2021-01-26T21:30:00
>>> (tf1 + tf3).duration
9000.0
>>> tf2 + tf3
2021-01-26T19:30:00#2021-01-26T19:40:00
2021-01-26T19:45:00#2021-01-26T21:30:00
>>> (tf2 + tf3).duration
6900.0
```

### Subtraction

`a - b` removes the part of `a` that `b` covers. The result is the frame itself when they do not
overlap, an empty frame when `b` covers all of `a`, and a `BatchTimeFrame` when `b` sits in the
middle and splits `a` in two.

```python
>>> tf1 - tf2
2021-01-26T19:00:00#2021-01-26T19:29:59.999999
2021-01-26T19:40:00.000001#2021-01-26T20:00:00
>>> (tf1 - tf2).duration
2999.999998
>>> tf2 - tf3 == tf2
True
>>> tf2 - tf1
Empty TimeFrame
```

The cut points are one microsecond away from `b`, so the result never shares an endpoint with `b`.
That is why the two pieces end at `19:29:59.999999` and start at `19:40:00.000001`, and why their
duration is 2 microseconds short of the 3000 seconds you might expect. The same one microsecond
trim applies when `b` only overlaps one side of `a`.

## Edge cases

- **Ends are inclusive for containment, exclusive for overlap.** A frame contains its own start
  and end, and `a in b` holds when `a` has the same bounds as `b`. Two frames that only touch
  (one ends where the next starts) have an empty overlap, merge under `+`, and are returned
  unchanged by `-`.
- **Empty frames.** An empty overlap or difference prints as `Empty TimeFrame` and has a
  `duration` of `0.0`. It is truthy, so test `duration`, not `if overlap:`. Its class is private,
  so do not import it. `tf + empty` and `tf - empty` return `tf`.
- **Zero length is allowed, backwards is not.** `TimeFrame(t, t)` works and has a duration of
  `0.0`. A start after the end raises `ValueError`.
- **Timezones.** Aware datetimes are compared by instant, so `10:00+02:00` and `08:00+00:00` are
  the same moment. The result keeps the `tzinfo` of the datetime it took. Mixing naive and aware
  datetimes in one operation raises `TypeError` ("can't compare offset-naive and offset-aware
  datetimes"), except `==`, which returns `False`.
- **`includes()` is deprecated.** `tf.includes(x)` still exists and emits a `DeprecationWarning`
  (since 2.0.0). Use `x in tf`, which also differs on edges: `tf.includes(tf)` is `False` because
  `includes` wants a frame strictly inside, while `tf in tf` is `True`.

## Contributing and security

Bug reports and fixes are welcome: [CONTRIBUTING.md](https://github.com/meysam81/timeframe/blob/main/CONTRIBUTING.md)
covers the setup. Please report vulnerabilities privately, as
[SECURITY.md](https://github.com/meysam81/timeframe/blob/main/SECURITY.md) describes.

## License

[MIT](https://github.com/meysam81/timeframe/blob/main/LICENSE).

---

If timeframe saved you an interval comparison, a [star](https://github.com/meysam81/timeframe)
helps other people find it.
