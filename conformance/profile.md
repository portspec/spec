# YAML profile

[Conformance suite](README.md)

<a name="minimal"></a>

## Minimal

**Example** · reader · [3](../yaml-spec.md#document)

The version marker is the only required top-level key. A file can describe an empty network.

**Expected outcome** Accept. Load just `root.network.yaml`.

### `root.network.yaml`

```yaml
network: 1
```

### `case.yaml`

```yaml
title: "The smallest valid file"
spec: ["3"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    files: [root.network.yaml]
```

<a name="aliases-expanded"></a>

## Aliases expanded

**Edge case** · reader · [3.4](../yaml-spec.md#yaml-profile)

Anchors and aliases are expanded before anything else.

**Expected outcome** Accept. Rack `b` inherits the four-unit open rack settings.

### `root.network.yaml`

```yaml
network: 1
racks:
  a: &r { type: open-rack, units: 4 }
  b: *r
```

### `case.yaml`

```yaml
title: "Anchors and aliases are expanded before anything else"
spec: ["3.4"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#racks/b:
        fields: { type: open-rack, units: 4 }
```

<a name="extension-keys"></a>

## Extension keys

**Edge case** · reader · [3.5](../yaml-spec.md#versions-and-extensions)

x- keys are kept where keys are fixed, and are ordinary ids where keys are ids.

**Expected outcome** Accept. Keep `x-core` as a device ID and `x-asset-tag` as a field on that device.

### `root.network.yaml`

```yaml
network: 1
x-inventory:
  core: { serial: HC1234567 }
types:
  rj: { connector: rj45 }
models:
  box: { ports: { p1: { type: rj } } }
devices:
  x-core: { model: box, x-asset-tag: A-0042 }
```

### `case.yaml`

```yaml
title: "x- keys are kept where keys are fixed, and are ordinary ids where keys are ids"
spec: ["3.5"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#devices/x-core:
        model: root.network.yaml#models/box
        fields: { x-asset-tag: A-0042 }
```

<a name="number-like-keys"></a>

## Number like keys

**Edge case** · reader · [3.4](../yaml-spec.md#yaml-profile)

A port label can start with a zero. Treating the keys as integers would collapse two distinct ports.

**Expected outcome** Accept. Keep `1`, `01` and `2` as three separate ports.

### `root.network.yaml`

```yaml
network: 1
types:
  jack: { connector: rj45 }
models:
  panel:
    role: panel
    ports:
      1: { type: jack }
      01: { type: jack }
      2: { type: jack }
```

### `case.yaml`

```yaml
title: "A key that looks like a number is the text written"
spec: ["3.4"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#models/panel:
        ports:
          "1": { type: root.network.yaml#types/jack }
          "01": { type: root.network.yaml#types/jack }
          "2": { type: root.network.yaml#types/jack }
```

<a name="reserved-section"></a>

## Reserved section

**Edge case** · reader · [3.5](../yaml-spec.md#versions-and-extensions), [16](../yaml-spec.md#reserved-sections)

A reserved section is kept and reported as not checked.

**Expected outcome** Accept. Report `not-checked` as a notice. Keep `vlans` and report that the section was left unchecked.

### `root.network.yaml`

```yaml
network: 1
vlans:
  10: { name: office }
```

### `case.yaml`

```yaml
title: "A reserved section is kept and reported as not checked"
spec: ["3.5", "16"]
class: reader
root: root.network.yaml
expect:
  errors: []
  notices:
    - { code: not-checked, file: root.network.yaml, line: 2, at: [vlans] }
```

<a name="aliases-too-large"></a>

## Aliases too large

**Error case** · reader · [3.4](../yaml-spec.md#yaml-profile)

The values a file's aliases stand for are limited to 100,000.

**Expected outcome** Reject with `aliases-too-large`. Report at `root.network.yaml`, `line 6`.

### `root.network.yaml`

```yaml
network: 1
x-a: &a [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
x-b: &b [*a, *a, *a, *a, *a, *a, *a, *a, *a, *a]
x-c: &c [*b, *b, *b, *b, *b, *b, *b, *b, *b, *b]
x-d: &d [*c, *c, *c, *c, *c, *c, *c, *c, *c, *c]
x-e: [*d, *d, *d, *d, *d, *d, *d, *d, *d, *d]
```

### `case.yaml`

```yaml
title: "The values a file's aliases stand for are limited to 100,000"
spec: ["3.4"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: aliases-too-large, file: root.network.yaml, line: 6 }
```

<a name="bad-id"></a>

## Bad id

**Error case** · reader · [3.1](../yaml-spec.md#ids-and-references)

The device ID `Core` starts with an uppercase letter. IDs use lowercase letters, digits and the permitted punctuation.

**Expected outcome** Reject with `bad-id`. Report at `root.network.yaml`, `line 7`, `devices.Core`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  box: { ports: { p1: { type: rj } } }
devices:
  Core: { model: box }
```

### `case.yaml`

```yaml
title: "An id uses lower-case letters, digits, -, + and ."
spec: ["3.1"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: bad-id, file: root.network.yaml, line: 7, at: [devices, Core] }
```

<a name="custom-tag"></a>

## Custom tag

**Error case** · reader · [3.4](../yaml-spec.md#yaml-profile)

A custom tag is an error.

**Expected outcome** Reject with `custom-tag`. Report at `root.network.yaml`, `line 3`.

### `root.network.yaml`

```yaml
network: 1
racks:
  a: !rack { type: open-rack, units: 4 }
```

### `case.yaml`

```yaml
title: "A custom tag is an error"
spec: ["3.4"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: custom-tag, file: root.network.yaml, line: 3 }
```

<a name="duplicate-key"></a>

## Duplicate key

**Error case** · reader · [3.4](../yaml-spec.md#yaml-profile)

Two equal keys in one map.

**Expected outcome** Reject with `duplicate-key`. Report at `root.network.yaml`.

### `root.network.yaml`

```yaml
network: 1
racks:
  main: { type: open-rack, units: 4 }
  main: { type: open-rack, units: 6 }
```

### `case.yaml`

```yaml
title: "Two equal keys in one map"
spec: ["3.4"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: duplicate-key, file: root.network.yaml }
```

<a name="merge-key"></a>

## Merge key

**Error case** · reader · [3.4](../yaml-spec.md#yaml-profile)

The merge key is not supported.

**Expected outcome** Reject with `merge-key`. Report at `root.network.yaml`, `line 4`.

### `root.network.yaml`

```yaml
network: 1
racks:
  a: &a { type: open-rack, units: 4 }
  b: { <<: *a }
```

### `case.yaml`

```yaml
title: "The merge key is not supported"
spec: ["3.4"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: merge-key, file: root.network.yaml, line: 4 }
```

<a name="missing-version"></a>

## Missing version

**Error case** · reader · [3](../yaml-spec.md#document)

A file without the version key.

**Expected outcome** Reject with `missing-version`. Report at `root.network.yaml`, `line 1`.

### `root.network.yaml`

```yaml
racks: {}
```

### `case.yaml`

```yaml
title: "A file without the version key"
spec: ["3"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: missing-version, file: root.network.yaml, line: 1 }
```

<a name="two-documents"></a>

## Two documents

**Error case** · reader · [3.4](../yaml-spec.md#yaml-profile)

A file holds exactly one document.

**Expected outcome** Reject with `multiple-documents`. Report at `root.network.yaml`.

### `root.network.yaml`

```yaml
network: 1
---
network: 1
```

### `case.yaml`

```yaml
title: "A file holds exactly one document"
spec: ["3.4"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: multiple-documents, file: root.network.yaml }
```

<a name="unknown-key-in-entry"></a>

## Unknown key in entry

**Error case** · reader · [3.5](../yaml-spec.md#versions-and-extensions)

An unknown key inside an entry is an error.

**Expected outcome** Reject with `unknown-key`. Report at `root.network.yaml`, `line 6`, `racks.main.colour`.

### `root.network.yaml`

```yaml
network: 1
racks:
  main:
    type: open-rack
    units: 6
    colour: black
```

### `case.yaml`

```yaml
title: "An unknown key inside an entry is an error"
spec: ["3.5"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unknown-key, file: root.network.yaml, line: 6, at: [racks, main, colour] }
```

<a name="unknown-top-level-key"></a>

## Unknown top level key

**Error case** · reader · [3.5](../yaml-spec.md#versions-and-extensions)

A mistyped section is an error, not ignored.

**Expected outcome** Reject with `unknown-key`. Report at `root.network.yaml`, `line 2`, `devcies`.

### `root.network.yaml`

```yaml
network: 1
devcies: {}
```

### `case.yaml`

```yaml
title: "A mistyped section is an error, not ignored"
spec: ["3.5"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unknown-key, file: root.network.yaml, line: 2, at: [devcies] }
```

<a name="unquoted-version"></a>

## Unquoted version

**Error case** · reader · [3.4](../yaml-spec.md#yaml-profile)

The catalog version is an identifier. Quoting it preserves the spelling even when it looks like a number.

**Expected outcome** Reject with `unquoted-version`. Report at `root.network.yaml`, `line 3`.

### `root.network.yaml`

```yaml
network: 1
imports:
  - { name: cat, catalog: portspec, version: 2026.11 }
```

### `catalog.network.yaml`

```yaml
network: 1
```

### `case.yaml`

```yaml
title: "A version must be quoted"
spec: ["3.4"]
class: reader
root: root.network.yaml
sources:
  catalog.network.yaml: { catalog: portspec, version: "2026.11" }
expect:
  errors:
    - { code: unquoted-version, file: root.network.yaml, line: 3 }
```

<a name="unsupported-version"></a>

## Unsupported version

**Error case** · reader · [3.5](../yaml-spec.md#versions-and-extensions)

A version this spec does not define.

**Expected outcome** Reject with `unsupported-version`. Report at `root.network.yaml`, `line 1`, `network`.

### `root.network.yaml`

```yaml
network: 2
```

### `case.yaml`

```yaml
title: "A version this spec does not define"
spec: ["3.5"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unsupported-version, file: root.network.yaml, line: 1, at: [network] }
```
