---
slug: announcing-wdl-1-4-0
title: "Announcing WDL 1.4.0"
date: 2026-11-28T12:00:00-06:00
authors: [clay-mcleod]
genre: release
standfirst: "WDL 1.4 introduces modules for sharing versioned WDL code, adds input and output validation, and fills long-standing gaps in optionals, directories, and preemptible compute."
featured: true
version: 1.4.0
specUrl: "https://github.com/openwdl/wdl/blob/wdl-1.4/SPEC.md"
legacyPath: "/wdl/bioinformatics/workflows/announcing-wdl-1-4-0/"
---

When we announced [WDL 1.3](/blog/announcing-wdl-1-3-0/), we said there would be one more minor release before we turned our attention to WDL 2.0. That release is here: [WDL 1.4](https://github.com/openwdl/wdl/blob/wdl-1.4/SPEC.md).

WDL 1.3 was about quality of life. WDL 1.4 takes on something bigger: how WDL code is shared. The headline feature is a **module system** that lets you depend on another team's tasks by version, pin them with a lockfile, and verify who published them. It closes [#226](https://github.com/openwdl/wdl/issues/226), "Versioned import statements," which has been open since 2018.

Alongside modules, WDL 1.4 adds `validation` blocks for checking inputs and outputs, a postfix `!` operator for unwrapping optional values, a `list` function for walking directories, an `exists` function, controls for preemptible compute, and support for several workflows in one document. It also settles a set of ambiguities that caused engines to disagree.

As with every minor release, existing documents keep working. You opt in by changing `version 1.3` to `version 1.4`. A few new reserved keywords come with that change; see [Upgrading](#upgrading) at the end.

## Sharing code with modules

Today, reusing someone else's WDL usually means one of two things. You copy their file into your repository and maintain it by hand, or you import it by URL:

```wdl
import "https://raw.githubusercontent.com/someone/tasks/main/samtools.wdl"
```

Neither is great. Copies drift from upstream. A URL import has no version: if the file on `main` changes, your workflow changes with it, and there is no record of what you ran last week. There is also no way to tell whether the content was tampered with.

WDL 1.4 introduces **modules**, described in a new companion specification, [`modules/SPEC.md`](https://github.com/openwdl/wdl/blob/wdl-1.4/modules/SPEC.md) ([#765](https://github.com/openwdl/wdl/pull/765)). A module is a directory with a `module.json` manifest and one or more `.wdl` files. That's the whole idea.

### Publishing a module

Let's package the spells from the WDL 1.3 post so other wizards can use them. The module needs a manifest and, by convention, an `index.wdl` entrypoint:

```
spellbook/
  module.json
  index.wdl
```

```json
{
  "name": "spellbook",
  "license": "MIT",
  "description": "Common spells, packaged for reuse"
}
```

```wdl
version 1.4

enum Element {
  Fire,
  Ice,
  Lightning
}

task cast {
  input {
    Element element
    Int power
  }

  command <<<
    echo "Casting ~{element} with power ~{power}!" >&2
    awk "BEGIN { printf \"%.2f\", rand() * ~{power} }"
  >>>

  output {
    Float damage = read_float(stdout())
  }
}
```

To publish version 1.0.0, push the module to a Git repository and tag a commit `v1.0.0`. There is no registry, no upload step, and no account to create. A module's version *is* its Git tag, following the convention [Go modules](https://go.dev/doc/modules/managing-source) use. A repository can hold several modules in subdirectories, each versioned with a path-prefixed tag such as `csvkit/v1.2.0`.

The manifest can also record the upstream tools a module wraps, with their versions, licenses, and identifiers such as DOIs or [bio.tools](https://bio.tools) IDs. That metadata is there for provenance and license tracking.

### Using a module

A consumer declares the dependency in its own `module.json`. The key, `spellbook` here, is the name *you* choose for the dependency; it does not need to match anything upstream, which means there is no global namespace to squat on.

```json
{
  "name": "wizard-tower",
  "license": "MIT",
  "dependencies": {
    "spellbook": {
      "git": "https://git.example.com/wizards/spellbook",
      "version": "^1.0.0"
    }
  }
}
```

Then it imports the dependency with an unquoted, **symbolic** path:

```wdl
version 1.4

import { cast, Element } from spellbook

workflow spellcaster {
  input {
    Element element
    Int power = 10
  }

  call cast { element, power }

  output {
    Float damage = cast.damage
  }
}
```

`import spellbook` resolves to the module's entrypoint. `import spellbook/some/file` reaches any other file in the module by its path. Version requirements use familiar semver syntax: `^1.0.0` accepts any compatible 1.x release, `~1.2.0` accepts patch releases only, and `=1.2.0` pins one version. When semver isn't the right fit, a dependency can instead select a `tag`, a `branch`, or a `commit`, or point at a local directory with `path`.

### Reproducible and verifiable

When an engine resolves dependencies, it writes a `module-lock.json` file. The lockfile records the exact commit each dependency resolved to and a SHA-256 checksum of its content. Commit the lockfile, and every later run uses the same code. If a tag is moved or a cached copy is altered, the checksum no longer matches and the engine refuses to run.

Authors can also sign a module with an Ed25519 key, which produces a `module.sig` file. Engines use *trust on first use*: the first time they see a signed module, they record the signer's key in the lockfile. If a later version is signed by a different key, or suddenly isn't signed at all, the engine stops and asks you to confirm before going further. That protects you against the most common attack, a repository that is compromised after you started depending on it.

Private repositories need no extra setup. Engines must use your existing Git credentials, so if `git clone` works, module resolution works.

Modules are independent of WDL version. A module's files can be written in WDL 1.0 through 1.4, subject to the usual rule that a document can only import documents of the same major version and an equal or lower minor version. Only the symbolic import syntax itself requires `version 1.4`.

The new [Modules](/docs/start/language/modules/) page in the language guide walks through creating and consuming a module. The [module specification](https://github.com/openwdl/wdl/blob/wdl-1.4/modules/SPEC.md) covers dependency resolution, the lockfile format, the content-hashing algorithm, and signing in full, along with the reasoning behind each design decision.

## New ways to import

Modules came with two new forms of the `import` statement. They work with quoted file paths and URLs as well as symbolic module paths, so you can use them without adopting modules at all.

The existing form still puts tasks and workflows behind a namespace:

```wdl
import "spells.wdl"                  # call spells.cast
import "spells.wdl" as magic         # call magic.cast
```

The two new forms bring names directly into scope, with no namespace:

```wdl
import * from "spells.wdl"                       # every task, workflow, struct, and enum
import { cast, Element } from "spells.wdl"       # only the names you list
import { cast as cast_spell } from "spells.wdl"  # renamed locally
```

Names brought in with `import *` or `import { ... }` become part of the importing document, so anyone who imports *that* document sees them too. This is how a module's `index.wdl` curates its public surface: it can re-export tasks from several sibling files. If two imports bring in the same name for different things, it's an error, and you resolve it by renaming one of them with `as`.

To support these forms, `from` is now a reserved keyword in WDL 1.4 documents.

## Several workflows in one document

Until now, a WDL document could contain at most one workflow. That forced related entry points into separate files for no real reason. WDL 1.4 lifts the restriction ([#798](https://github.com/openwdl/wdl/pull/798)):

```wdl
version 1.4

workflow align {
  input {
    File fastq
  }

  call bwa_mem { fastq }

  output {
    File bam = bwa_mem.bam
  }
}

workflow align_and_call {
  input {
    File fastq
  }

  call align { fastq }
  call call_variants { bam = align.bam }

  output {
    File vcf = call_variants.vcf
  }
}
```

Workflows in the same document call each other by name, as `align_and_call` does here. When a document offers more than one workflow, you tell the engine which one to run; Sprocket, for example, uses `sprocket run main.wdl --target align_and_call`. Recursive workflow calls are still not allowed, so a workflow is still a directed acyclic graph.

## Input and output validation

Most production workflows have assumptions about their inputs: a count must be positive, a list must not be empty, a threshold must be between 0 and 1. Until now, checking those meant either trusting the caller or spending a task, and often a container and a scheduler slot, on a few comparisons. [@patmagee](https://github.com/patmagee) described the problem in [#657](https://github.com/openwdl/wdl/issues/657), and WDL 1.4 adopts that proposal nearly as written ([#778](https://github.com/openwdl/wdl/pull/778)).

An `input` or `output` section can now end with a `validation` block. Each clause is a condition, a colon, and a message:

```wdl
version 1.4

workflow qc {
  input {
    Array[File] fastqs
    Int min_reads = 1000
    Float max_error_rate = 0.01

    validation {
      length(fastqs) > 0: "At least one FASTQ file is required",
      min_reads > 0: "min_reads must be positive, but it is ~{min_reads}",
      max_error_rate > 0 && max_error_rate < 1: "max_error_rate must be between 0 and 1, but it is ~{max_error_rate}",
    }
  }

  scatter (fastq in fastqs) {
    call count_reads { fastq, min_reads }
  }

  output {
    Array[Int] reads = count_reads.reads
  }
}

task count_reads {
  input {
    File fastq
    Int min_reads
  }

  command <<<
    echo $(( $(wc -l < "~{fastq}") / 4 ))
  >>>

  output {
    Int reads = read_int(stdout())

    validation {
      reads >= min_reads: "Expected at least ~{min_reads} reads in ~{basename(fastq)}, but found ~{reads}",
    }
  }
}
```

**Input validation** runs as soon as its inputs have values and before anything else in the task or workflow starts. The engine checks every clause and reports every failure, so a user who got three inputs wrong hears about all three at once. A failed input validation is not retried, because running the same inputs again won't change the answer. To keep the workflow graph acyclic, input validation can only refer to declarations in its own `input` section.

**Output validation** runs after all outputs are computed and before any of them are passed on. If a clause fails, the task or workflow fails and its outputs are never exposed. Above, a sample with too few reads fails at the task boundary instead of producing a misleading result downstream.

Because a task's output validation runs after its command, a failure there is retried like any other task failure, up to `max_retries`. When a retry can't help, for example because the output depends only on the inputs, turn it off with the new `retry_on_validation_failure` requirement:

```wdl
requirements {
  max_retries: 3
  retry_on_validation_failure: false
}
```

`validation` is a reserved keyword in WDL 1.4 documents.

## Unwrapping optionals with `!`

The 1.3 post ended its `else if` example with this:

```wdl
call cast {
  words = select_first([incantation]),
  strength = select_first([power])
}
```

`select_first([x])` is the standard way to say "I know `x` is defined; give me the value." It works, but it reads like a workaround. [@jdidion](https://github.com/jdidion) proposed a dedicated operator in [#551](https://github.com/openwdl/wdl/issues/551), and WDL 1.4 adds one ([#777](https://github.com/openwdl/wdl/pull/777)). The postfix `!` turns a `T?` into a `T`, and raises an error if the value is `None`:

```wdl
call cast {
  words = incantation!,
  strength = power!
}
```

`x!` means exactly the same as `select_first([x])`. It binds tighter than any other operator and chains with member access and indexing, so `sample.metrics!.coverage` unwraps `metrics` before reading `coverage`. Because `!=` is always the inequality operator, put a space before any operator that starts with `=`: write `x! == y`, not `x!==y`.

## Working with directories

WDL 1.2 introduced the `Directory` type, but you couldn't do much with one inside WDL itself. Getting a list of the files in a directory meant running a task to call `find` or `ls`. People have asked for a better way since 2019 ([#319](https://github.com/openwdl/wdl/issues/319), [#474](https://github.com/openwdl/wdl/issues/474)).

### The `list` function

The new `list` function returns a directory's contents as a `Pair`, files on the left and subdirectories on the right ([#800](https://github.com/openwdl/wdl/pull/800)). Thanks to [@markjschreiber](https://github.com/markjschreiber) for driving this one. Optional arguments turn on recursive traversal, control whether symbolic links are included, and filter files by a glob on their basename:

```wdl
version 1.4

workflow fastqc_all {
  input {
    Directory run_dir
  }

  # Recursive, include symlinks, only `.fastq.gz` files.
  Array[File] fastqs = list(run_dir, true, true, "*.fastq.gz").left

  scatter (fastq in fastqs) {
    call fastqc { fastq }
  }

  output {
    Array[File] reports = fastqc.report
  }
}
```

Results are sorted by path, so the scatter order is the same on every engine.

### The `exists` function

The other half of the problem was checking for a path that might not be there. [@a-frantz](https://github.com/a-frantz) asked for this in [#692](https://github.com/openwdl/wdl/issues/692). The new `exists` function returns `true` if a path refers to an existing file or directory, and `false` if it doesn't ([#780](https://github.com/openwdl/wdl/pull/780)). It's most useful in task outputs, for tools that only write some files under some conditions:

```wdl
output {
  Array[String] warnings = if exists("warnings.txt") then read_lines("warnings.txt") else []
}
```

`exists` returns `false` only when the path is absent. If the path exists but can't be read, for example because of a permission problem, it raises an error rather than hiding the problem.

## Preemptible compute

Cloud providers sell spare capacity at a large discount, on the condition that they can reclaim it at any time. Cromwell users have long used a `preemptible` runtime attribute for this, and Sprocket supports it too, but it was never part of the specification. WDL 1.4 standardizes it as a hint ([#728](https://github.com/openwdl/wdl/pull/728), [#811](https://github.com/openwdl/wdl/pull/811)).

The `preemptible` hint suggests how many preemptions to tolerate before falling back to a regular instance:

```wdl
hints {
  preemptible: 3
}
```

The important detail is how this interacts with `max_retries`. A preemption is not a failure of your command, so retries caused by preemption don't count against `max_retries`. With the hint above and `max_retries: 2`, an engine that honors the hint may try three preemptible instances, then move to a regular instance with both retries still available.

Preemption is deliberately a hint and not a requirement. Local machines, HPC schedulers, and CI runners have no concept of preemption, and even cloud APIs such as GA4GH TES treat it as advisory. An engine that can't use preemptible capacity ignores the hint, so the same task runs everywhere.

At runtime, `task.preemptible` exposes the hint's value, and `task.retry_on_validation_failure` and `task.previous.retry_on_validation_failure` expose the new validation retry setting for the current and previous attempts ([#808](https://github.com/openwdl/wdl/pull/808)), so retry logic can take them into account.

## Converting strings to numbers and booleans

WDL 1.4 makes `String` coerce to `Int`, `Float`, and `Boolean` everywhere ([#797](https://github.com/openwdl/wdl/pull/797)). The conversion ignores surrounding whitespace, accepts the same forms as the corresponding literals, and fails at runtime if the string isn't a valid value.

The case that motivated this is tabular data. `read_tsv` returns strings, so before this change, reading a TSV into a struct with typed fields didn't work. Now it does:

```wdl
version 1.4

struct Sample {
  String name
  Int read_count
  Float gc_content
  Boolean paired
}

task load_samples {
  input {
    File samples_tsv
  }

  command <<<
    cat "~{samples_tsv}"
  >>>

  output {
    # The header row supplies the field names, and each value
    # is converted to the type its struct member declares.
    Array[Sample] samples = read_tsv(stdout(), true)
  }
}
```

The tradeoff is that a malformed value is caught when it is converted, not by static analysis. WDL already accepts that for `String` to `File` conversions, and we think it's the right call here too.

## Clarifications

Like WDL 1.3, this release resolves places where the specification was unclear and engines behaved differently. Several of these clarifications have also been applied to the earlier specification versions they affect.

- **Workflow file paths have one context** ([#788](https://github.com/openwdl/wdl/pull/788)). Every workflow run has a single logical file system. A path in a workflow expression means the same file whether the engine evaluates it at the top level, inside a `scatter`, or on a different machine. An engine must provide access to that file or fail; it must not quietly read whatever happens to be at that path locally.
- **Task outputs stay together** ([#796](https://github.com/openwdl/wdl/pull/796)). If a task writes `sample.bam` and `sample.bam.bai` to the same directory, they must stay in the same directory when the engine moves them to storage. Tools that expect an index next to its data file now behave predictably.
- **`read_tsv` has static return types** ([#787](https://github.com/openwdl/wdl/pull/787)). The one-argument form returns `Array[Array[String]]`, and the two- and three-argument forms return `Array[Object]`. Because the return type can no longer depend on a runtime value, `read_tsv(file, false)` is now an error; drop the second argument instead.
- **Unlisted coercions are errors** ([#809](https://github.com/openwdl/wdl/pull/809)). A coercion is valid only if the specification allows it. Engines must reject anything else, during static analysis where possible.
- **Numeric literals are defined precisely** ([#791](https://github.com/openwdl/wdl/pull/791)). The specification now lists the accepted forms, including `0x`, `0o`, and `0b` prefixes, and rules out a legacy octal form such as `0755`.
- **Smaller fixes:** `%` truncates toward zero and fails on a zero divisor ([#789](https://github.com/openwdl/wdl/pull/789)); `basename` and `size` have explicit `String` overloads ([#790](https://github.com/openwdl/wdl/pull/790)); inputs with defaults keep their declared types when omitted ([#792](https://github.com/openwdl/wdl/pull/792)); reserved keywords can be used as `Object` member names ([#793](https://github.com/openwdl/wdl/pull/793)); and `env` and `after` are listed as reserved keywords ([#764](https://github.com/openwdl/wdl/pull/764), [#766](https://github.com/openwdl/wdl/pull/766)).

Thanks to [@adamnovak](https://github.com/adamnovak), [@peterhuene](https://github.com/peterhuene), and everyone else who reported these problems and fixed the specification's examples.

## Upgrading

WDL 1.4 does not change the meaning of existing documents. A WDL 1.4 document can import 1.0 through 1.3 documents, so you can upgrade one file at a time. The [v1.4 upgrade guide](/docs/upgrading/v1-4/) walks through every change. When you change a document's version to `1.4`, check for these first:

- `from` and `validation` are now reserved keywords. Rename any declaration, task, or workflow with either name.
- `read_tsv(file, false)` is an error. Use `read_tsv(file)`.
- A coercion your engine used to accept but the specification doesn't list may now be rejected.

## Try it

WDL 1.4 is new, and engines are still catching up. The conformance badges at the top of the [specification README](https://github.com/openwdl/wdl/blob/wdl-1.4/README.md) show how each engine is doing against the 1.4 test suite. Sprocket is furthest along: it already supports multiple workflows per document, the new import forms, and modules through the experimental `sprocket dev module` commands, with the remaining features landing on its main branch now. You can find installation instructions at [sprocket.bio](https://sprocket.bio/installation.html).

The full list of changes is in the [changelog](https://github.com/openwdl/wdl/blob/wdl-1.4/CHANGELOG.md).

## Looking forward

That's the last planned minor release of WDL 1.x. Next, we turn to [WDL 2.0](https://github.com/openwdl/wdl/blob/wdl-2.0/SPEC.md), where we can make the breaking changes that a minor version can't, including removing features already marked as deprecated.

Modules also open a door we're excited about. With a standard way to version, lock, and sign WDL code, the community can start building shared libraries of well-tested tasks instead of every lab maintaining its own copy of the same samtools wrapper. If you publish a module, tell us about it.

If you have ideas, run into problems, or want to follow along, join the [OpenWDL Slack](https://openwdl.slack.com) or open an issue on the [specification repository](https://github.com/openwdl/wdl).
