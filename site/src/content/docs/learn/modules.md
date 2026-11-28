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
and workflows by version, pin the exact code you ran, and verify who published it.
They are defined in a companion to the language specification, the [WDL module
specification][spec-modules].

The most important bits to understand are:

* A module's version is a Git tag. Publishing a version means tagging a commit; there
  is no registry and no upload step.
* You declare dependencies in your own `module.json` and import them with unquoted,
  symbolic paths such as `import samtools`.
* A `module-lock.json` lockfile records the exact commit and a content checksum for
  every dependency, so later runs use the same code.
* Symbolic imports require `version 1.4`, but a module's files can use any `1.x`
  version.

### Layout

A module needs only a manifest and one or more `.wdl` files. By convention, the file a
consumer reaches with a plain `import <name>` is `index.wdl`, called the module's
**entrypoint**.

```
spellbook/
  module.json
  index.wdl
  utils/
    format.wdl
```

Subdirectories are ordinary folders; only the module root contains a `module.json`. A
repository can hold a single module at its root, or several modules in separate
subdirectories.

### The manifest

The `module.json` manifest describes the module and lists its dependencies. Only `name`
and `license` are required.

```json
{
  "name": "spellbook",
  "license": "MIT",
  "description": "Common spells, packaged for reuse",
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

* `name` is a display name for tooling. It plays no part in dependency resolution.
* `license` is an [SPDX license expression](https://spdx.org/licenses/), such as
  `"MIT"` or `"MIT OR Apache-2.0"`.
* `tools` records the upstream software the module wraps, for provenance and license
  tracking. Entries can carry identifiers such as DOIs or bio.tools IDs in an `ids`
  array.
* `entrypoint` (optional) overrides the default `index.wdl`.
* `exclude` (optional) lists gitignore-style patterns for files that are not part of
  the module, such as local test harnesses.

The manifest has no `version` field. A module's versions come from its Git tags.

### Publishing a version

To publish version 1.2.0 of a module at the root of a repository, tag a commit
`v1.2.0` and push the tag. In a repository with several modules, prefix the tag with
the module's path, such as `csvkit/v1.2.0` for a module in the `csvkit/` directory.

Because consumers resolve versions with [semantic versioning](https://semver.org), the
version number is a promise. Tag a new major version when you change a task's inputs,
outputs, or behavior in a way that breaks existing callers. Adding a required input is
a breaking change; adding an optional input with a default is not, so prefer optional
inputs where a sensible default exists.

### Declaring dependencies

To depend on a module, add it to the `dependencies` object in your own `module.json`.
The key is the name *you* use for the dependency in your imports. It does not need to
match the dependency's own `name`.

```json
{
  "name": "wizard-tower",
  "license": "MIT",
  "dependencies": {
    "spellbook": {
      "git": "https://git.example.com/wizards/spellbook",
      "version": "^1.2.0"
    },
    "csvkit": {
      "git": "https://git.example.com/org/tasks",
      "version": "~2.1.0",
      "path": "csvkit"
    },
    "local_utils": {
      "path": "../utils"
    }
  }
}
```

Each Git dependency selects a version in exactly one of these ways:

* `version`: a semver requirement. `^1.2.0` accepts any compatible release
  (`>=1.2.0, <2.0.0`), `~1.2.0` accepts patch releases (`>=1.2.0, <1.3.0`), and
  `=1.2.0` accepts one version. Explicit ranges such as `">=1.0.0, <2.0.0"` also
  work. The highest matching tag is selected.
* `tag`: a specific tag, such as a pre-release.
* `branch`: the current commit on a branch.
* `commit`: a specific commit.

A `path` on a Git dependency selects a module in a subdirectory of the repository. A
dependency with only a `path` points at a module on the local file system.

### Importing a module

Import a dependency with its name, unquoted. All three [import forms][imports] work
with symbolic paths.

```wdl
version 1.4

# Tasks and workflows from the entrypoint are reached as `spellbook.cast`.
import spellbook

# Every name from the entrypoint, with no namespace.
import * from spellbook

# Only the names you list.
import { cast, Element } from spellbook

# A file other than the entrypoint, by its path within the module.
import spellbook/utils/format
```

A path with no `/` resolves to the module's entrypoint. A longer path resolves to that
file within the module, with `.wdl` appended. Each part of a symbolic path must be a
valid WDL identifier; a hyphen in a file or directory name matches an underscore in
the path, so `my_task` finds `my-task.wdl`.

Symbolic imports only resolve against dependencies declared in `module.json`. Within a
module, refer to the module's own files with ordinary quoted imports.

### Curating the entrypoint

The names in scope in the entrypoint are what `import spellbook` gives a consumer. An
entrypoint can define tasks itself, or re-export tasks from other files in the module
with the scope-merging import forms:

```wdl
version 1.4

import * from "spells/fire.wdl"
import * from "spells/ice.wdl"
import { format_report } from "utils/format.wdl"

# ... any tasks, workflows, or structs defined here ...
```

Tasks and workflows behind a namespaced import (`import "spells/fire.wdl"`) stay
private to the entrypoint. Structs and enums are always copied into scope, so they
are always part of the entrypoint's surface.

The entrypoint controls only what a plain `import spellbook` provides. Consumers can
still import any other file in the module by its path.

### The lockfile

When your engine resolves dependencies, it writes a `module-lock.json` file next to
`module.json`. The lockfile records the full dependency tree, the exact commit each
dependency resolved to, and a SHA-256 checksum of each dependency's content. Commit it
to version control.

Before running a workflow, the engine checks each dependency against the lockfile. If
a tag has moved or a cached copy has changed, the checksum no longer matches and the
engine refuses to run. If `module.json` and the lockfile disagree, the engine
regenerates the lockfile or reports an error.

Applications that need reproducible runs should keep a lockfile. Libraries meant to be
consumed by other modules may leave version resolution to their consumers and omit it.

### Signing

A module author can sign a module with an Ed25519 key, which produces a `module.sig`
file at the module root. Engines verify signatures using *trust on first use*: the
first time an engine resolves a signed module, it records the signer's public key in
your lockfile. If a later version is signed with a different key, or is no longer
signed, the engine stops and asks you to confirm the change before continuing.

If you rotate your signing key, announce the new key somewhere your users already
trust, such as your README or release notes, so they can check it before accepting.

### Private repositories

Engines resolve Git dependencies with your existing Git configuration. If `git clone`
works for a repository on your machine, module resolution works too, whether you use
SSH keys, access tokens, or a platform credential manager.

### Engine support

Engines provide the commands that create modules, add dependencies, generate the
lockfile, and sign modules; the specification does not prescribe their names. For
example, Sprocket provides experimental support through `sprocket dev module`. Check
your engine's documentation for its module commands.

[imports]: /docs/start/language/imports/
[spec-modules]: https://github.com/openwdl/wdl/blob/wdl-1.4/modules/SPEC.md
