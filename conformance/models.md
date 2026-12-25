# Models

[Conformance suite](README.md)

<a name="body"></a>

## Body

**Example** · reader · [6.6](../yaml-spec.md#body), [8](../yaml-spec.md#overwriting-a-model)

A body is inherited, replaced by another, and removed with null; the faces are untouched.

**Expected outcome** Accept. Inherit the laptop body on `same` and replace it with `mac-mini` on `other`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  base:
    ports: { p1: { type: rj } }
    faces:
      body: laptop
      front: { finish: black }
  same:
    extends: base
  other:
    extends: base
    faces:
      body: mac-mini
  plain:
    extends: base
    faces:
      body: null
```

### `case.yaml`

```yaml
title: "A body is inherited, replaced by another, and removed with null; the faces are untouched"
spec: ["6.6", "8"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#models/base: { body: laptop }
      root.network.yaml#models/same: { body: laptop, faces: { front: { settings: { finish: black } } } }
      root.network.yaml#models/other: { body: mac-mini, faces: { front: { settings: { finish: black } } } }
      root.network.yaml#models/plain: { body: null }
```

<a name="body-settings"></a>

## Body settings

**Example** · reader · [6.6](../yaml-spec.md#body), [8](../yaml-spec.md#overwriting-a-model)

A body written as a map gives its type, corner radius and edge; rack gear may round its corners; writing a body again replaces the map whole.

**Expected outcome** Accept. Keep the 8 mm corner radius and rounded edge profile on `pill`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  pill:
    ports: { p1: { type: rj } }
    faces:
      body: { type: rectangle, corner-radius: 8, edge-profile: rounded }
  notebook:
    faces:
      body: { type: laptop }
  racked:
    mount: 19in
    size: { units: 1 }
    faces:
      body: { corner-radius: 1, edge-profile: beveled }
  kept:
    extends: pill
  replaced:
    extends: pill
    faces:
      body: mac-mini
  cleared:
    extends: pill
    faces:
      body: null
```

### `case.yaml`

```yaml
title: "A body written as a map gives its type, corner radius and edge; rack gear may round its corners; writing a body again replaces the map whole"
spec: ["6.6", "8"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#models/pill: { body: rectangle, body-settings: { corner-radius: 8, edge-profile: rounded } }
      root.network.yaml#models/notebook: { body: laptop, body-settings: null }
      root.network.yaml#models/racked: { body: null, body-settings: { corner-radius: 1, edge-profile: beveled } }
      root.network.yaml#models/kept: { body: rectangle, body-settings: { corner-radius: 8, edge-profile: rounded } }
      root.network.yaml#models/replaced: { body: mac-mini, body-settings: null }
      root.network.yaml#models/cleared: { body: null, body-settings: null }
```

<a name="cutout-settings"></a>

## Cutout settings

**Example** · reader · [7.9](../yaml-spec.md#cutouts)

The newer patterns and settings are accepted: sequences, single slashes, arc slots, pointed hexagons, column offsets, alternate counts, phase, slot ends, clipping, and round regions.

**Expected outcome** Accept. Read the supplied pattern options without a range error.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  box:
    ports: { p1: { type: rj }, p2: { type: rj, side: rear } }
    faces:
      front:
        layout:
          - cutout-sequence:
              width: 226.9
              height: 5.4
              mask:
                pattern:
                  items: [{ shape: chevron }, { shape: slash }, { shape: chevron-inverted }, { shape: backslash }]
                  pitch: 25.85
                  length: 11
                  height: 5.3
                  thickness: 1.3
                  ends: square
                  clip: true
          - cutout-slash: { width: 20, height: 6, mask: { pattern: { length: 4, height: 5, thickness: 0.7, ends: cut } } }
          - cutout-backslash
          - p1
          - mask: { width: 40, height: 20, mask: { pattern: { preset: hex-grid, orientation: pointy, size: 3.3, columns: 10, rows: 4, alternate-columns: -1, row-offset: 0, margin: 0 } } }
          - mask: { width: 60, height: 30, mask: { pattern: { preset: hex-grid, size: 4.35, column-offset: 0.5, phase-x: 0.25, phase-y: 1 } } }
          - mask: { width: 30, height: 10, mask: { pattern: { preset: horizontal-slots, length: 8, thickness: 2, ends: square, alternate-columns: 1 } } }
      rear:
        layout:
          - p2
          - fan: { width: 40, height: 40, grille: { mask: { pattern: { preset: hex-grid, size: 2, clip: true }, shape: { ring: { outer: 38, inner: 12 } } } } }
          - psu-module: { id: psu, width: 100, height: 40, vent: { preset: vertical-slots, length: 7, thickness: 3.4, columns: 4, rows: 2, ends: square } }
          - drive-bay: { id: bay, width: 101.1, height: 26.9, vent: false }
          - mask: { width: 40, height: 40, mask: { pattern: { preset: hex-grid, size: 2.5, clip: true }, shape: { ring: { outer: 38, inner: 12 } } } }
          - mask: { width: 40, height: 40, mask: { pattern: { preset: arc-slots, rings: 4, segments: 6, thickness: 1.5, gap: 1.2, ends: round } } }
          - cutout-arc-slots: { width: 30, height: 30, mask: { pattern: { rings: 2 }, shape: circle } }
          - mask: { width: 20, height: 20, mask: { shape: circle } }
          - mask: { width: 20, height: 20, mask: { path: "M0 0H100V100H0Z", shape: { ring: { outer: 20, inner: 0 } } } }
```

### `case.yaml`

```yaml
title: "The newer patterns and settings are accepted: sequences, single slashes, arc slots, pointed hexagons, column offsets, alternate counts, phase, slot ends, clipping, and round regions"
spec: ["7.9"]
class: reader
root: root.network.yaml
expect:
  errors: []
```

<a name="cutout-short-form"></a>

## Cutout short form

**Example** · reader · [7.9](../yaml-spec.md#cutouts), [7.6](../yaml-spec.md#part-kinds)

A cutout part may write the mask's keys among its own options, and a fan's grille may be the mask itself.

**Expected outcome** Accept. Read the inline cutout settings without requiring a nested mask.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
parts:
  grille: { kind: cutout-hex-grid, width: 30, height: 20, pattern: { size: 2 } }
models:
  box:
    ports: { p1: { type: rj } }
    faces:
      front:
        layout:
          - p1
          - cutout-horizontal-slots: { width: 74, height: 4, pattern: { length: 70, thickness: 1.8, columns: 1 }, depth: 0 }
          - cutout-hex-grid: { width: 30, height: 30, shape: circle }
          - mask: { width: 30, height: 60, pattern: hex-grid }
          - mask: { width: 30, height: 30, shape: { ring: { outer: 20, inner: 8 } } }
          - { primitive: cutout-square-grid, width: 40, height: 20, pattern: { size: 3 } }
          - fan: { width: 40, height: 40, grille: { pattern: { preset: hex-grid, size: 2.5 }, shape: circle } }
          # On a cutout part `rotation` turns the part; the pattern's turn stays in `mask`.
          - cutout-chevron: { width: 96, height: 12, rotation: 90 }
          - cutout-diagonal-slots: { width: 58, height: 5, mask: { rotation: 90, pattern: { length: 7, thickness: 1.3 } } }
```

### `case.yaml`

```yaml
title: "A cutout part may write the mask's keys among its own options, and a fan's grille may be the mask itself"
spec: ["7.9", "7.6"]
class: reader
root: root.network.yaml
expect:
  errors: []
```

<a name="cutouts"></a>

## Cutouts

**Example** · reader · [7.9](../yaml-spec.md#cutouts)

Cutouts are accepted in every form: a ready-made part, a pattern with settings, the short form, the exact form, and a face defined on its own.

**Expected outcome** Accept. Read all of the supplied cutout forms without a pattern error.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
faces:
  vented:
    layout:
      - cutout-round-inline
      - cutout-hex-grid: { width: 40, height: 20, mask: { pattern: { size: 4, row-offset: 0.5 }, depth: 0 } }
models:
  box:
    ports: { p1: { type: rj }, p2: { type: rj, side: rear } }
    faces:
      front:
        layout:
          - cutout-chevron: { width: 96, height: 12 }
          - p1
          - cutout-vertical-slots: { width: 70, height: 26, mask: { pattern: { length: 20, thickness: 2, gap-x: 3 }, depth: 1 } }
          - mask: { width: 96, height: 24, mask: { pattern: { preset: round-staggered, size: 3, gap-x: 2, gap-y: 2, row-offset: 0.5, margin: 1, columns: 12, rows: 3 }, interior: transparent } }
          - mask: { width: 30, height: 60, mask: { pattern: hex-grid, rotation: 90 } }
          - row:
              - { primitive: cutout-square-grid, width: 30, height: 12, mask: { pattern: { preset: square-grid, size: 2 } } }
              - { primitive: mask, width: 20, height: 10, mask: { path: "M0 0H100V100H0Z", view-box: { x: 0, y: 0, width: 100, height: 100 } } }
      rear:
        exact:
          ports:
            p2: { x: 10, y: 10 }
          blocks:
            - { kind: cutout-diagonal-slots, x: 80, y: 8, width: 120, height: 28 }
            - { kind: cutout-square-grid, x: 220, y: 8, width: 90, height: 28, mask: { pattern: { size: 4 } } }
            - { kind: mask, x: 330, y: 12, width: 80, height: 20, mask: { pattern: { preset: round-inline, size: 5, rows: 2 } } }
```

### `case.yaml`

```yaml
title: "Cutouts are accepted in every form: a ready-made part, a pattern with settings, the short form, the exact form, and a face defined on its own"
spec: ["7.9"]
class: reader
root: root.network.yaml
expect:
  errors: []
```

<a name="ears"></a>

## Ears

**Example** · reader · [6.2](../yaml-spec.md#face-fields), [6.7](../yaml-spec.md#ears), [8](../yaml-spec.md#overwriting-a-model)

Rack gear writes what is on its ears: a layout on each side, with a port on one; the ears are a field of the front face and are inherited with it.

**Expected outcome** Accept. Keep the USB port and power button on the left ear and the logo and label on the right.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
  usb: { connector: usb-a }
models:
  nas:
    mount: 19in
    size: { units: 2 }
    ports:
      lan1: { type: rj }
      usb1: { type: usb }
    faces:
      front:
        ears:
          left:
            column: { gap: 3, items: [usb1, { button: { id: power, shape: round } }] }
          right: [{ logo: Acme }, { label: "{model}" }]
        layout: [lan1]
  nas-black:
    extends: nas
    faces:
      front: { finish: black }
```

### `case.yaml`

```yaml
title: "Rack gear writes what is on its ears: a layout on each side, with a port on one; the ears are a field of the front face and are inherited with it"
spec: ["6.2", "6.7", "8"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#models/nas:
        faces:
          front:
            form: layout
            settings:
              ears:
                left: { column: { gap: 3, items: [usb1, { button: { id: power, shape: round } }] } }
                right: [{ logo: Acme }, { label: nas }]
      root.network.yaml#models/nas-black:
        faces:
          front:
            settings:
              finish: black
              ears:
                left: { column: { gap: 3, items: [usb1, { button: { id: power, shape: round } }] } }
                right: [{ logo: Acme }, { label: nas-black }]
```

<a name="face-by-reference-repainted"></a>

## Face by reference repainted

**Example** · reader · [8](../yaml-spec.md#overwriting-a-model), [3.2](../yaml-spec.md#substitution)

An inherited face written by reference is repainted, and prints the derived name.

**Expected outcome** Accept. Keep the base face white and give the office model its own black face.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
faces:
  plain:
    finish: white
    layout:
      - label: "{name}"
      - p1
models:
  base:
    name: Base
    ports: { p1: { type: rj } }
    faces: { front: plain }
  office:
    extends: base
    name: Office
    faces:
      front: { finish: black }
```

### `case.yaml`

```yaml
title: "An inherited face written by reference is repainted, and prints the derived name"
spec: ["8", "3.2"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#models/base:
        faces: { front: { settings: { finish: white }, form: layout, content: [{ label: Base }, p1] } }
      root.network.yaml#models/office:
        faces: { front: { settings: { finish: black }, form: layout, content: [{ label: Office }, p1] } }
```

<a name="face-defaults"></a>

## Face defaults

**Example** · reader · [6.2](../yaml-spec.md#face-fields), [8](../yaml-spec.md#overwriting-a-model)

A face's defaults are kept with its settings, merge through extends, and are the rear's own when the rear writes them.

**Expected outcome** Accept. Keep the base container gap at zero and apply derived settings only to the derived face.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  base:
    ports: { p1: { type: rj }, p2: { type: rj, side: rear } }
    faces:
      front:
        defaults:
          container: { gap: 0 }
          port: { label-position: none }
          pattern: { margin: 0 }
        layout: [p1]
      rear:
        defaults: {}
        layout: [p2]
  derived:
    extends: base
    faces:
      front:
        defaults:
          container: { gap: 1, align: start }
          label: { height: 3 }
```

### `case.yaml`

```yaml
title: "A face's defaults are kept with its settings, merge through extends, and are the rear's own when the rear writes them"
spec: ["6.2", "8"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      "root.network.yaml#models/base":
        faces:
          front: { settings: { defaults: { container: { gap: 0 }, port: { label-position: none }, pattern: { margin: 0 } } } }
          rear: { settings: { defaults: {} } }
      "root.network.yaml#models/derived":
        faces:
          front: { settings: { defaults: { container: { gap: 1, align: start }, port: { label-position: none }, pattern: { margin: 0 }, label: { height: 3 } } } }
```

<a name="passthrough"></a>

## Passthrough

**Example** · reader · [5.5](../yaml-spec.md#connections-inside-a-device)

Pairs, groups and equal ranges joined pairwise.

**Expected outcome** Accept. Pair `1` with `r1`, `2` with `r2` and `3` with `r3`. Keep the separate `a` to `b` pair.

### `root.network.yaml`

```yaml
network: 1
types:
  jack: { connector: rj45 }
models:
  panel:
    role: panel
    ports:
      1..3: { type: jack }
      r1..3: { type: jack, side: rear }
      a: { type: jack }
      b: { type: jack }
    passthrough:
      - [1..3, r1..3]
      - [a, b]
```

### `case.yaml`

```yaml
title: "Pairs, groups and equal ranges joined pairwise"
spec: ["5.5"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#models/panel:
        passthrough: [["1", r1], ["2", r2], ["3", r3], [a, b]]
```

<a name="placeholder-number"></a>

## Placeholder number

**Example** · reader · [3.2](../yaml-spec.md#substitution)

{n} is the number at the end of the id, with an offset and a width.

**Expected outcome** Accept. Label `ether20` as `20` and give it the native name `Gi1/0/01`. End the range at `ether23`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  m:
    ports:
      ether20..23: { type: rj, label: "{n}", native: "Gi1/0/{n-19:02}", group: "{id}" }
      port01..03: { type: rj, label: "{{{id}}}" }
```

### `case.yaml`

```yaml
title: "{n} is the number at the end of the id, with an offset and a width"
spec: ["3.2"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#models/m:
        ports:
          ether20: { label: "20", native: "Gi1/0/01", group: ether20 }
          ether23: { label: "23", native: "Gi1/0/04" }
          ether19: null
          port01: { label: "{port01}" }
          port03: { label: "{port03}" }
          port1: null
```

<a name="server-template"></a>

## Server template

**Example** · reader · [6.3](../yaml-spec.md#template-server), [8](../yaml-spec.md#overwriting-a-model)

A server template on each face: its keys are the face's content, one unit through `extends`, with `{name}` filled in the derived model.

**Expected outcome** Accept. Keep the front drive plan for `acme/r2` as eight bays in two rows.

### `root.network.yaml`

```yaml
network: 1
models:
  acme/r2:
    name: Acme R2
    role: server
    mount: 19in
    size: { units: 2 }
    ports:
      bmc: { type: rj, side: rear }
      eth0..1: { type: rj, side: rear }
      sfp1..2: { type: sfp, side: rear }
      psu1..2: { type: c14, side: rear }
    faces:
      front: { template: server, style: dell, drives: { count: 8, rows: 2, size: 2.5 }, bezel: true }
      rear:
        template: server
        motherboard: { network: [eth0..1], management: bmc, display: vga }
        cards: [{ ports: [sfp1..2], label: SFP }, blank]
        power-supplies: [psu1..2]
        psu-layout: stack
  acme/r2-black:
    extends: acme/r2
    name: Acme R2 black
    faces:
      front: { finish: black, template: server, preset: hp-2u, label: "{name}" }
types:
  rj: { connector: rj45 }
  sfp: { cage: sfp+ }
  c14: { connector: c14 }
```

### `case.yaml`

```yaml
title: "A server template on each face: its keys are the face's content, one unit through `extends`, with `{name}` filled in the derived model"
spec: ["6.3", "8"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#models/acme/r2:
        faces:
          front: { settings: {}, form: template, content: { template: server, style: dell, drives: { count: 8, rows: 2, size: 2.5 }, bezel: true } }
          rear:
            settings: {}
            form: template
            content:
              template: server
              motherboard: { network: [eth0..1], management: bmc, display: vga }
              cards: [{ ports: [sfp1..2], label: SFP }, blank]
              power-supplies: [psu1..2]
              psu-layout: stack
      root.network.yaml#models/acme/r2-black:
        faces:
          front: { settings: { finish: black }, form: template, content: { template: server, preset: hp-2u, label: Acme R2 black } }
```

<a name="aliases"></a>

## Aliases

**Edge case** · reader · [4.4](../yaml-spec.md#resolving-a-reference)

An id is tried before an alias.

**Expected outcome** Accept. Resolve `a` to `acme/edge-24` and `b` to `other`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  acme/edge-24: { aliases: [EDGE-24G, other], ports: { p1: { type: rj } } }
  other: { ports: { p1: { type: rj } } }
devices:
  a: { model: EDGE-24G }
  b: { model: other }
```

### `case.yaml`

```yaml
title: "An id is tried before an alias"
spec: ["4.4"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#devices/a: { model: root.network.yaml#models/acme/edge-24 }
      root.network.yaml#devices/b: { model: root.network.yaml#models/other }
```

<a name="face-other-form"></a>

## Face other form

**Edge case** · reader · [8](../yaml-spec.md#overwriting-a-model)

Writing another form replaces the inherited content whole; settings still merge.

**Expected outcome** Accept. Keep the white finish and replace the layout with exact coordinates for `p1` at (1, 2).

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
faces:
  plain:
    finish: white
    layout:
      - label: "{name}"
      - p1
models:
  base:
    name: Base
    ports: { p1: { type: rj } }
    faces: { front: plain }
  redrawn:
    extends: base
    faces:
      front:
        exact:
          ports: { p1: { x: 1, y: 2 } }
```

### `case.yaml`

```yaml
title: "Writing another form replaces the inherited content whole; settings still merge"
spec: ["8"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#models/redrawn:
        faces: { front: { settings: { finish: white }, form: exact, content: { ports: { p1: { x: 1, y: 2 } } } } }
```

<a name="face-removed"></a>

## Face removed

**Edge case** · reader · [8](../yaml-spec.md#overwriting-a-model)

A face set to null is removed.

**Expected outcome** Accept. The derived model `bare` has no front face.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
faces:
  plain:
    finish: white
    layout:
      - label: "{name}"
      - p1
models:
  base:
    name: Base
    ports: { p1: { type: rj } }
    faces: { front: plain }
  bare:
    extends: base
    faces:
      front: null
```

### `case.yaml`

```yaml
title: "A face set to null is removed"
spec: ["8"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#models/bare:
        faces: { front: null }
```

<a name="inherited-type-scope"></a>

## Inherited type scope

**Edge case** · reader · [4.5](../yaml-spec.md#a-file-is-closed), [8](../yaml-spec.md#overwriting-a-model)

An inherited type keeps the meaning it had in the file that wrote it.

**Expected outcome** Accept. The inherited port `up` keeps the optical type defined by the library.

### `root.network.yaml`

```yaml
network: 1
imports:
  - ./lib.network.yaml
types:
  optical: { name: Mine, cage: sfp28 }
models:
  derived: { extends: base }
```

### `lib.network.yaml`

```yaml
network: 1
types:
  optical: { name: Theirs, cage: sfp+ }
models:
  base: { ports: { up: { type: optical } } }
```

### `case.yaml`

```yaml
title: "An inherited type keeps the meaning it had in the file that wrote it"
spec: ["4.5", "8"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#models/derived:
        ports: { up: { type: lib.network.yaml#types/optical } }
```

<a name="range-override"></a>

## Range override

**Edge case** · reader · [3.2](../yaml-spec.md#substitution), [8](../yaml-spec.md#overwriting-a-model)

A single port of an inherited range is overridden by id; a range may override too.

**Expected outcome** Accept. Remove `sfp2` only from the derived model and set `ether24` to `poe: bt` there. Leave the base intact.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
  sfpp: { cage: sfp+ }
models:
  base:
    ports:
      ether1..24: { type: rj, label: "{n}" }
      sfp1..2: { type: sfpp, label: "SFP+ {n}" }
  office:
    extends: base
    ports:
      sfp2: null
      ether24: { poe: bt }
      ether1..8: { group: Desks }
```

### `case.yaml`

```yaml
title: "A single port of an inherited range is overridden by id; a range may override too"
spec: ["3.2", "8"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#models/office:
        chain: [root.network.yaml#models/office, root.network.yaml#models/base]
        ports:
          sfp2: null
          sfp1: { type: root.network.yaml#types/sfpp, label: "SFP+ 1" }
          ether24: { type: root.network.yaml#types/rj, label: "24", poe: bt }
          ether3: { type: root.network.yaml#types/rj, label: "3", group: Desks }
          ether9: { type: root.network.yaml#types/rj, label: "9", group: null }
      root.network.yaml#models/base:
        ports:
          sfp2: { type: root.network.yaml#types/sfpp, label: "SFP+ 2" }
          ether24: { label: "24", poe: null }
```

<a name="bad-range"></a>

## Bad range

**Error case** · reader · [3.2](../yaml-spec.md#substitution)

The range `ether8..1` counts down. A port range must run from the lower suffix to the higher one.

**Expected outcome** Reject with `bad-range`. Report at `root.network.yaml`, `line 7`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  m:
    ports:
      ether8..1: { type: rj }
```

### `case.yaml`

```yaml
title: "The first number of a range may not be greater than the last"
spec: ["3.2"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: bad-range, file: root.network.yaml, line: 7 }
```

<a name="body-settings-refused"></a>

## Body settings refused

**Error case** · reader · [6.6](../yaml-spec.md#body)

A body map is refused with an unknown key, a type that is not a name, a negative or non-numeric radius, and an edge the format does not have.

**Expected outcome** Reject with `unknown-key`, `wrong-shape`. Match all 6 errors.

### `root.network.yaml`

```yaml
network: 1
models:
  a:
    faces:
      body:
        radius: 4
  b:
    faces:
      body: { type: "Big Laptop" }
  c:
    faces:
      body: { corner-radius: -2 }
  d:
    faces:
      body: { corner-radius: round }
  e:
    faces:
      body: { edge-profile: wavy }
  f:
    faces:
      body: [laptop]
```

### `case.yaml`

```yaml
title: "A body map is refused with an unknown key, a type that is not a name, a negative or non-numeric radius, and an edge the format does not have"
spec: ["6.6"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unknown-key, file: root.network.yaml, line: 6, at: [models, a, faces, body, radius] }
    - { code: wrong-shape, file: root.network.yaml, line: 9, at: [models, b, faces, body, type] }
    - { code: wrong-shape, file: root.network.yaml, line: 12, at: [models, c, faces, body, corner-radius] }
    - { code: wrong-shape, file: root.network.yaml, line: 15, at: [models, d, faces, body, corner-radius] }
    - { code: wrong-shape, file: root.network.yaml, line: 18, at: [models, e, faces, body, edge-profile] }
    - { code: wrong-shape, file: root.network.yaml, line: 21, at: [models, f, faces, body] }
```

<a name="cutout-settings-refused"></a>

## Cutout settings refused

**Error case** · reader · [7.9](../yaml-spec.md#cutouts), [7.10](../yaml-spec.md#assemblies)

The newer cutout settings are refused when out of range: orientation, offsets, alternate counts, phase, ends, clip, sequence items, ring counts, region shapes, and an assembly's vent.

**Expected outcome** Reject with `bad-cutout`. Match all 22 errors.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  box:
    ports: { p1: { type: rj } }
    faces:
      front:
        layout:
          - p1
          - mask: { mask: { pattern: { preset: hex-grid, orientation: sideways } } }
          - mask: { mask: { pattern: { preset: round-inline, orientation: pointy } } }
          - mask: { mask: { pattern: { preset: hex-grid, column-offset: 2 } } }
          - mask: { mask: { pattern: { preset: hex-grid, alternate-columns: 2 } } }
          - mask: { mask: { pattern: { preset: hex-grid, phase-x: -0.5 } } }
          - mask: { mask: { pattern: { preset: hex-grid, ends: square } } }
          - mask: { mask: { pattern: { preset: horizontal-slots, ends: pointed } } }
          - mask: { mask: { pattern: { preset: square-grid, clip: yes } } }
          - mask: { mask: { pattern: { preset: sequence, items: [] } } }
          - mask: { mask: { pattern: { preset: sequence, items: [{ shape: circle }] } } }
          - mask: { mask: { pattern: { preset: sequence, pitch: 0 } } }
          - mask: { mask: { pattern: { preset: arc-slots, rings: 0 } } }
          - mask: { mask: { pattern: { preset: arc-slots, gap: -1 } } }
          - mask: { mask: { pattern: { preset: arc-slots, size: 2 } } }
          - mask: { mask: { pattern: { preset: slash, size: 2 } } }
          - mask: { mask: { pattern: hex-grid, shape: square } }
          - mask: { mask: { pattern: hex-grid, shape: { ring: { outer: 10, inner: 10 } } } }
          - mask: { mask: { pattern: hex-grid, shape: { ring: { outer: 10 } } } }
          - cutout-sequence: { mask: { pattern: { preset: chevron } } }
          - mask: { mask: { pattern: { preset: hex-grid, columns: 10001 } } }
          - psu-module: { width: 100, height: 40, vent: { preset: honeycomb } }
          - drive-bay: { width: 100, height: 26, vent: { preset: square-grid, length: 3 } }
```

### `case.yaml`

```yaml
title: "The newer cutout settings are refused when out of range: orientation, offsets, alternate counts, phase, ends, clip, sequence items, ring counts, region shapes, and an assembly's vent"
spec: ["7.9", "7.10"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: bad-cutout, file: root.network.yaml, line: 11 }
    - { code: bad-cutout, file: root.network.yaml, line: 12 }
    - { code: bad-cutout, file: root.network.yaml, line: 13 }
    - { code: bad-cutout, file: root.network.yaml, line: 14 }
    - { code: bad-cutout, file: root.network.yaml, line: 15 }
    - { code: bad-cutout, file: root.network.yaml, line: 16 }
    - { code: bad-cutout, file: root.network.yaml, line: 17 }
    - { code: bad-cutout, file: root.network.yaml, line: 18 }
    - { code: bad-cutout, file: root.network.yaml, line: 19 }
    - { code: bad-cutout, file: root.network.yaml, line: 20 }
    - { code: bad-cutout, file: root.network.yaml, line: 21 }
    - { code: bad-cutout, file: root.network.yaml, line: 22 }
    - { code: bad-cutout, file: root.network.yaml, line: 23 }
    - { code: bad-cutout, file: root.network.yaml, line: 24 }
    - { code: bad-cutout, file: root.network.yaml, line: 25 }
    - { code: bad-cutout, file: root.network.yaml, line: 26 }
    - { code: bad-cutout, file: root.network.yaml, line: 27 }
    - { code: bad-cutout, file: root.network.yaml, line: 28 }
    - { code: bad-cutout, file: root.network.yaml, line: 29 }
    - { code: bad-cutout, file: root.network.yaml, line: 30 }
    - { code: bad-cutout, file: root.network.yaml, line: 31 }
    - { code: bad-cutout, file: root.network.yaml, line: 32 }
```

<a name="cutout-short-form-refused"></a>

## Cutout short form refused

**Error case** · reader · [7.9](../yaml-spec.md#cutouts)

The short form of a cutout is checked as its mask is; a cutout does not write the mask's keys in both places.

**Expected outcome** Reject with `bad-cutout`, `missing-key`, `unknown-key`. Match all 6 errors.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  box:
    ports: { p1: { type: rj } }
    faces:
      front:
        layout:
          - p1
          - cutout-chevron: { width: 96, pattern: { size: 3 } }
          - cutout-chevron: { width: 96, pattern: { length: 4 }, mask: { depth: 1 } }
          - mask: { width: 30, pattern: zigzag }
          - mask: { width: 30, pattern: hex-grid, path: "M0 0H1V1Z" }
          - mask: { width: 30, depth: 1 }
          - fan: { grille: { pattern: { preset: hex-grid, gapX: 1 } } }
```

### `case.yaml`

```yaml
title: "The short form of a cutout is checked as its mask is; a cutout does not write the mask's keys in both places"
spec: ["7.9"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: bad-cutout, file: root.network.yaml, line: 11 }
    - { code: bad-cutout, file: root.network.yaml, line: 12 }
    - { code: bad-cutout, file: root.network.yaml, line: 13 }
    - { code: bad-cutout, file: root.network.yaml, line: 14 }
    - { code: missing-key, file: root.network.yaml, line: 15 }
    - { code: unknown-key, file: root.network.yaml, line: 16 }
```

<a name="cutouts-refused"></a>

## Cutouts refused

**Error case** · reader · [7.9](../yaml-spec.md#cutouts)

A cutout is refused for an unknown pattern, a setting the pattern does not take, a bad count or measurement, two shapes, and a pattern that contradicts its part.

**Expected outcome** Reject with `bad-cutout`, `missing-key`, `unknown-key`. Match all 13 errors.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  box:
    ports: { p1: { type: rj } }
    faces:
      front:
        layout:
          - p1
          - mask: { mask: { pattern: { preset: zigzag } } }
          - mask: { mask: { pattern: { preset: round-inline, length: 4 } } }
          - mask: { mask: { pattern: { preset: square-grid, columns: 2.5 } } }
          - mask: { mask: { pattern: { preset: square-grid, size: 0 } } }
          - mask: { mask: { pattern: { preset: hex-grid, row-offset: 1.5 } } }
          - mask: { mask: { pattern: hex-grid, path: "M0 0H1V1Z" } }
          - mask: { mask: { pattern: { size: 2 } } }
          - mask: { mask: { pattern: { preset: hex-grid, gapX: 2 } } }
          - cutout-chevron: { mask: { pattern: { preset: hex-grid } } }
          - cutout-waves: { width: 20 }
          - mask: { mask: { pattern: hex-grid, rotation: 45 } }
          - mask: { mask: { pattern: hex-grid, view-box: { x: 0, y: 0, width: 1, height: 1 } } }
          - mask: { mask: { depth: 1 } }
```

### `case.yaml`

```yaml
title: "A cutout is refused for an unknown pattern, a setting the pattern does not take, a bad count or measurement, two shapes, and a pattern that contradicts its part"
spec: ["7.9"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: bad-cutout, file: root.network.yaml, line: 11 }
    - { code: bad-cutout, file: root.network.yaml, line: 12 }
    - { code: bad-cutout, file: root.network.yaml, line: 13 }
    - { code: bad-cutout, file: root.network.yaml, line: 14 }
    - { code: bad-cutout, file: root.network.yaml, line: 15 }
    - { code: bad-cutout, file: root.network.yaml, line: 16 }
    - { code: missing-key, file: root.network.yaml, line: 17 }
    - { code: unknown-key, file: root.network.yaml, line: 18 }
    - { code: bad-cutout, file: root.network.yaml, line: 19 }
    - { code: bad-cutout, file: root.network.yaml, line: 20 }
    - { code: bad-cutout, file: root.network.yaml, line: 21 }
    - { code: bad-cutout, file: root.network.yaml, line: 22 }
    - { code: missing-key, file: root.network.yaml, line: 23 }
```

<a name="ears-refused"></a>

## Ears refused

**Error case** · reader · [6.7](../yaml-spec.md#ears)

Ears are refused on a rear face, as something other than a map, with a side other than left and right, and with a side that is not a layout.

**Expected outcome** Reject with `unknown-key`, `wrong-shape`. Match all 4 errors.

### `root.network.yaml`

```yaml
network: 1
models:
  a:
    mount: 19in
    faces:
      rear:
        ears: { left: [] }
  b:
    mount: 19in
    faces:
      front:
        ears: [left]
  c:
    mount: 19in
    faces:
      front:
        ears: { middle: [] }
  d:
    mount: 19in
    faces:
      front:
        ears: { left: 3 }
```

### `case.yaml`

```yaml
title: "Ears are refused on a rear face, as something other than a map, with a side other than left and right, and with a side that is not a layout"
spec: ["6.7"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unknown-key, file: root.network.yaml, line: 7, at: [models, a, faces, rear, ears] }
    - { code: wrong-shape, file: root.network.yaml, line: 12, at: [models, b, faces, front, ears] }
    - { code: unknown-key, file: root.network.yaml, line: 17, at: [models, c, faces, front, ears, middle] }
    - { code: wrong-shape, file: root.network.yaml, line: 22, at: [models, d, faces, front, ears, left] }
```

<a name="extends-cycle"></a>

## Extends cycle

**Error case** · reader · [8](../yaml-spec.md#overwriting-a-model)

extends may not form a cycle; reported once, at the member whose id comes first.

**Expected outcome** Reject with `extends-cycle`. Report at `root.network.yaml`, `line 4`, `models.a`.

### `root.network.yaml`

```yaml
network: 1
models:
  b: { extends: a }
  a: { extends: b }
```

### `case.yaml`

```yaml
title: "extends may not form a cycle; reported once, at the member whose id comes first"
spec: ["8"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: extends-cycle, file: root.network.yaml, line: 4, at: [models, a] }
```

<a name="face-defaults-refused"></a>

## Face defaults refused

**Error case** · reader · [6.2](../yaml-spec.md#face-fields)

Defaults are maps of settings; a container default is a gap, justify or align; a port default does not say where or what a port is; a pattern default is a setting every pattern shares.

**Expected outcome** Reject with `wrong-shape`, `unknown-key`, `bad-cutout`. Match all 6 errors.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  a:
    ports: { p1: { type: rj } }
    faces:
      front: { defaults: [gap], layout: [p1] }
  b:
    ports: { p1: { type: rj } }
    faces:
      front: { defaults: { container: 0 }, layout: [p1] }
  c:
    ports: { p1: { type: rj } }
    faces:
      front: { defaults: { container: { padding: 2 } }, layout: [p1] }
  d:
    ports: { p1: { type: rj } }
    faces:
      front: { defaults: { port: { cell: [0, 0] } }, layout: [p1] }
  e:
    ports: { p1: { type: rj } }
    faces:
      front: { defaults: { pattern: { size: 3 } }, layout: [p1] }
  f:
    ports: { p1: { type: rj } }
    faces:
      front: { defaults: { pattern: { margin: -1 } }, layout: [p1] }
```

### `case.yaml`

```yaml
title: "Defaults are maps of settings; a container default is a gap, justify or align; a port default does not say where or what a port is; a pattern default is a setting every pattern shares"
spec: ["6.2"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: wrong-shape, file: root.network.yaml, line: 8 }
    - { code: wrong-shape, file: root.network.yaml, line: 12 }
    - { code: unknown-key, file: root.network.yaml, line: 16 }
    - { code: unknown-key, file: root.network.yaml, line: 20 }
    - { code: unknown-key, file: root.network.yaml, line: 24 }
    - { code: bad-cutout, file: root.network.yaml, line: 28 }
```

<a name="overlapping-range"></a>

## Overlapping range

**Error case** · reader · [3.2](../yaml-spec.md#substitution)

Two keys in one map that give the same port.

**Expected outcome** Reject with `overlapping-range`. Report at `root.network.yaml`, `line 8`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  m:
    ports:
      ether1..8: { type: rj }
      ether8: { type: rj }
```

### `case.yaml`

```yaml
title: "Two keys in one map that give the same port"
spec: ["3.2"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: overlapping-range, file: root.network.yaml, line: 8 }
```

<a name="part-ports-refused"></a>

## Part ports refused

**Error case** · reader · [7.7](../yaml-spec.md#your-own-parts)

A part's `ports` is a list of different names on a container part; a part with `kind` holds none; cutouts in a part are checked.

**Expected outcome** Reject with `wrong-shape`, `duplicate-id`, `bad-cutout`. Match all 4 errors.

### `root.network.yaml`

```yaml
network: 1
parts:
  a: { kind: logo, ports: [inlet] }
  b: { ports: inlet, row: [inlet] }
  c: { ports: [inlet, inlet], row: [inlet] }
  d: { kind: cutout-hex-grid, pattern: { length: 2 } }
  ok: { ports: [inlet], row: [fan, inlet] }
```

### `case.yaml`

```yaml
title: "A part's `ports` is a list of different names on a container part; a part with `kind` holds none; cutouts in a part are checked"
spec: ["7.7"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: wrong-shape, file: root.network.yaml, line: 3 }
    - { code: wrong-shape, file: root.network.yaml, line: 4 }
    - { code: duplicate-id, file: root.network.yaml, line: 5 }
    - { code: bad-cutout, file: root.network.yaml, line: 6 }
```

<a name="passthrough-port-twice"></a>

## Passthrough port twice

**Error case** · reader · [5.5](../yaml-spec.md#connections-inside-a-device)

A port is in at most one passthrough entry.

**Expected outcome** Reject with `port-joined-twice`. Report at `root.network.yaml`.

### `root.network.yaml`

```yaml
network: 1
types:
  jack: { connector: rj45 }
models:
  panel:
    role: panel
    ports:
      1..3: { type: jack }
      r1..3: { type: jack, side: rear }
      a: { type: jack }
      b: { type: jack }
    passthrough:
      - [a, b]
      - [a, "1"]
```

### `case.yaml`

```yaml
title: "A port is in at most one passthrough entry"
spec: ["5.5"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: port-joined-twice, file: root.network.yaml }
```

<a name="passthrough-uneven-ranges"></a>

## Passthrough uneven ranges

**Error case** · reader · [5.5](../yaml-spec.md#connections-inside-a-device)

Ranges in one passthrough entry must have the same length.

**Expected outcome** Reject with `bad-range`. Report at `root.network.yaml`.

### `root.network.yaml`

```yaml
network: 1
types:
  jack: { connector: rj45 }
models:
  panel:
    role: panel
    ports:
      1..3: { type: jack }
      r1..3: { type: jack, side: rear }
      a: { type: jack }
      b: { type: jack }
    passthrough:
      - [1..3, r1..2]
```

### `case.yaml`

```yaml
title: "Ranges in one passthrough entry must have the same length"
spec: ["5.5"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: bad-range, file: root.network.yaml }
```

<a name="passthrough-unknown-port"></a>

## Passthrough unknown port

**Error case** · reader · [5.5](../yaml-spec.md#connections-inside-a-device)

passthrough names a port the model does not have.

**Expected outcome** Reject with `unknown-port`. Report at `root.network.yaml`, `models.panel.passthrough`.

### `root.network.yaml`

```yaml
network: 1
types:
  jack: { connector: rj45 }
models:
  panel:
    role: panel
    ports:
      1..3: { type: jack }
      r1..3: { type: jack, side: rear }
      a: { type: jack }
      b: { type: jack }
    passthrough:
      - [a, z]
```

### `case.yaml`

```yaml
title: "passthrough names a port the model does not have"
spec: ["5.5"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unknown-port, file: root.network.yaml, at: [models, panel, passthrough] }
```

<a name="port-needs-type"></a>

## Port needs type

**Error case** · reader · [5.1](../yaml-spec.md#ports)

A new port needs a type.

**Expected outcome** Reject with `missing-key`. Report at `root.network.yaml`, `line 5`, `models.m.ports.p1`.

### `root.network.yaml`

```yaml
network: 1
models:
  m:
    ports:
      p1: { label: "1" }
```

### `case.yaml`

```yaml
title: "A new port needs a type"
spec: ["5.1"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: missing-key, file: root.network.yaml, line: 5, at: [models, m, ports, p1] }
```

<a name="remove-missing-port"></a>

## Remove missing port

**Error case** · reader · [8](../yaml-spec.md#overwriting-a-model)

Removing a port the base does not have is an error.

**Expected outcome** Reject with `remove-missing-port`. Report at `root.network.yaml`, `line 13`, `models.office.ports.sfp9`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
  sfpp: { cage: sfp+ }
models:
  base:
    ports:
      ether1..24: { type: rj, label: "{n}" }
      sfp1..2: { type: sfpp, label: "SFP+ {n}" }
  office:
    extends: base
    ports:
      sfp9: null
```

### `case.yaml`

```yaml
title: "Removing a port the base does not have is an error"
spec: ["8"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: remove-missing-port, file: root.network.yaml, line: 13, at: [models, office, ports, sfp9] }
```

<a name="server-template-refused"></a>

## Server template refused

**Error case** · reader · [6.3](../yaml-spec.md#template-server)

The server template refuses another template, an unknown style or preset, a preset with a style, bays that cannot be, keys of the other face, a shield laid out two ways, a face field it keeps, a card with no ports, a layout for ATX supplies, and its keys without `template`.

**Expected outcome** Reject with `wrong-shape`, `unknown-key`, `not-with-template`, `missing-key`. Match all 13 errors.

### `root.network.yaml`

```yaml
network: 1
models:
  a:
    faces:
      front: { template: blade }
  b:
    faces:
      front: { template: server, style: lenovo, preset: dell-7u }
  c:
    faces:
      front: { template: server, drives: { count: 2, rows: 3, size: 5.25 } }
  d:
    faces:
      rear: { template: server, drives: 4, motherboard: { layout: [eth0], network: [eth1] } }
  e:
    faces:
      front: { template: server, cards: [blank], padding: 4 }
  f:
    faces:
      rear: { template: server, cards: [{ label: NIC }], power-supply-type: atx, psu-layout: row }
  g:
    faces:
      front: { drives: 4 }
```

### `case.yaml`

```yaml
title: "The server template refuses another template, an unknown style or preset, a preset with a style, bays that cannot be, keys of the other face, a shield laid out two ways, a face field it keeps, a card with no ports, a layout for ATX supplies, and its keys without `template`"
spec: ["6.3"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: wrong-shape, file: root.network.yaml, line: 5, at: [models, a, faces, front, template] }
    - { code: wrong-shape, file: root.network.yaml, line: 8, at: [models, b, faces, front, style] }
    - { code: wrong-shape, file: root.network.yaml, line: 8, at: [models, b, faces, front, preset] }
    - { code: wrong-shape, file: root.network.yaml, line: 8, at: [models, b, faces, front, preset] }
    - { code: wrong-shape, file: root.network.yaml, line: 11, at: [models, c, faces, front, drives, rows] }
    - { code: wrong-shape, file: root.network.yaml, line: 11, at: [models, c, faces, front, drives, size] }
    - { code: unknown-key, file: root.network.yaml, line: 14, at: [models, d, faces, rear, drives] }
    - { code: wrong-shape, file: root.network.yaml, line: 14, at: [models, d, faces, rear, motherboard, network] }
    - { code: unknown-key, file: root.network.yaml, line: 17, at: [models, e, faces, front, cards] }
    - { code: not-with-template, file: root.network.yaml, line: 17, at: [models, e, faces, front, padding] }
    - { code: missing-key, file: root.network.yaml, line: 20, at: [models, f, faces, rear, cards, 0] }
    - { code: wrong-shape, file: root.network.yaml, line: 20, at: [models, f, faces, rear, psu-layout] }
    - { code: unknown-key, file: root.network.yaml, line: 23, at: [models, g, faces, front, drives] }
```

<a name="unknown-placeholder"></a>

## Unknown placeholder

**Error case** · reader · [3.2](../yaml-spec.md#substitution)

A placeholder the format does not define is an error.

**Expected outcome** Reject with `unknown-placeholder`. Match all 2 errors.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  m:
    ports:
      ether1..2: { type: rj, label: "{colour}" }
```

### `case.yaml`

```yaml
title: "A placeholder the format does not define is an error"
spec: ["3.2"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unknown-placeholder, file: root.network.yaml, at: [models, m, ports, ether1..2, label] }
    - { code: unknown-placeholder, file: root.network.yaml, at: [models, m, ports, ether1..2, label] }
```
