---
title: "Modules"
description: "Package, version, and share WDL code with module.json, symbolic imports, and lockfiles."
slug: /docs/start/language/modules/
section: learn
group: "Language guide"
order: 65
kind: guide
legacy: []
---

# Modules

**Requires WDL v1.4.**

A **module** ([spec link][spec-modules]) is a directory of WDL files with a
`module.json` manifest at its root. Modules let you depend on another project's tasks
and workflows by version, pin exact commits, and verify who published them. They are
defined in the [WDL module specification][spec-modules].

Key concepts:

* A module's version is a Git tag. Tagging a commit publishes a release; there is no
  registry or upload step.
* Declare dependencies in `module.json` and import them with unquoted symbolic paths
  such as `import csvkit`.
* `module-lock.json` pins each Git dependency to an exact commit and SHA-256 content
  checksum so later runs use the same code.
* Symbolic imports require `version 1.4`, while files inside a module can use any
  `1.x` version.

### Layout

A module needs a `module.json` manifest and at least one `.wdl` file. By default,
`import <name>` resolves to `index.wdl`, the module's **entrypoint**.

```
csvkit/
  module.json
  index.wdl
  stats/
    summary.wdl
```

Only the module root contains `module.json`; subdirectories hold additional WDL files.
A repository can host one module at its root or several modules in separate
subdirectories.

### The manifest

`module.json` describes the module and declares its dependencies. Only `name` and
`license` are required.

```json
{
  "name": "csvkit",
  "license": "MIT",
  "description": "Reusable tasks for cleaning and summarizing CSV files",
  "tools": [
    {
      "name": "awk",
      "version": "5.3.0",
      "license": "GPL-3.0-or-later"
    }
  ],
  "dependencies": {}
}
```

* `name`: display name for tooling; it does not affect dependency resolution.
* `license`: an [SPDX license expression](https://spdx.org/licenses/), such as `"MIT"`
  or `"MIT OR Apache-2.0"`.
* `tools`: upstream software the module wraps, for provenance and license tracking.
  Entries can include external identifiers (such as DOIs or bio.tools IDs) in an `ids`
  array.
* `entrypoint` (optional): overrides the default `index.wdl`.
* `exclude` (optional): gitignore-style patterns for files omitted from module
  validation, hashing, signing, and imports, such as local test harnesses.

`module.json` has no `version` field because versions come from Git tags.

### Publishing a version

For a module at the root of a repository, tag a commit `v1.2.0` and push the tag. In a
multi-module repository, prefix the tag with the module's subdirectory path, such as
`csvkit/v1.2.0`.

Consumers resolve versions with [semantic versioning](https://semver.org). Bump the
major version whenever a change breaks callers—such as removing an output, changing
behavior, or adding a required input. Prefer optional inputs with defaults when
extending existing tasks.

### Declaring dependencies

Add dependencies under `dependencies` in your `module.json`. Each key is the local
name you use in your own imports; it does not have to match the dependency's `name`
field.

```json
{
  "name": "data-pipeline",
  "license": "MIT",
  "dependencies": {
    "csvkit": {
      "git": "https://git.example.com/org/csvkit",
      "version": "^1.2.0"
    },
    "cleaning": {
      "git": "https://git.example.com/org/tasks",
      "version": "~2.1.0",
      "path": "cleaning"
    },
    "local_utils": {
      "path": "../utils"
    }
  }
}
```

Every Git dependency selects a revision in one of four ways:

* `version`: a semver requirement. `^1.2.0` matches compatible releases
  (`>=1.2.0, <2.0.0`), `~1.2.0` matches patch releases (`>=1.2.0, <1.3.0`), and
  `=1.2.0` matches one exact version. Explicit ranges like `">=1.0.0, <2.0.0"` also
  work. Resolution picks the highest matching tag.
* `tag`: an exact Git tag, such as a pre-release.
* `branch`: the tip of a branch.
* `commit`: a specific commit SHA.

Add `path` to a Git dependency to select a module in a subdirectory. A dependency with
only `path` points to a local directory on disk.

### Importing a module

Import a declared dependency using its unquoted name. All three [import
forms][imports] accept symbolic paths.

```wdl
version 1.4

# Access entrypoint tasks and workflows under a namespace (`csvkit.sort`).
import csvkit

# Bring every name from the entrypoint directly into scope.
import * from csvkit

# Bring only the listed names into scope.
import { sort, join } from csvkit

# Import another file inside the module by path.
import csvkit/stats/summary
```

A bare module name resolves to the module's entrypoint. A path with `/` resolves to
that file inside the module with `.wdl` appended. Each segment must be a valid WDL
identifier; underscores match hyphens in file or directory names, so `clean_rows`
matches `clean-rows.wdl`.

Symbolic imports resolve only against dependencies in `module.json`. Inside a module,
import the module's own files with ordinary quoted paths.

### Curating the entrypoint

Whatever is in scope in the entrypoint becomes the surface exposed by `import csvkit`.
An entrypoint can define tasks and workflows directly or re-export them from other
files with the scope-merging import forms:

```wdl
version 1.4

import * from "ops/sort.wdl"
import * from "ops/join.wdl"
import { summarize } from "stats/summary.wdl"

# ... any tasks, workflows, or structs defined here ...
```

Tasks and workflows imported behind a namespace (`import "ops/sort.wdl"`) stay private
to the entrypoint. Structs and enums always enter scope, so they are always part of
the entrypoint's surface.

The entrypoint sets what a plain `import csvkit` exposes; consumers can still import
any non-excluded file in the module by path.

### The lockfile

When an engine resolves dependencies, it writes `module-lock.json` beside
`module.json`. The lockfile records the dependency tree, the exact commit resolved for
each Git dependency, and a SHA-256 checksum of its contents. Commit it to version
control for reproducible runs.

Because Git dependencies are pinned by commit rather than tag, moving a tag later does
not change what a locked project runs. Before executing a workflow, the engine
verifies each Git dependency against its recorded checksum; if a cached copy or
fetched commit disagrees with the lockfile, the engine refuses to run. Local `path`
dependencies are read directly from disk without a checksum. When `module.json` and
`module-lock.json` disagree, the engine either updates the lockfile or reports an
error.

Applications that need reproducible runs should commit `module-lock.json`. Shared
libraries meant to be consumed by other modules may omit it so consumers resolve
versions together.

### Signing

Authors can sign a module with an Ed25519 key, writing `module.sig` at the module
root. Engines verify signatures using *trust on first use*: the first time an engine
resolves a signed module, it saves the signer's public key in `module-lock.json`. If a
later version uses a different key or drops its signature, the engine stops and asks
you to confirm before continuing.

When rotating a signing key, publish the new public key somewhere users already
trust—such as your README or release notes—so they can verify the change.

### Private repositories

Engines fetch Git dependencies with your existing Git configuration. If `git clone`
works on your machine—via SSH keys, access tokens, or a credential helper—module
resolution works the same way.

### Engine support

Each engine provides its own commands for initializing modules, adding dependencies,
locking versions, and signing; the specification does not dictate CLI command names.
For example, Sprocket offers experimental support under `sprocket dev module`. Check
your engine's documentation for available commands.

[imports]: /docs/start/language/imports/
[spec-modules]: https://github.com/openwdl/wdl/blob/wdl-1.4/modules/SPEC.md
