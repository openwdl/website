---
slug: announcing-wdl-1-1-4
title: "Announcing WDL 1.1.4"
date: 2026-12-09T11:10:00-06:00
authors: [clay-mcleod]
genre: release
standfirst: "WDL 1.1.4 defines file system behavior in workflows, numeric literal forms, and `String` coercions, and makes the coercion rules exhaustive."
version: 1.1.4
specUrl: "https://github.com/openwdl/wdl/blob/wdl-1.1/SPEC.md"
legacyPath: "/wdl/bioinformatics/workflows/announcing-wdl-1-1-4/"
---

[WDL v1.1.4](https://github.com/openwdl/wdl/blob/wdl-1.1/SPEC.md) is a patch release to the 1.1 specification. It shipped on December 9 alongside [WDL v1.4](/blog/announcing-wdl-1-4-0/) and patch releases for [1.3](/blog/announcing-wdl-1-3-1/), [1.2](/blog/announcing-wdl-1-2-2/), and [1.0](/blog/announcing-wdl-1-0-1/).

Most of these changes began as questions from engine authors about behavior the specification left open. WDL 1.1 is the earliest version that most of these fixes apply to, so they landed here first and were carried forward to 1.2, 1.3, and 1.4. The full list is in the [1.1.4 changelog](https://github.com/openwdl/wdl/blob/wdl-1.1/CHANGELOG.md#version-114).

## Changes that can affect existing documents

Three changes can make a document that an engine accepted before invalid. None of them reverses behavior the specification defined. Each one fills a gap in the specification, so a document affected by it depended on how a particular engine filled that gap.

**Unlisted coercions are invalid.** The specification did not define this before. The coercion table said it listed every globally valid coercion, and a separate list named the deprecated exceptions an engine may allow. Neither said what an engine must do with a coercion on neither list, so engines could accept coercions that others rejected. A document that relied on one did not have portable behavior. A coercion is now valid only if the table lists it, another section allows it in a specific context, or it is one of the deprecated limited exceptions. Engines must reject any other coercion, and must do so during static analysis unless the source type is known only at runtime. For example, `Boolean flag = 1` is an error. The rule also lets the conformance tests require that error ([#806](https://github.com/openwdl/wdl/issues/806), [#809](https://github.com/openwdl/wdl/pull/809)).

**Legacy octal literals such as `0755` are invalid.** The specification did not define this before. Earlier versions showed decimal examples but gave no grammar for numeric literals, so engines had to guess which forms to accept ([#774](https://github.com/openwdl/wdl/issues/774)). Programming languages disagree on `0755`: C and Java read it as octal 493, and Python 3 rejects it. Choosing either meaning would give some documents a different number than their authors expected, so the specification rejects the form. Write `0o755` for octal or `755` for decimal ([#791](https://github.com/openwdl/wdl/pull/791)).

**`after` is a reserved keyword.** The reserved keyword list was incomplete. `after` has been a keyword in call statements since WDL 1.1, but the reserved keyword list left it out. The list now matches the grammar, so `after` cannot name a declaration, call, task, workflow, struct, or alias ([#766](https://github.com/openwdl/wdl/pull/766)).

## New coercions and literal forms

**`String` coerces to `Int`, `Float`, and `Boolean`.** These coercions are now globally valid. Leading and trailing whitespace is ignored, `Boolean` values compare case-insensitively, and a value that does not parse raises an error at runtime. The same rules apply to `read_int`, `read_float`, and `read_boolean` ([#797](https://github.com/openwdl/wdl/pull/797)):

```wdl
Int count = " 42 "
Float ratio = "3.5"
Boolean paired = "TRUE"
```

This change only adds behavior, so no document that was valid before becomes invalid. Patch releases rarely add behavior, but in this case the specification and the engines had disagreed for years. Cromwell has coerced `String` to `Int` and `Float` since 2015, and miniwdl since 2019, and much existing WDL depends on it. The specification listed these coercions only as deprecated exceptions that an engine may allow, and engines still handle `Boolean` differently. Defining all three with one set of parsing rules, shared with the `read_*` functions, makes that common behavior portable. The cost is that a bad value fails at runtime rather than during type checking. Authors who want an earlier warning can use a linter; Sprocket is adding a rule for these coercions ([#806](https://github.com/openwdl/wdl/issues/806)).

**Numeric literals have defined forms.** `Int` literals may be decimal, hexadecimal (`0xcafe`), octal (`0o755`), or binary (`0b101010`). `Float` literals also have an exact grammar, such as `1.`, `1.0`, `.5`, and `1.25e-3`. `read_int`, `read_float`, and the `String` coercions accept the same forms ([#791](https://github.com/openwdl/wdl/pull/791)).

## Clarifications

These define behavior the specification left open. Engines may need to change, but none of these changes reverses behavior an earlier version defined.

- **Struct coercion.** Coercing an `Object` or `Map[String, X]` to a struct checks each provided value against its member type and allows optional members to be omitted. The coercion table previously suggested that every member had to accept `X`, and the limited exceptions contradicted it. Both now match the struct assignment rules ([#802](https://github.com/openwdl/wdl/pull/802)).
- **Workflow file paths.** Each workflow run has one logical file system. A path in a workflow expression refers to the same resource at the top level, inside a `scatter` or conditional, and in subworkflows, even when the engine evaluates those expressions on different machines ([#788](https://github.com/openwdl/wdl/pull/788)).
- **Output colocation.** Task `File` outputs that share a parent directory stay in the same directory when the engine moves them to storage. Companion files, such as a BAM and its index, stay together ([#796](https://github.com/openwdl/wdl/pull/796)).
- **Remainder.** `%` truncates the quotient toward zero, so the result has the sign of the left operand: `-5.5 % 2.0` is `-1.5`. A right-hand operand of zero raises an error ([#789](https://github.com/openwdl/wdl/pull/789)).
- **Defaulted inputs.** An input with a default keeps its declared type. Callers may omit it or pass `None`, whether or not the type is optional. This release also brings over the table from WDL 1.2 that shows which value the input takes in each case ([#792](https://github.com/openwdl/wdl/pull/792)).

## Example fixes

The `sample_quality_scores.json` example had a trailing comma and now parses ([#805](https://github.com/openwdl/wdl/pull/805)). Conformance results for each engine are on the [WDL 1.1 README](https://github.com/openwdl/wdl/blob/wdl-1.1/README.md).

## Thanks

Thank you to [@Serial-ATA](https://github.com/Serial-ATA) for the reserved keyword fix, [@adamnovak](https://github.com/adamnovak) for the example corrections, [@peterhuene](https://github.com/peterhuene) for reviews and Sprocket test updates, [@patmagee](https://github.com/patmagee) for branch governance, and everyone who reported these issues.

If you find something in the specification that is unclear, open an [issue](https://github.com/openwdl/wdl/issues) or a [pull request](https://github.com/openwdl/wdl/pulls), or join the [OpenWDL Slack](https://openwdl.slack.com).
