---
slug: announcing-wdl-1-4-0
title: "Announcing WDL 1.4.0"
date: 2026-12-09T12:00:00-06:00
authors: [clay-mcleod]
genre: release
standfirst: "WDL 1.4 adds versioned modules, input and output validation, an unwrap operator, directory functions, and standardized preemptible compute."
featured: true
version: 1.4.0
specUrl: "https://github.com/openwdl/wdl/blob/wdl-1.4/SPEC.md"
legacyPath: "/wdl/bioinformatics/workflows/announcing-wdl-1-4-0/"
---

[WDL v1.4](https://github.com/openwdl/wdl/blob/wdl-1.4/SPEC.md) is out today, following [WDL v1.3](/blog/announcing-wdl-1-3-0/) earlier this year 🎉.

This release delivers a **module system** for sharing WDL code—closing [#226](https://github.com/openwdl/wdl/issues/226), a request open since 2018. You can now depend on another project's tasks by version, lock the exact code you ran, and verify who published it.

WDL v1.4 also adds two new `import` forms, multiple workflows per document, `validation` blocks for inputs and outputs, the postfix `!` unwrap operator, typed table parsing, `list` and `exists` for directories and paths, the `preemptible` hint, and tighter rules across engines. Documents that declare an earlier `version` continue to work unchanged.

## Sharing Code

### Modules

In the v1.3 announcement, we built a small spell-casting workflow around an `Element` enum and a `cast` task. Suppose another wizard wants to reuse those spells. Before WDL v1.4, they had two poor choices: copy the file into their repository and watch it drift, or import a raw URL:

```wdl
import "https://raw.githubusercontent.com/wizards/spellbook/main/spells.wdl"
```

URL imports carry no version. When `main` changes, downstream workflows change with it. Nothing records which revision ran last week, and nothing warns you if the file changed unexpectedly.

WDL v1.4 solves this with **modules**, specified in [`modules/SPEC.md`](https://github.com/openwdl/wdl/blob/wdl-1.4/modules/SPEC.md) and added in [#765](https://github.com/openwdl/wdl/pull/765). A module is a directory containing a `module.json` manifest and one or more WDL files:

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

`index.wdl` is the module's *entrypoint*—the file consumers reach when they import the module by name. Here is a trimmed version of the v1.3 spells, where each element's value sets its spell power:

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

To release version 1.0.0, push the repository to Git and tag the commit `v1.0.0`. There is no central registry, upload step, or account. Like [Go modules](https://go.dev/doc/modules/managing-source), a module's version is its Git tag.

A consumer declares the dependency in their own `module.json`. The key (`spellbook`) is local to their project and does not need to match the module's own `name`, so there is no global namespace to fight over:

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

They then import it with an unquoted *symbolic* path:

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

The `^1.0.0` constraint accepts compatible 1.x updates without pulling in breaking changes. When an engine resolves dependencies, it writes a `module-lock.json` lockfile recording the exact commit and a SHA-256 content checksum for each Git dependency. Commit that lockfile, and later runs fetch the same commit even if the tag moves later. If a cached copy or remote commit does not match the recorded checksum, the engine refuses to run.

Authors can also sign modules. Engines enforce *trust on first use*: the first time an engine resolves a signed module, it stores the signer's public key in the lockfile. If a later version uses a different key or drops its signature, the engine stops until you confirm the change. Private repositories work through your existing Git credentials with no extra configuration.

> **Compatibility note**
>
> Files inside a module can declare any WDL 1.x version, subject to normal import rules. Only symbolic imports require `version 1.4`, so a module written in earlier WDL versions cannot import module dependencies of its own; it can act only as a leaf in a dependency tree.

See the [Modules](/docs/start/language/modules/) guide for version selectors, multi-module repositories, and signing, or read the [module specification](https://github.com/openwdl/wdl/blob/wdl-1.4/modules/SPEC.md) for the full design.

### New Import Forms

Traditional WDL imports put tasks and workflows behind a namespace (`spellbook.cast`). Alongside modules, WDL v1.4 adds two forms that bring names straight into scope:

```wdl
# Bring every task, workflow, struct, and enum into scope.
import * from spellbook

# Bring only the listed names into scope, optionally renaming them.
import { cast as cast_spell, Element } from spellbook
```

Both forms also work with quoted local paths and URLs, so you can adopt them without using modules. Names imported this way become part of the importing document's public surface, letting a module entrypoint re-export tasks from several internal files.

### Multiple Workflows in a Document

Previously, a WDL document could hold only one workflow, forcing related workflows into separate files. In WDL v1.4 ([#798](https://github.com/openwdl/wdl/pull/798)), a document can define any number of workflows, and workflows in the same file can call one another by name.

Here, one file defines both a single cast and a duel between two casters:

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

When a file has more than one workflow, tell your engine which target to run:

```bash
$ sprocket run duel.wdl --target duel challenger=Fire defender=Ice
# {
#   "duel.winner": "challenger"
# }
```

## Catching Mistakes Early

### Input and Output Validation

Suppose each caster has a `level` from 1 to 20 that scales spell damage. What if someone passes `level=99`? Before WDL v1.4, you either trusted the caller or burned a container and compute slot on a task just to check a few numbers. As [@patmagee](https://github.com/patmagee) argued in [#657](https://github.com/openwdl/wdl/issues/657), bad inputs should fail before any work runs.

WDL v1.4 adds `validation` blocks to `input` and `output` sections ([#778](https://github.com/openwdl/wdl/pull/778)). Each clause pairs a `Boolean` condition with the error message to display when it fails:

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

Input validation runs as soon as inputs resolve, before the task command or workflow body starts. The engine evaluates every clause and reports all failures together:

```bash
$ sprocket run validation.wdl --target spellcaster element=Fire level=99 targets=0
# error: input validation failed for workflow `spellcaster`:
#   - Caster level must be between 1 and 20, but it is 99
#   - A spell needs at least one target, but `targets` is 0
```

Output validation runs after outputs are computed and before they reach downstream steps. If `cast` produces out-of-range damage, execution stops right at the task boundary.

Retries behave differently for the two blocks. Input validation never retries because the same inputs will fail again. Output validation runs after the command executes, so task output validation failures retry up to `max_retries` like any other failure. Set `retry_on_validation_failure: false` in `requirements` when retrying cannot fix the problem.

### Unwrapping Optionals with `!`

In the v1.3 post, the `String`-based spellcaster had to unwrap optional values with `select_first`:

```wdl
call cast {
  # Now that we know they're defined, `select_first` won't fail.
  words = select_first([incantation]),
  strength = select_first([power])
}
```

Wrapping a single value in a one-element array to call `select_first([x])` always read like a workaround. Following [@jdidion](https://github.com/jdidion)'s request in [#551](https://github.com/openwdl/wdl/issues/551), WDL v1.4 adds the postfix `!` operator ([#777](https://github.com/openwdl/wdl/pull/777)). `x!` converts `T?` to `T` and raises an error if `x` is `None`:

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

If a caller supplies an unhandled element, the error points straight to the failed unwrap:

```bash
$ sprocket run unwrap.wdl --target spellcaster element=Water
# error: cannot unwrap a `None` value
#    ┌─ unwrap.wdl:22:13
#    │
# 22 │     words = incantation!,
#    │             ^^^^^^^^^^^ this evaluated to `None`
```

`!` binds tighter than prefix and binary operators (`-x!` means `-(x!)`) and chains with member access (`caster.familiar!.name` unwraps `familiar` before reading `name`). Put a space before `=`: `!=` is always inequality, so write `x! == y`, not `x!==y`.

## Language Ergonomics

### Reading Typed Tables

Once a spellbook outgrows inline WDL, you move it to a TSV file:

```
incantation	power
fireball	10
frost nova	8
lightning bolt	12
```

Before WDL v1.4, you could not read that file directly into a `Spell` struct because `read_tsv` returns `String` values and `String` did not coerce to `Int`. In WDL v1.4 ([#797](https://github.com/openwdl/wdl/pull/797)), `String` coerces to `Int`, `Float`, and `Boolean` wherever those types are expected:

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

Coercion strips surrounding whitespace, accepts standard WDL numeric literals with an optional sign, and parses `true` or `false` case-insensitively. An unparseable value—such as `eleventy` for `power`—fails at runtime, matching how WDL already coerces `String` to `File`:

```bash
$ sprocket run tsv.wdl --target read_spellbook spells_tsv=bad.tsv
# error: ... failed to coerce struct member `power`: cannot coerce
# type `String` to type `Int`: `eleventy` is not a valid integer
```

### Working with Directories

WDL v1.2 added `Directory`, yet scattering over a directory's files still required a helper task running `find`. Users have asked for native directory inspection since 2019 ([#319](https://github.com/openwdl/wdl/issues/319), [#474](https://github.com/openwdl/wdl/issues/474)).

Thanks to [@markjschreiber](https://github.com/markjschreiber), WDL v1.4 adds `list` ([#800](https://github.com/openwdl/wdl/pull/800)), which returns a `Pair` of files and subdirectories with optional recursion, symlink control, and glob filtering. Following [@a-frantz](https://github.com/a-frantz)'s request in [#692](https://github.com/openwdl/wdl/issues/692), WDL v1.4 also adds `exists` ([#780](https://github.com/openwdl/wdl/pull/780)) to test whether a path exists—useful for commands that write optional diagnostic files.

Here are both functions together on a directory of CSV exports:

```wdl
version 1.4

workflow check_exports {
  input {
    Directory data_dir
  }

  # Recursively list every `.csv` file, including symbolic links.
  Array[File] csvs = list(data_dir, true, true, "*.csv").left

  scatter (csv in csvs) {
    call check_csv { csv }
  }

  output {
    Array[Array[String]] warnings = check_csv.warnings
  }
}

task check_csv {
  input {
    File csv
  }

  command <<<
    # A stand-in for a real data-quality check, which only
    # writes `warnings.txt` when it has something to say.
    if [ "$(wc -l < "~{csv}")" -lt 2 ]; then
      echo "~{basename(csv)} has no data rows" > warnings.txt
    fi
  >>>

  output {
    Array[String] warnings = if exists("warnings.txt") then read_lines("warnings.txt") else []
  }
}
```

`list` sorts entries by relative path, so every engine scatters in the same order.

## Resilient Workflows

### Preemptible Compute

Cloud providers discount spare capacity on the condition that they can reclaim it mid-run. Cromwell users have long relied on a `preemptible` runtime attribute, and WDL v1.4 now standardizes it as a hint ([#728](https://github.com/openwdl/wdl/pull/728), [#811](https://github.com/openwdl/wdl/pull/811)).

Here is the prime-counting task from the v1.3 post, configured to try preemptible instances first:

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

Preemptions do not count against `max_retries` because losing a spot machine is not a task failure. An engine that honors this hint tolerates up to three preemptions before switching to a regular instance, leaving both retries for real errors. Making `preemptible` a hint keeps tasks portable: local runners, HPC schedulers, and CI environments ignore it and run the task as usual.

## Stability

Several clarifications align engine behavior on subtle edge cases:

- **Workflow file paths**: A path in a workflow expression resolves to the same file everywhere—at top level, inside a `scatter`, or across hosts ([#788](https://github.com/openwdl/wdl/pull/788)).

- **Output colocation**: Task `File` outputs that share a parent directory stay together when moved to storage, so companion files like `regions.shp`, `regions.shx`, and `regions.dbf` remain side by side ([#796](https://github.com/openwdl/wdl/pull/796)).

- **`read_tsv` return types**: `read_tsv(file)` returns `Array[Array[String]]`, while the two- and three-argument forms return `Array[Object]`. Because return types cannot depend on runtime values, `read_tsv(file, false)` is now an error; omit the second argument instead ([#787](https://github.com/openwdl/wdl/pull/787)).

- **Strict coercions**: Engines must reject any type conversion not listed in the specification, catching it statically when possible ([#809](https://github.com/openwdl/wdl/pull/809)).

This release also defines exact numeric literal forms ([#791](https://github.com/openwdl/wdl/pull/791)) and specifies how `%` behaves with negative numbers ([#789](https://github.com/openwdl/wdl/pull/789)). Thanks to [@adamnovak](https://github.com/adamnovak), [@peterhuene](https://github.com/peterhuene), and everyone who reported these issues.

> **Compatibility note**
>
> Documents using an earlier `version` continue to work unchanged. Before bumping a document to `version 1.4`, rename any declarations or definitions named `from` or `validation`, replace `read_tsv(file, false)` with `read_tsv(file)`, and check for unlisted coercions or legacy octal literals. See the [v1.4 upgrade guide](/docs/upgrading/v1-4/) for the full checklist.

## Looking Forward

Modules give the WDL community a standard way to version, lock, and sign reusable tasks, replacing ad-hoc copies shared across repositories. If you publish a module, tell us about it.

To try WDL 1.4 today, [Sprocket v0.35.0](https://github.com/stjude-rust-labs/sprocket/releases/tag/v0.35.0) enables WDL 1.4 by default; installation instructions are at [sprocket.bio](https://sprocket.bio/installation.html). Track conformance across engines in the [WDL 1.4 README](https://github.com/openwdl/wdl/blob/wdl-1.4/README.md). To share feedback or follow development, join the [OpenWDL Slack](https://openwdl.slack.com) or open an issue on the [specification repository](https://github.com/openwdl/wdl).
