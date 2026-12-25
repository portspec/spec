# Imports

[Conformance suite](README.md)

<a name="github-relative"></a>

## Github relative

**Example** · reader · [4.2](../yaml-spec.md#where-a-file-may-come-from)

A relative import inside a repository file keeps the repository and the commit.

**Expected outcome** Accept. Resolve `p1` to `rj` from the sibling types file at the same commit.

### `root.network.yaml`

```yaml
network: 1
imports:
  - ./types.network.yaml
models:
  box: { ports: { p1: { type: rj } } }
```

### `types.network.yaml`

```yaml
network: 1
types:
  rj: { name: RJ45, connector: rj45 }
  sfpp: { name: SFP+, cage: sfp+ }
```

### `case.yaml`

```yaml
title: "A relative import inside a repository file keeps the repository and the commit"
spec: ["4.2"]
class: reader
root: root.network.yaml
sources:
  root.network.yaml: { github: acme/network, ref: 4f2c1d9a8b3e6c7d0f1a2b3c4d5e6f7a8b9c0d1e, path: racks/hq.network.yaml }
  types.network.yaml: { github: acme/network, ref: 4f2c1d9a8b3e6c7d0f1a2b3c4d5e6f7a8b9c0d1e, path: racks/types.network.yaml }
expect:
  errors: []
  surface:
    files: [root.network.yaml, types.network.yaml]
    entries:
      root.network.yaml#models/box:
        ports: { p1: { type: types.network.yaml#types/rj } }
```

<a name="hash-match"></a>

## Hash match

**Example** · reader · [4.2](../yaml-spec.md#where-a-file-may-come-from), [4.6](../yaml-spec.md#loading)

The imported file matches the pinned digest. Checking the digest requires the exact bytes of that file.

**Expected outcome** Accept. Accept the pinned import.

### `root.network.yaml`

```yaml
network: 1
imports:
  - { path: ./a.network.yaml, hash: "sha256-JyE3vtXjzglNsViYXYPYw1gtwv4ZVa0TtcXimft0oEY=" }
```

### `a.network.yaml`

```yaml
network: 1
types:
  rj: { name: RJ45, connector: rj45 }
  sfpp: { name: SFP+, cage: sfp+ }
```

### `case.yaml`

```yaml
title: "A pin that matches"
spec: ["4.2", "4.6"]
class: reader
root: root.network.yaml
expect:
  errors: []
```

<a name="first-match-and-name"></a>

## First match and name

**Edge case** · reader · [4.4](../yaml-spec.md#resolving-a-reference)

A bare reference takes the first match in import order; a name chooses.

**Expected outcome** Accept. Report `ambiguous-reference` as a notice. Device `a` uses the eastern box. The explicit reference on `b` selects the western one.

### `root.network.yaml`

```yaml
network: 1
imports:
  - { name: east, path: ./east.network.yaml }
  - { name: west, path: ./west.network.yaml }
devices:
  a: { model: box }
  b: { model: west:box }
```

### `east.network.yaml`

```yaml
network: 1
types:
  rj: { name: RJ45, connector: rj45 }
  sfpp: { name: SFP+, cage: sfp+ }
models:
  box: { name: East, ports: { p1: { type: rj } } }
```

### `west.network.yaml`

```yaml
network: 1
types:
  rj: { name: RJ45, connector: rj45 }
  sfpp: { name: SFP+, cage: sfp+ }
models:
  box: { name: West, ports: { p1: { type: rj } } }
```

### `case.yaml`

```yaml
title: "A bare reference takes the first match in import order; a name chooses"
spec: ["4.4"]
class: reader
root: root.network.yaml
expect:
  errors: []
  notices:
    - { code: ambiguous-reference, file: root.network.yaml, line: 6, at: [devices, a, model] }
  surface:
    files: [root.network.yaml, east.network.yaml, west.network.yaml]
    entries:
      root.network.yaml#devices/a: { model: east.network.yaml#models/box }
      root.network.yaml#devices/b: { model: west.network.yaml#models/box }
```

<a name="local-before-import"></a>

## Local before import

**Edge case** · reader · [4.4](../yaml-spec.md#resolving-a-reference), [4.5](../yaml-spec.md#a-file-is-closed)

A local entry is found first and does not change the import.

**Expected outcome** Accept. Use the local `box` for `outer` and the library’s own `box` for `inner`.

### `root.network.yaml`

```yaml
network: 1
imports:
  - ./lib.network.yaml
types:
  rj: { connector: rj45 }
models:
  box: { name: Mine, ports: { p1: { type: rj } } }
devices:
  outer: { model: box }
```

### `lib.network.yaml`

```yaml
network: 1
types:
  rj: { name: RJ45, connector: rj45 }
  sfpp: { name: SFP+, cage: sfp+ }
models:
  box: { name: Lib, ports: { p1: { type: rj } } }
devices:
  inner: { model: box }
```

### `case.yaml`

```yaml
title: "A local entry is found first and does not change the import"
spec: ["4.4", "4.5"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#devices/outer: { model: root.network.yaml#models/box }
      lib.network.yaml#devices/inner: { model: lib.network.yaml#models/box }
```

<a name="passed-on-by-collect"></a>

## Passed on by collect

**Edge case** · reader · [4.3](../yaml-spec.md#what-a-file-offers), [4.7](../yaml-spec.md#collecting-entries-from-imports)

B collects from C, so A sees it, as the same entry.

**Expected outcome** Accept. Resolve device `a` to the original `box` from file C through file B.

### `root.network.yaml`

```yaml
network: 1
imports:
  - ./b.network.yaml
devices:
  a: { model: box }
```

### `b.network.yaml`

```yaml
network: 1
imports:
  - ./c.network.yaml
collect:
  models: all
```

### `c.network.yaml`

```yaml
network: 1
types:
  rj: { name: RJ45, connector: rj45 }
  sfpp: { name: SFP+, cage: sfp+ }
models:
  box: { name: C, ports: { p1: { type: rj } } }
```

### `case.yaml`

```yaml
title: "B collects from C, so A sees it, as the same entry"
spec: ["4.3", "4.7"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    offers:
      b.network.yaml: { models: { box: c.network.yaml#models/box } }
    entries:
      root.network.yaml#devices/a: { model: c.network.yaml#models/box }
```

<a name="pattern-order"></a>

## Pattern order

**Edge case** · reader · [4.2](../yaml-spec.md#where-a-file-may-come-from)

A pattern imports its matches in alphabetical order of the whole path, and a name covers them all.

**Expected outcome** Accept. Load the two matches in folder `a` before the match in folder `b`. Skip the file outside the pattern.

### `root.network.yaml`

```yaml
network: 1
imports:
  - { name: cat, path: ./models/*/*.network.yaml }
devices:
  a: { model: cat:box }
```

### `models/a/box.network.yaml`

```yaml
network: 1
types:
  rj: { name: RJ45, connector: rj45 }
  sfpp: { name: SFP+, cage: sfp+ }
models:
  box: { name: AB, ports: { p1: { type: rj } } }
```

### `models/a/z.network.yaml`

```yaml
network: 1
types:
  rj: { name: RJ45, connector: rj45 }
  sfpp: { name: SFP+, cage: sfp+ }
models:
  box: { name: AZ, ports: { p1: { type: rj } } }
```

### `models/b/box.network.yaml`

```yaml
network: 1
types:
  rj: { name: RJ45, connector: rj45 }
  sfpp: { name: SFP+, cage: sfp+ }
models:
  box: { name: B, ports: { p1: { type: rj } } }
```

### `other/box.network.yaml`

```yaml
network: 1
types:
  rj: { name: RJ45, connector: rj45 }
  sfpp: { name: SFP+, cage: sfp+ }
models:
  box: { name: Other, ports: { p1: { type: rj } } }
```

### `case.yaml`

```yaml
title: "A pattern imports its matches in alphabetical order of the whole path, and a name covers them all"
spec: ["4.2"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    files: [root.network.yaml, models/a/box.network.yaml, models/a/z.network.yaml, models/b/box.network.yaml]
    entries:
      root.network.yaml#devices/a: { model: models/a/box.network.yaml#models/box }
```

<a name="closed-file"></a>

## Closed file

**Error case** · reader · [4.5](../yaml-spec.md#a-file-is-closed)

A file never sees the file that imports it.

**Expected outcome** Reject with `unresolved-reference`. Report at `a.network.yaml`, `line 3`, `devices.d.model`.

### `root.network.yaml`

```yaml
network: 1
imports:
  - ./a.network.yaml
types:
  rj: { connector: rj45 }
models:
  mine: { ports: { p1: { type: rj } } }
```

### `a.network.yaml`

```yaml
network: 1
devices:
  d: { model: mine }
```

### `case.yaml`

```yaml
title: "A file never sees the file that imports it"
spec: ["4.5"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unresolved-reference, file: a.network.yaml, line: 3, at: [devices, d, model] }
```

<a name="cycle"></a>

## Cycle

**Error case** · reader · [4.6](../yaml-spec.md#loading)

Imports may not form a cycle.

**Expected outcome** Reject with `import-cycle`. Report at `a.network.yaml`, `line 3`.

### `root.network.yaml`

```yaml
network: 1
imports:
  - ./a.network.yaml
```

### `a.network.yaml`

```yaml
network: 1
imports:
  - ./root.network.yaml
```

### `case.yaml`

```yaml
title: "Imports may not form a cycle"
spec: ["4.6"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: import-cycle, file: a.network.yaml, line: 3 }
```

<a name="duplicate-name"></a>

## Duplicate name

**Error case** · reader · [4.1](../yaml-spec.md#writing-an-import)

Two imports may not share a name.

**Expected outcome** Reject with `duplicate-import-name`. Report at `root.network.yaml`, `line 4`.

### `root.network.yaml`

```yaml
network: 1
imports:
  - { name: lib, path: ./a.network.yaml }
  - { name: lib, path: ./b.network.yaml }
```

### `a.network.yaml`

```yaml
network: 1
```

### `b.network.yaml`

```yaml
network: 1
```

### `case.yaml`

```yaml
title: "Two imports may not share a name"
spec: ["4.1"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: duplicate-import-name, file: root.network.yaml, line: 4 }
```

<a name="github-tag"></a>

## Github tag

**Error case** · reader · [4.2](../yaml-spec.md#where-a-file-may-come-from)

A GitHub ref must be a full commit id.

**Expected outcome** Reject with `missing-pin`. Report at `root.network.yaml`, `line 3`.

### `root.network.yaml`

```yaml
network: 1
imports:
  - { github: acme/network, path: lib.network.yaml, ref: v1.2 }
```

### `lib.network.yaml`

```yaml
network: 1
```

### `case.yaml`

```yaml
title: "A GitHub ref must be a full commit id"
spec: ["4.2"]
class: reader
root: root.network.yaml
sources:
  lib.network.yaml: { github: acme/network, ref: v1.2, path: lib.network.yaml }
expect:
  errors:
    - { code: missing-pin, file: root.network.yaml, line: 3 }
```

<a name="hash-mismatch"></a>

## Hash mismatch

**Error case** · reader · [4.6](../yaml-spec.md#loading)

The supplied file differs from the pinned content. Loading it would silently change the project.

**Expected outcome** Reject with `hash-mismatch`. Report at `root.network.yaml`, `line 3`.

### `root.network.yaml`

```yaml
network: 1
imports:
  - { path: ./a.network.yaml, hash: sha256-AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA= }
```

### `a.network.yaml`

```yaml
network: 1
types:
  rj: { name: RJ45, connector: rj45 }
  sfpp: { name: SFP+, cage: sfp+ }
```

### `case.yaml`

```yaml
title: "A file that does not match its pin"
spec: ["4.6"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: hash-mismatch, file: root.network.yaml, line: 3 }
```

<a name="https-relative-needs-hash"></a>

## Https relative needs hash

**Error case** · reader · [4.2](../yaml-spec.md#where-a-file-may-come-from)

A relative import inside a plain HTTPS file must carry its own hash.

**Expected outcome** Reject with `missing-pin`. Report at `root.network.yaml`, `line 3`.

### `root.network.yaml`

```yaml
network: 1
imports:
  - ./types.network.yaml
```

### `types.network.yaml`

```yaml
network: 1
types:
  rj: { name: RJ45, connector: rj45 }
  sfpp: { name: SFP+, cage: sfp+ }
```

### `case.yaml`

```yaml
title: "A relative import inside a plain HTTPS file must carry its own hash"
spec: ["4.2"]
class: reader
root: root.network.yaml
sources:
  root.network.yaml: { https: "https://example.com/lab/root.network.yaml" }
  types.network.yaml: { https: "https://example.com/lab/types.network.yaml" }
expect:
  errors:
    - { code: missing-pin, file: root.network.yaml, line: 3 }
```

<a name="missing-file"></a>

## Missing file

**Error case** · reader · [4.6](../yaml-spec.md#loading)

A source that was not supplied is an error at the import.

**Expected outcome** Reject with `source-not-provided`. Report at `root.network.yaml`, `line 3`.

### `root.network.yaml`

```yaml
network: 1
imports:
  - ./nowhere.network.yaml
```

### `case.yaml`

```yaml
title: "A source that was not supplied is an error at the import"
spec: ["4.6"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: source-not-provided, file: root.network.yaml, line: 3 }
```

<a name="not-passed-on"></a>

## Not passed on

**Error case** · reader · [4.3](../yaml-spec.md#what-a-file-offers)

A imports B, B imports C: A does not see C.

**Expected outcome** Reject with `unresolved-reference`. Report at `root.network.yaml`, `line 5`, `devices.a.model`.

### `root.network.yaml`

```yaml
network: 1
imports:
  - ./b.network.yaml
devices:
  a: { model: box }
```

### `b.network.yaml`

```yaml
network: 1
imports:
  - ./c.network.yaml
```

### `c.network.yaml`

```yaml
network: 1
types:
  rj: { name: RJ45, connector: rj45 }
  sfpp: { name: SFP+, cage: sfp+ }
models:
  box: { name: C, ports: { p1: { type: rj } } }
```

### `case.yaml`

```yaml
title: "A imports B, B imports C: A does not see C"
spec: ["4.3"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unresolved-reference, file: root.network.yaml, line: 5, at: [devices, a, model] }
```

<a name="path-escapes"></a>

## Path escapes

**Error case** · reader · [4.2](../yaml-spec.md#where-a-file-may-come-from)

A relative path may not leave the root.

**Expected outcome** Reject with `path-escapes`. Report at `root.network.yaml`, `line 3`.

### `root.network.yaml`

```yaml
network: 1
imports:
  - ../outside.network.yaml
```

### `case.yaml`

```yaml
title: "A relative path may not leave the root"
spec: ["4.2"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: path-escapes, file: root.network.yaml, line: 3 }
```

<a name="pattern-matches-nothing"></a>

## Pattern matches nothing

**Error case** · reader · [4.2](../yaml-spec.md#where-a-file-may-come-from)

A pattern that matches no file is an error.

**Expected outcome** Reject with `pattern-matches-nothing`. Report at `root.network.yaml`, `line 3`.

### `root.network.yaml`

```yaml
network: 1
imports:
  - ./models/*.network.yaml
```

### `case.yaml`

```yaml
title: "A pattern that matches no file is an error"
spec: ["4.2"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: pattern-matches-nothing, file: root.network.yaml, line: 3 }
```

<a name="unknown-name"></a>

## Unknown name

**Error case** · reader · [4.4](../yaml-spec.md#resolving-a-reference)

A reference with a name no import has.

**Expected outcome** Reject with `unknown-import-name`. Report at `root.network.yaml`, `line 3`, `devices.a.model`.

### `root.network.yaml`

```yaml
network: 1
devices:
  a: { model: nope:box }
```

### `case.yaml`

```yaml
title: "A reference with a name no import has"
spec: ["4.4"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unknown-import-name, file: root.network.yaml, line: 3, at: [devices, a, model] }
```
