---
slug: announcing-wdl-1-0-1
title: "Announcing WDL 1.0.1"
date: 2026-12-09T11:00:00-06:00
authors: [clay-mcleod]
genre: release
standfirst: "WDL 1.0.1 is the first patch release to WDL 1.0, clarifying defaulted inputs and the remainder operator and correcting a struct example."
version: 1.0.1
specUrl: "https://github.com/openwdl/wdl/blob/wdl-1.0/SPEC.md"
legacyPath: "/wdl/bioinformatics/workflows/announcing-wdl-1-0-1/"
---

[WDL v1.0.1](https://github.com/openwdl/wdl/blob/wdl-1.0/SPEC.md) is the first patch release to the 1.0 specification. It shipped on December 9 alongside [WDL v1.4](/blog/announcing-wdl-1-4-0/) and patch releases for [1.3](/blog/announcing-wdl-1-3-1/), [1.2](/blog/announcing-wdl-1-2-2/), and [1.1](/blog/announcing-wdl-1-1-4/).

Many workflows still declare `version 1.0`, so WDL 1.0 now has its own maintained [`wdl-1.0` branch](https://github.com/openwdl/wdl/tree/wdl-1.0). Fixes that apply to 1.0 land there first and are carried forward to later versions. This release contains three changes and no new features. None of them reverses behavior the 1.0 specification defined: two define behavior it left open, and one corrects an example that contradicted its own text. The full list is in the [1.0.1 changelog](https://github.com/openwdl/wdl/blob/wdl-1.0/CHANGELOG.md#version-101).

## Changes

- **Defaulted inputs.** An input with a default keeps its declared type. Callers may omit it or supply an undefined value, whether or not the type is optional. If the caller omits the input, the default applies. If the caller supplies an undefined value, such as `null` in the input JSON, the default applies only when the declared type is not optional. The specification now includes a table that shows which value the input takes in each case ([#792](https://github.com/openwdl/wdl/pull/792)).
- **Remainder.** The specification said only that `%` returns the remainder, without saying how negative operands or a zero divisor behave. `%` now truncates the quotient toward zero, so the result has the sign of the left operand: `5.5 % 2.0` is `1.5`, and `-5.5 % 2.0` is `-1.5`. A right-hand operand of zero raises an error ([#789](https://github.com/openwdl/wdl/pull/789)).
- **Struct assignment example.** The example for assigning a struct from an object literal used map-literal syntax, which suggested that WDL 1.0 coerces maps to structs. It now uses an object literal ([#801](https://github.com/openwdl/wdl/pull/801)):

  ```wdl
  Person a = object {
      name: "John",
      age: 30
  }
  ```

## Thanks

Thank you to [@peterhuene](https://github.com/peterhuene) for reviewing these changes, and to everyone who reported these issues.

If you find something in the specification that is unclear, open an [issue](https://github.com/openwdl/wdl/issues) or a [pull request](https://github.com/openwdl/wdl/pulls), or join the [OpenWDL Slack](https://openwdl.slack.com).
