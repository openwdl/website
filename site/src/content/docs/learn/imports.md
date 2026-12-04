---
title: "Imports"
description: "Split WDL code across multiple files using import statements."
slug: /docs/start/language/imports/
section: learn
group: "Language guide"
order: 60
kind: guide
legacy:
  - /language-guide/imports
  - /language-guide/imports.html
  - /language-guide/imports/
---

# Imports

Often, it is desirable to split WDL code between multiple files. For example, you may
have several common tasks that you want to share between multiple workflows. In these
cases, you can use `import` statements ([spec link][spec-import-statements]) to refer to
code across files.

The most important bits to understand are:

* By default, imports get their own namespace within WDL files,
* Imports can be local files, URLs (technically, arbitrary URIs), or, starting in
  WDL v1.4, [modules](/docs/start/language/modules/),
* Imported documents must have the same major version and a minor version less than or
  equal to the current document (e.g., a v1.3 document can import v1.2 or v1.1), and
* You may alias imports or their constituent parts to avoid name collisions.

The example below shows some representative imports with brief descriptions of each.

```wdl
# Importing from a file `foo.wdl` with the namespace `foo`.
import "foo.wdl"

# Importing from a file `bar.wdl` but defining its namespace as `baz`.
import "bar.wdl" as baz

# Importing the `Person` struct from `person.wdl` directly into the
# current namespace with the name `Individual`..
import "person.wdl" alias Person as Individual 

# Importing from a URI.
import "http://example.com/lib/stdlib.wdl"
```

### Importing names directly

**Requires WDL v1.4.**

The import forms above keep tasks and workflows behind a namespace (`foo.my_task`).
Starting in WDL v1.4, two more forms bring names straight into the current document's
scope with no namespace:

```wdl
version 1.4

# Every task, workflow, struct, and enum from `cleaning.wdl`.
import * from "cleaning.wdl"

# Only `dedupe` and `normalize`, with `normalize` renamed to `standardize`.
import { dedupe, normalize as standardize } from "cleaning.wdl"

workflow run {
  call dedupe { }
  call standardize { }
}
```

A trailing comma is allowed after the last listed name. Neither form accepts a
trailing `as` or `alias` clause; rename individual names inside the braces instead.

Names brought in this way become part of the importing document. If another document
imports yours, it sees them exactly as if you had defined them yourself. This lets one
file gather tasks from several others and present them together. By contrast, the
namespace created by `import "foo.wdl"` belongs only to the document that wrote it,
so its tasks and workflows are not passed along to further importers.

Two names that collide are an error, unless both refer to the same definition in the
same file. Resolve a real collision by renaming one of the names with `as`, or by
listing fewer names.

### Importing modules

**Requires WDL v1.4.**

Every import form also accepts an unquoted **symbolic path** in place of a quoted file
path or URL. A symbolic path names a dependency declared in your `module.json`, and
optionally a file within it:

```wdl
version 1.4

import csvkit
import { sort, join } from csvkit
import csvkit/stats as csv_stats
```

See [Modules](/docs/start/language/modules/) for how to declare dependencies, how
versions are resolved, and how lockfiles keep runs reproducible.

[spec-import-statements]:
    https://github.com/openwdl/wdl/blob/wdl-1.3/SPEC.md#import-statements
