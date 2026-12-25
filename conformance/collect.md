# Collection

[Conformance suite](README.md)

<a name="filter"></a>

## Filter

**Example** · reader · [4.7](../yaml-spec.md#collecting-entries-from-imports)

A filter tests fields after extends; where-not excludes.

**Expected outcome** Accept. Offer `base` and `sw-a`. Exclude `sw-legacy` and `ap`.

### `root.network.yaml`

```yaml
network: 1
imports:
  - { name: lib, path: ./lib.network.yaml }
collect:
  models: { from: [lib], where: { role: "^switch$" }, where-not: { id: "-legacy$" } }
```

### `lib.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  base: { role: switch, ports: { p1: { type: rj } } }
  sw-a: { extends: base, name: A }
  sw-legacy: { extends: base, name: L }
  ap: { role: ap, ports: { p1: { type: rj } } }
```

### `case.yaml`

```yaml
title: "A filter tests fields after extends; where-not excludes"
spec: ["4.7"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    offers:
      root.network.yaml:
        models:
          base: lib.network.yaml#models/base
          sw-a: lib.network.yaml#models/sw-a
          sw-legacy: null
          ap: null
```

<a name="one-identity-two-names"></a>

## One identity two names

**Edge case** · reader · [4.8](../yaml-spec.md#identity-bundles-and-images)

A device reached through two files is one device.

**Expected outcome** Accept. Resolve both endpoints to `core/p1` from file C.

### `root.network.yaml`

```yaml
network: 1
imports:
  - { name: b, path: ./b.network.yaml }
  - { name: c, path: ./c.network.yaml }
links:
  l: { ends: [b:core/p1, c:core/p1], cable: c:c6 }
```

### `b.network.yaml`

```yaml
network: 1
imports:
  - ./c.network.yaml
collect:
  devices: all
```

### `c.network.yaml`

```yaml
network: 1
types:
  rj: { name: RJ45, connector: rj45 }
  sfpp: { name: SFP+, cage: sfp+ }
models:
  box: { name: C, ports: { p1: { type: rj } } }
devices:
  core: { model: box }
cable-types:
  c6: { ends: [rj45, rj45] }
```

### `case.yaml`

```yaml
title: "A device reached through two files is one device"
spec: ["4.8"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#links/l:
        ends:
          - { device: c.network.yaml#devices/core, port: p1 }
          - { device: c.network.yaml#devices/core, port: p1 }
        cable: c.network.yaml#cable-types/c6
```

<a name="own-entry-first"></a>

## Own entry first

**Edge case** · reader · [4.7](../yaml-spec.md#collecting-entries-from-imports)

An entry the file writes itself comes before a collected one.

**Expected outcome** Accept. Keep the local `ap` and collect `base` from the library.

### `root.network.yaml`

```yaml
network: 1
imports:
  - ./lib.network.yaml
collect:
  models: all
types:
  rj: { connector: rj45 }
models:
  ap: { name: Mine, ports: { p1: { type: rj } } }
```

### `lib.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  base: { role: switch, ports: { p1: { type: rj } } }
  sw-a: { extends: base, name: A }
  sw-legacy: { extends: base, name: L }
  ap: { role: ap, ports: { p1: { type: rj } } }
```

### `case.yaml`

```yaml
title: "An entry the file writes itself comes before a collected one"
spec: ["4.7"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    offers:
      root.network.yaml:
        models:
          ap: root.network.yaml#models/ap
          base: lib.network.yaml#models/base
```

<a name="same-id-two-imports"></a>

## Same id two imports

**Edge case** · reader · [4.7](../yaml-spec.md#collecting-entries-from-imports)

When two imports offer one id, the first in import order is collected.

**Expected outcome** Accept. Report `collect-duplicate` as a notice. Offer the eastern definition of `box` under its original identity.

### `root.network.yaml`

```yaml
network: 1
imports:
  - ./east.network.yaml
  - ./west.network.yaml
collect:
  models: all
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
title: "When two imports offer one id, the first in import order is collected"
spec: ["4.7"]
class: reader
root: root.network.yaml
expect:
  errors: []
  notices:
    - { code: collect-duplicate, file: root.network.yaml }
  surface:
    offers:
      root.network.yaml: { models: { box: east.network.yaml#models/box } }
```

<a name="back-reference"></a>

## Back reference

**Error case** · reader · [4.7](../yaml-spec.md#collecting-entries-from-imports)

A filter uses RE2 syntax: no back-references.

**Expected outcome** Reject with `bad-expression`. Report at `root.network.yaml`, `line 3`.

### `root.network.yaml`

```yaml
network: 1
collect:
  models: { where: { id: "(a)\\1" } }
```

### `case.yaml`

```yaml
title: "A filter uses RE2 syntax: no back-references"
spec: ["4.7"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: bad-expression, file: root.network.yaml, line: 3 }
```

<a name="unknown-import-name"></a>

## Unknown import name

**Error case** · reader · [4.7](../yaml-spec.md#collecting-entries-from-imports)

A selector names an import that does not exist.

**Expected outcome** Reject with `unknown-import-name`. Report at `root.network.yaml`.

### `root.network.yaml`

```yaml
network: 1
collect:
  models: { from: [nope] }
```

### `case.yaml`

```yaml
title: "A selector names an import that does not exist"
spec: ["4.7"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unknown-import-name, file: root.network.yaml }
```
