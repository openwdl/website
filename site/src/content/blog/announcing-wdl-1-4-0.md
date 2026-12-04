---
slug: announcing-wdl-1-4-0
title: "Announcing WDL 1.4.0"
date: 2026-11-28T12:00:00-06:00
authors: [clay-mcleod]
genre: release
standfirst: "WDL 1.4 introduces modules for sharing versioned WDL code, adds input and output validation, and continues to smooth out everyday workflow development."
featured: true
version: 1.4.0
specUrl: "https://github.com/openwdl/wdl/blob/wdl-1.4/SPEC.md"
legacyPath: "/wdl/bioinformatics/workflows/announcing-wdl-1-4-0/"
---

When we released [WDL v1.3](/blog/announcing-wdl-1-3-0/) earlier this year, we said to expect one more minor release before we turned our attention to WDL 2.0. Today, we're happy to announce that release—[WDL v1.4](https://github.com/openwdl/wdl/blob/wdl-1.4/SPEC.md).

If v1.3 was about quality of life, v1.4 is about something the community has wanted for a long time: a real way to share WDL code. The centerpiece of this release is a **module system** that lets you depend on someone else's tasks by version, pin exactly what you ran, and verify who published it. It resolves [#226](https://github.com/openwdl/wdl/issues/226), a request for versioned imports that has been open since 2018. As with v1.3, existing documents keep working unchanged.

We'll cover the main additions below: modules and the new import forms that come with them, multiple workflows per document, input and output validation, a `!` operator for unwrapping optional values, typed tables, directory listing, a `preemptible` hint, and a handful of smaller improvements.

## Sharing Code

### Modules

In the v1.3 post, we built a small spell-casting workflow around an `Element` enum and a `cast` task. Suppose a fellow wizard likes our spells and wants to use them. Before WDL v1.4, they had two options, and neither was good. They could copy our file into their repository, where it would slowly drift from ours. Or they could import it by URL:

```wdl
import "https://raw.githubusercontent.com/wizards/spellbook/main/spells.wdl"
```

A URL import has no version. If we change the file on `main`, their workflow changes with it, and nothing records which version they ran last week. Nothing tells them whether the file was tampered with, either.

WDL v1.4 introduces **modules**, defined in a new companion specification, [`modules/SPEC.md`](https://github.com/openwdl/wdl/blob/wdl-1.4/modules/SPEC.md), and implemented in [#765](https://github.com/openwdl/wdl/pull/765). A module is simply a directory with a `module.json` manifest and one or more WDL files. Here's our spellbook as a module:

```
spellbook/
├── module.json
└── index.wdl
```

```json
{
  "name": "spellbook",
  "license": "MIT",
  "description": "Spells for the discerning wizard"
}
```

The `index.wdl` file is the module's *entrypoint*—what consumers get when they import the module by name. Ours holds a pared-down version of the spells from the v1.3 post, where each element's value is the power of its spell:

```wdl
version 1.4

# Each element's value is the base power of its spell.
enum Element[Int] {
  Fire = 10,
  Ice = 8,
  Lightning = 12
}

task cast {
  input {
    Element element
  }

  Int power = value(element)

  command <<<
    echo "Casting ~{element} with power ~{power}!" >&2
    awk "BEGIN { printf \"%.2f\", rand() * ~{power} }"
  >>>

  output {
    Float damage = read_float(stdout())
  }
}
```

To publish version 1.0.0, we push the module to a Git repository and tag a commit `v1.0.0`. That's it—there's no registry, no upload step, and no account to create. As with [Go modules](https://go.dev/doc/modules/managing-source), a module's version *is* its Git tag.

Our fellow wizard declares the dependency in their own `module.json`. The key, `spellbook`, is whatever name *they* want to use for it. It doesn't need to match anything on our side, so there's no global namespace for anyone to squat on.

```json
{
  "name": "wizard-tower",
  "license": "MIT",
  "dependencies": {
    "spellbook": {
      "git": "https://github.com/wizards/spellbook",
      "version": "^1.0.0"
    }
  }
}
```

Then they import it with an unquoted, *symbolic* path:

```wdl
version 1.4

import { cast, Element } from spellbook

workflow spellcaster {
  input {
    Element element
  }

  call cast { element }

  output {
    Float damage = cast.damage
  }
}
```

The `^1.0.0` requirement accepts any compatible 1.x release, so they pick up our fixes without picking up breaking changes. When their engine resolves the dependency, it writes a `module-lock.json` file that records the exact commit it chose and a checksum of its contents. If they commit the lockfile, every later run uses exactly the same spells. Moving our tag won't change what they run, because the lockfile pins the commit rather than the tag—and if someone tampers with a cached copy, the checksum won't match and the engine will refuse to run.

Modules can also be signed. Engines follow *trust on first use*: the first time they see a signed module, they record the signer's key in the lockfile, and if a later version is signed by a different key (or suddenly isn't signed at all), they refuse to continue until you explicitly accept the change. Private repositories need no extra setup, because engines use your existing Git credentials.

> **Compatibility note**
>
> Modules are independent of WDL version: the files inside a module can use any WDL 1.x version, subject to the usual import rules. Only the symbolic import syntax itself requires `version 1.4`, so a module written entirely in earlier versions can't import dependencies of its own—it can only be a leaf in a dependency tree.

The new [Modules](/docs/start/language/modules/) page in the language guide walks through version selectors, multi-module repositories, and signing in more detail, and the [specification](https://github.com/openwdl/wdl/blob/wdl-1.4/modules/SPEC.md) explains the reasoning behind each design decision.

### New Import Forms

You may have noticed that our fellow wizard's import looked different from what you're used to. Until now, WDL had a single form of import, which placed tasks and workflows behind a namespace—`spellbook.cast`, in our case. Modules arrived with two new forms that bring names directly into scope instead:

```wdl
# Bring every task, workflow, struct, and enum into scope.
import * from spellbook

# Bring only the listed names into scope, optionally renaming them.
import { cast as cast_spell, Element } from spellbook
```

These forms work with ordinary quoted paths and URLs too, so you can start using them today without adopting modules at all. Names imported this way also become part of the importing document, which lets a module's entrypoint gather tasks from several files into one surface.

### Multiple Workflows in a Document

Before WDL v1.4, each document could contain at most one workflow. That forced closely related workflows into separate files for no real reason. As implemented in [#798](https://github.com/openwdl/wdl/pull/798), a document can now contain any number of workflows, and workflows in the same document can call each other by name.

Our fellow wizard's tower might reasonably offer both a single cast and a duel between two casters:

```wdl
version 1.4

import { cast, Element } from spellbook

workflow spellcaster {
  input {
    Element element
  }

  call cast { element }

  output {
    Float damage = cast.damage
  }
}

workflow duel {
  input {
    Element challenger
    Element defender
  }

  call spellcaster as challenger_turn { element = challenger }
  call spellcaster as defender_turn { element = defender }

  output {
    String winner = if challenger_turn.damage > defender_turn.damage
      then "challenger"
      else "defender"
  }
}
```

When a document contains more than one workflow, you tell the engine which one to run:

```bash
$ sprocket run duel.wdl --target duel challenger=Fire defender=Ice
# {
#   "duel.winner": "challenger"
# }
```

## Catching Mistakes Early

### Input and Output Validation

Let's give our casters some experience. A caster's level, between 1 and 20, scales the damage of every spell. But what happens when someone asks for a level 99 caster? Before WDL v1.4, you had two choices: trust the caller, or spend a task—often a container and a slot on a cluster—checking a few numbers. As [@patmagee](https://github.com/patmagee) described in [#657](https://github.com/openwdl/wdl/issues/657), neither is a great answer for something that should fail fast.

WDL v1.4 adds `validation` blocks to `input` and `output` sections in [#778](https://github.com/openwdl/wdl/pull/778). Each clause is a condition, followed by a message to show when the condition is false:

```wdl
version 1.4

enum Element[Int] {
  Fire = 10,
  Ice = 8,
  Lightning = 12
}

workflow spellcaster {
  input {
    Element element
    Int level = 1
    Int targets = 1

    validation {
      level >= 1 && level <= 20: "Caster level must be between 1 and 20, but it is ~{level}",
      targets >= 1: "A spell needs at least one target, but `targets` is ~{targets}",
    }
  }

  call cast { element, level }

  output {
    Float damage = cast.damage * targets
  }
}

task cast {
  input {
    Element element
    Int level
  }

  Int max_damage = value(element) * level

  command <<<
    echo "Casting ~{element} at level ~{level}!" >&2
    awk "BEGIN { printf \"%.2f\", rand() * ~{max_damage} }"
  >>>

  output {
    Float damage = read_float(stdout())

    validation {
      damage >= 0 && damage <= max_damage: "Damage ~{damage} is outside of [0, ~{max_damage}]",
    }
  }
}
```

Input validation runs as soon as the inputs have values, before anything else in the workflow starts. The engine checks every clause and reports every failure, so a user who got two inputs wrong hears about both at once:

```bash
$ sprocket run validation.wdl --target spellcaster element=Fire level=99 targets=0
# error: input validation failed for workflow `spellcaster`:
#   - Caster level must be between 1 and 20, but it is 99
#   - A spell needs at least one target, but `targets` is 0
```

Output validation runs after a task or workflow computes its outputs, but before any of them are passed along. Above, a `cast` that somehow produced an impossible amount of damage would fail at the task boundary instead of quietly corrupting everything downstream.

The two kinds of validation also differ in how they handle retries. Retrying with the same inputs can never fix a failed input validation, so it is never retried. A failed output validation happens after the command has run, though, so it's retried like any other task failure, up to `max_retries`. When a retry can't help, you can turn that off with the new `retry_on_validation_failure: false` requirement.

### Unwrapping Optionals with `!`

Let's step back to the `String` version of the spellcaster from the v1.3 post, before enums made the check unnecessary. It ended like this:

```wdl
call cast {
  # Now that we know they're defined, `select_first` won't fail.
  words = select_first([incantation]),
  strength = select_first([power])
}
```

`select_first([x])` is how WDL has always spelled "I know `x` is defined; give me the value." It works, but it reads like a workaround—because it is one. As requested by [@jdidion](https://github.com/jdidion) in [#551](https://github.com/openwdl/wdl/issues/551) (originally spelled `x?`), WDL v1.4 adds a postfix `!` operator in [#777](https://github.com/openwdl/wdl/pull/777) that does exactly that. `x!` turns a value of type `T?` into a `T`, and fails if the value is `None`:

```wdl
version 1.4

workflow spellcaster {
  input {
    String element  # "Fire", "Ice", or "Lightning"
  }

  if (element == "Fire") {
    String incantation = "fireball"
    Int power = 10
  } else if (element == "Ice") {
    String incantation = "frost nova"
    Int power = 8
  } else if (element == "Lightning") {
    String incantation = "lightning bolt"
    Int power = 12
  }

  call cast {
    # `!` unwraps each optional, failing loudly if the element
    # didn't match any of the branches above.
    words = incantation!,
    strength = power!
  }

  output {
    Float damage = cast.damage
  }
}

task cast {
  input {
    String words
    Int strength
  }

  command <<<
    echo "Casting '~{words}' with power ~{strength}!" >&2
    awk "BEGIN { printf \"%.2f\", rand() * ~{strength} }"
  >>>

  output {
    Float damage = read_float(stdout())
  }
}
```

And if someone passes an element that none of the branches handle, the error points right at the problem:

```bash
$ sprocket run unwrap.wdl --target spellcaster element=Water
# error: cannot unwrap a `None` value
#    ┌─ unwrap.wdl:22:13
#    │
# 22 │     words = incantation!,
#    │             ^^^^^^^^^^^ this evaluated to `None`
```

The `!` operator binds more tightly than any prefix or binary operator, so `-x!` means `-(x!)`, and it chains with member access, so `caster.familiar!.name` unwraps `familiar` before reading its `name`. One small gotcha: `!=` is always the inequality operator, so write `x! == y` with a space rather than `x!==y`.

## Language Ergonomics

### Reading Typed Tables

Our spellbook keeps growing, and at some point it makes more sense to keep the spells in a table than in WDL source:

```
incantation	power
fireball	10
frost nova	8
lightning bolt	12
```

You might expect to read that table straight into a `Spell` struct. Before WDL v1.4, you couldn't: `read_tsv` returns strings, and a `String` couldn't become the `Int` that `power` declares. WDL v1.4 makes `String` convert to `Int`, `Float`, and `Boolean` wherever one is expected in [#797](https://github.com/openwdl/wdl/pull/797), so now you can:

```wdl
version 1.4

struct Spell {
  String incantation
  Int power
}

workflow read_spellbook {
  input {
    File spells_tsv
  }

  output {
    # Each `power` is a `String` in the file, and it's converted to an
    # `Int` because that's the type `Spell` declares for it.
    Array[Spell] spells = read_tsv(spells_tsv, true)
  }
}
```

```bash
$ sprocket run tsv.wdl --target read_spellbook spells_tsv=spells.tsv
# {
#   "read_spellbook.spells": [
#     { "incantation": "fireball", "power": 10 },
#     { "incantation": "frost nova", "power": 8 },
#     { "incantation": "lightning bolt", "power": 12 }
#   ]
# }
```

The conversion ignores surrounding whitespace and accepts the same numeric forms as WDL literals, with an optional sign, and `true` or `false` in any case. A value that doesn't parse—say, a `power` of `eleventy`—is an error when the workflow runs, not when it's checked. WDL already makes that tradeoff when converting a `String` to a `File`, and we think it's the right call here, too:

```bash
$ sprocket run tsv.wdl --target read_spellbook spells_tsv=bad.tsv
# error: ... failed to coerce struct member `power`: cannot coerce
# type `String` to type `Int`: `eleventy` is not a valid integer
```

### Working with Directories

WDL v1.2 introduced the `Directory` type, but there wasn't much you could do with one inside WDL itself. For example, scattering over the files in a directory meant first running a task to call `find` and parse its output. People have been asking for something better since 2019 ([#319](https://github.com/openwdl/wdl/issues/319), [#474](https://github.com/openwdl/wdl/issues/474)).

Thanks to [@markjschreiber](https://github.com/markjschreiber), WDL v1.4 adds a `list` function in [#800](https://github.com/openwdl/wdl/pull/800). It returns a `Pair` of the files and subdirectories in a directory, optionally recursing and filtering by a glob. And, as requested by [@a-frantz](https://github.com/a-frantz) in [#692](https://github.com/openwdl/wdl/issues/692), an `exists` function in [#780](https://github.com/openwdl/wdl/pull/780) checks whether a path exists—handy for tools that only write some files some of the time. Wizards don't sequence many genomes, so let's switch to a more down-to-earth example:

```wdl
version 1.4

workflow qc_run {
  input {
    Directory run_dir
  }

  # Recursively list every `.fastq.gz` file, including symbolic links.
  Array[File] fastqs = list(run_dir, true, true, "*.fastq.gz").left

  scatter (fastq in fastqs) {
    call check_fastq { fastq }
  }

  output {
    Array[Array[String]] warnings = check_fastq.warnings
  }
}

task check_fastq {
  input {
    File fastq
  }

  command <<<
    # A stand-in for a real QC tool, which only writes
    # `warnings.txt` when it has something to say.
    if [ ! -s "~{fastq}" ]; then
      echo "~{basename(fastq)} is empty" > warnings.txt
    fi
  >>>

  output {
    Array[String] warnings = if exists("warnings.txt") then read_lines("warnings.txt") else []
  }
}
```

`list` sorts its results by path, so the scatter happens in the same order on every engine.

## Resilient Workflows

### Preemptible Compute

Cloud providers sell spare capacity at a steep discount, on the condition that they can take it back at any time. Cromwell users have long used a `preemptible` runtime attribute to take advantage of this, but it was never part of the specification. WDL v1.4 standardizes it in [#728](https://github.com/openwdl/wdl/pull/728) (and keeps it a hint in [#811](https://github.com/openwdl/wdl/pull/811)).

Here's the prime-counting task from the v1.3 post, updated to try preemptible instances first:

```wdl
version 1.4

task count_primes {
  input {
    Int max_number
  }

  command <<<
    awk 'BEGIN {
      count = 0
      for (n = 2; n <= ~{max_number}; n++) {
        is_prime = 1
        for (i = 2; i * i <= n; i++) {
          if (n % i == 0) { is_prime = 0; break }
        }
        if (is_prime) count++
      }
      print count
    }'
  >>>

  requirements {
    cpu: 2
    memory: "4 GB"
    max_retries: 2
  }

  hints {
    preemptible: 3
  }

  output {
    Int prime_count = read_int(stdout())
  }
}
```

The interesting part is how `preemptible` interacts with `max_retries`. A preemption isn't a failure of your command, so retries caused by preemption don't count against `max_retries`. An engine that honors this hint will tolerate up to three preemptions, then move the task to a regular instance—with both of its retries still available for real failures.

We deliberately made this a hint: local machines, HPC schedulers, and CI runners have no concept of preemption, so an engine that can't use preemptible capacity ignores it, and the same task runs everywhere.

## Stability

As with v1.3, this release also includes clarifications that make WDL's behavior more predictable across execution engines:

- **Workflow file paths**: A path in a workflow expression refers to the same file whether it's evaluated at the top level, inside a `scatter`, or on a different machine altogether ([#788](https://github.com/openwdl/wdl/pull/788)).

- **Output colocation**: If a task writes `sample.bam` and `sample.bam.bai` to the same directory, they stay together when the engine moves them to storage, so tools that expect an index next to its data keep working ([#796](https://github.com/openwdl/wdl/pull/796)).

- **`read_tsv` return types**: The one-argument form of `read_tsv` returns `Array[Array[String]]`, and the two- and three-argument forms return `Array[Object]`. Because the return type can't depend on a runtime value, `read_tsv(file, false)` is now an error—drop the second argument instead ([#787](https://github.com/openwdl/wdl/pull/787)).

- **Coercions**: A conversion between types is valid only if the specification allows it, and engines must reject anything else ([#809](https://github.com/openwdl/wdl/pull/809)).

These join a handful of smaller fixes, such as precisely defined numeric literals ([#791](https://github.com/openwdl/wdl/pull/791)) and the behavior of `%` with negative numbers ([#789](https://github.com/openwdl/wdl/pull/789)). Thanks to [@adamnovak](https://github.com/adamnovak), [@peterhuene](https://github.com/peterhuene), and everyone else who reported these issues.

> **Compatibility note**
>
> WDL v1.4 reserves the `from` and `validation` keywords. If a document uses either one as a name, rename it before changing its version to `1.4`. The [v1.4 upgrade guide](/docs/upgrading/v1-4/) covers this and everything else to check when upgrading.

## Looking Forward

That's the last planned minor release of WDL 1.x. Next, we turn our attention to [WDL 2.0](https://github.com/openwdl/wdl/blob/wdl-2.0/SPEC.md), where we can finally make the breaking changes that a minor release can't.

Modules also open a door that we're excited to walk through. With a standard way to version, lock, and sign WDL code, the community can start building shared libraries of well-tested tasks, instead of every lab maintaining its own copy of the same `samtools` wrapper. If you publish a module, we'd love to hear about it.

If you want to try these features today, every example in this post runs on Sprocket's main branch—you can learn how to install Sprocket at [sprocket.bio](https://sprocket.bio/installation.html). To check how other execution engines are progressing on v1.4, see the conformance status at the top of the [README](https://github.com/openwdl/wdl/blob/wdl-1.4/README.md). If you have ideas, run into issues, or just want to follow along with development, join the [OpenWDL Slack](https://openwdl.slack.com) or open an issue on the [specification repository](https://github.com/openwdl/wdl).
