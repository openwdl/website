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

Standard imports keep tasks and workflows behind a namespace (`foo.my_task`). Two
additional forms in WDL v1.4 bring names straight into the current scope with no
namespace:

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

A trailing comma is permitted after the last listed name. Neither form accepts a
trailing `as` or `alias` clause; rename individual items inside the braces instead.

Names imported this way become part of the importing document, so downstream
importers see them as if you defined them there. That makes it easy for one file to
gather and re-export tasks from several others. By contrast, a namespaced import
(`import "foo.wdl"`) stays local to the file that wrote it and is not re-exported.

Name collisions are an error unless both names refer to the same definition in the
same file. Resolve real collisions by renaming with `as` or importing fewer names.

### Importing modules

**Requires WDL v1.4.**

Any import form can use an unquoted **symbolic path** instead of a quoted file path or
URL. A symbolic path references a dependency declared in `module.json`, optionally
followed by a file path inside that module:

```wdl
version 1.4

import csvkit
import { sort, join } from csvkit
import csvkit/stats as csv_stats
```

See [Modules](/docs/start/language/modules/) for declaring dependencies, resolving
versions, and pinning commits with lockfiles.

[spec-import-statements]:
    https://github.com/openwdl/wdl/blob/wdl-1.3/SPEC.md#import-statements
