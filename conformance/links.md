# Links

[Conformance suite](README.md)

<a name="cables-in-space"></a>

## Cables in space

**Example** · reader · [5.1](../yaml-spec.md#ports), [5.6](../yaml-spec.md#mounting-and-size), [9.3](../yaml-spec.md#racks), [10](../yaml-spec.md#links), [10.1](../yaml-spec.md#cable-types), [10.4](../yaml-spec.md#how-cables-are-drawn), [11.4](../yaml-spec.md#routes)

Cables in space: a socket's direction, a flat cable, a ring's depth, a loose end held out, a route with a length, a ring, a brush panel and a point.

**Expected outcome** Accept. Preserve the 250 mm device depth, the outlet direction and its 2 mm cable offset.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  sw:
    size: { units: 1, depth: 250 }
    ports:
      ether1..4: { type: rj, cable-direction: [0, -0.5, 1], cable-offset: 2 }
  srv: { size: { units: 2 }, ports: { r0: { type: rj, side: rear } } }
cable-types:
  flat: { ends: [rj45, rj45], cross-section: flat, width: 6, thickness: 1.4, roll: 15, bend-radius: 60, min-bend-radius: 12 }
racks:
  main:
    type: open-rack
    units: 5
    panels: { brush-3: { u: 3, type: brush } }
    rings: { left-4: { side: left, u: 4, z: 60 } }
devices:
  s: { model: sw, in: main, u: 5 }
  t: { model: sw, in: main, u: 4 }
  h: { model: srv, in: main, u: 1 }
links:
  ringed:   { ends: [s/ether1, t/ether1], cable: flat }
  crossing: { ends: [s/ether2, h/r0], cable: flat }
  spare:    { ends: [s/ether3, { loose: 120, z: 40 }], cable: flat }
scenes:
  front:
    layout: [main]
    routes:
      ringed:   { via: [main/left-4, { x: 400, y: 60, z: 70 }], length: 300 }
      crossing: { via: [main/brush-3], slack: 60 }
```

### `case.yaml`

```yaml
title: "Cables in space: a socket's direction, a flat cable, a ring's depth, a loose end held out, a route with a length, a ring, a brush panel and a point"
spec: ["5.1", "5.6", "9.3", "10", "10.1", "10.4", "11.4"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#models/sw:
        fields: { size: { units: 1, depth: 250 } }
        ports:
          ether1: { type: root.network.yaml#types/rj, cable-direction: [0, -0.5, 1], cable-offset: 2 }
      root.network.yaml#cable-types/flat:
        fields: { cross-section: flat, width: 6, thickness: 1.4, roll: 15, bend-radius: 60, min-bend-radius: 12 }
      root.network.yaml#racks/main:
        fields: { rings: { left-4: { side: left, u: 4, z: 60 } } }
      root.network.yaml#links/spare:
        ends:
          - { device: root.network.yaml#devices/s, port: ether3 }
          - { loose: 120, z: 40 }
      root.network.yaml#scenes/front:
        routes:
          root.network.yaml#links/ringed: { length: 300 }
        vias:
          root.network.yaml#links/ringed:
            - { rack: root.network.yaml#racks/main, part: left-4, kind: ring }
            - { x: 400, y: 60, z: 70 }
          root.network.yaml#links/crossing:
            - { rack: root.network.yaml#racks/main, part: brush-3, kind: panel }
```

<a name="ends"></a>

## Ends

**Example** · reader · [10](../yaml-spec.md#links)

Two ends, a cable, and the other fields.

**Expected outcome** Accept. Connect `a/ether1` to `b/ether2` with the blue 0.5 m cable of type `c6`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
  sfpp: { cage: sfp+ }
modules:
  rj10: { fits: [sfp+], type: rj }
models:
  sw: { ports: { ether1..4: { type: rj }, sfp1: { type: sfpp } } }
racks:
  main: { type: open-rack, units: 6, shelves: { tray: { u: 2 } } }
cable-types:
  c6: { ends: [rj45, rj45] }
devices:
  a: { model: sw }
  b: { model: sw }
links:
  up: { ends: [a/ether1, b/ether2], cable: c6, color: blue, length: 0.5 }
```

### `case.yaml`

```yaml
title: "Two ends, a cable, and the other fields"
spec: ["10"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#links/up:
        ends:
          - { device: root.network.yaml#devices/a, port: ether1 }
          - { device: root.network.yaml#devices/b, port: ether2 }
        cable: root.network.yaml#cable-types/c6
        fields: { color: blue, length: 0.5 }
```

<a name="imported-device"></a>

## Imported device

**Example** · reader · [4.5](../yaml-spec.md#a-file-is-closed), [10](../yaml-spec.md#links)

An end may be a port of a device from an import.

**Expected outcome** Accept. Resolve both endpoints of `riser` to the imported site’s devices.

### `root.network.yaml`

```yaml
network: 1
imports:
  - { name: site, path: ./site.network.yaml }
links:
  riser: { ends: [site:a/ether1, site:b/ether1] }
```

### `site.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
  sfpp: { cage: sfp+ }
modules:
  rj10: { fits: [sfp+], type: rj }
models:
  sw: { ports: { ether1..4: { type: rj }, sfp1: { type: sfpp } } }
racks:
  main: { type: open-rack, units: 6, shelves: { tray: { u: 2 } } }
cable-types:
  c6: { ends: [rj45, rj45] }
devices:
  a: { model: sw }
  b: { model: sw }
```

### `case.yaml`

```yaml
title: "An end may be a port of a device from an import"
spec: ["4.5", "10"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#links/riser:
        ends:
          - { device: site.network.yaml#devices/a, port: ether1 }
          - { device: site.network.yaml#devices/b, port: ether1 }
```

<a name="loose-end"></a>

## Loose end

**Edge case** · reader · [10](../yaml-spec.md#links)

One end hanging free.

**Expected outcome** Accept. Keep `a/ether1` at the connected end and `loose: 300` at the other.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
  sfpp: { cage: sfp+ }
modules:
  rj10: { fits: [sfp+], type: rj }
models:
  sw: { ports: { ether1..4: { type: rj }, sfp1: { type: sfpp } } }
racks:
  main: { type: open-rack, units: 6, shelves: { tray: { u: 2 } } }
cable-types:
  c6: { ends: [rj45, rj45] }
devices:
  a: { model: sw }
  b: { model: sw }
links:
  spare: { ends: [a/ether1, { loose: 300 }], cable: c6 }
```

### `case.yaml`

```yaml
title: "One end hanging free"
spec: ["10"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#links/spare:
        ends:
          - { device: root.network.yaml#devices/a, port: ether1 }
          - { loose: 300 }
```

<a name="cables-in-space-refused"></a>

## Cables in space refused

**Error case** · reader · [5.1](../yaml-spec.md#ports), [9.3](../yaml-spec.md#racks), [10](../yaml-spec.md#links), [10.1](../yaml-spec.md#cable-types), [10.4](../yaml-spec.md#how-cables-are-drawn), [11.4](../yaml-spec.md#routes)

Cables in space written wrong: a socket direction of no length, into the face or short; an offset, a ring's and a loose end's depth that are not numbers; a cross-section that is not round or flat; a flat cable of no thickness; a negative bend radius; a loose end of no length; a route of no length; a point without y, or with a key of its own; a stop that is not a ring or brush panel.

**Expected outcome** Reject with `wrong-shape`, `unknown-key`, `missing-key`, `unknown-rack-part`. Match all 17 errors.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  sw:
    ports:
      a: { type: rj, cable-direction: [0, 0, 0] }
      b: { type: rj, cable-direction: [0, 0, -1] }
      c: { type: rj, cable-direction: [1, 0] }
      d: { type: rj, cable-offset: far }
cable-types:
  odd: { ends: [rj45, rj45], cross-section: oval, thickness: 0, roll: left, bend-radius: -5 }
racks:
  main:
    type: open-rack
    units: 4
    panels: { vent-2: { u: 2, type: vent } }
    rings: { left-3: { side: left, u: 3, z: near } }
devices:
  s: { model: sw, in: main, u: 4 }
  t: { model: sw, in: main, u: 3 }
links:
  one:   { ends: [s/a, t/a], cable: odd }
  two:   { ends: [s/b, { loose: 0, z: high, out: 3 }], cable: odd }
  three: { ends: [s/c, t/c], cable: odd }
scenes:
  front:
    layout: [main]
    routes:
      one:   { via: [main/vent-2, main/right-9, { x: 10 }], length: 0 }
      three: { via: [{ x: 1, y: 2, w: 3 }] }
```

### `case.yaml`

```yaml
title: "Cables in space written wrong: a socket direction of no length, into the face or short; an offset, a ring's and a loose end's depth that are not numbers; a cross-section that is not round or flat; a flat cable of no thickness; a negative bend radius; a loose end of no length; a route of no length; a point without y, or with a key of its own; a stop that is not a ring or brush panel"
spec: ["5.1", "9.3", "10", "10.1", "10.4", "11.4"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: wrong-shape, file: root.network.yaml, line: 7, at: [models, sw, ports, a, cable-direction] }
    - { code: wrong-shape, file: root.network.yaml, line: 8, at: [models, sw, ports, b, cable-direction] }
    - { code: wrong-shape, file: root.network.yaml, line: 9, at: [models, sw, ports, c, cable-direction] }
    - { code: wrong-shape, file: root.network.yaml, line: 10, at: [models, sw, ports, d, cable-offset] }
    - { code: wrong-shape, file: root.network.yaml, line: 12, at: [cable-types, odd, cross-section] }
    - { code: wrong-shape, file: root.network.yaml, line: 12, at: [cable-types, odd, thickness] }
    - { code: wrong-shape, file: root.network.yaml, line: 12, at: [cable-types, odd, roll] }
    - { code: wrong-shape, file: root.network.yaml, line: 12, at: [cable-types, odd, bend-radius] }
    - { code: wrong-shape, file: root.network.yaml, line: 18, at: [racks, main, rings, left-3, z] }
    - { code: unknown-key, file: root.network.yaml, line: 24, at: [links, two, ends, "1", out] }
    - { code: wrong-shape, file: root.network.yaml, line: 24, at: [links, two, ends, "1", loose] }
    - { code: wrong-shape, file: root.network.yaml, line: 24, at: [links, two, ends, "1", z] }
    - { code: wrong-shape, file: root.network.yaml, line: 30, at: [scenes, front, routes, one, length] }
    - { code: missing-key, file: root.network.yaml, line: 30, at: [scenes, front, routes, one, via, "2"] }
    - { code: unknown-key, file: root.network.yaml, line: 31, at: [scenes, front, routes, three, via, "0", w] }
    - { code: unknown-rack-part, file: root.network.yaml, line: 30, at: [scenes, front, routes, one, via, "0"] }
    - { code: unknown-rack-part, file: root.network.yaml, line: 30, at: [scenes, front, routes, one, via, "1"] }
```

<a name="registered-length"></a>

## Registered length

**Error case** · reader · [11.4](../yaml-spec.md#routes)

The link says 2 m and its registered cord says 3 m. The 500 mm route controls only the drawing and cannot reconcile those measurements.

**Expected outcome** Reject with `cable-length-conflict`. Report at `root.network.yaml`, `line 7`, `links.wire.length`.

### `root.network.yaml`

```yaml
network: 1
types: {lan: {connector: rj45}}
cable-types: {patch: {ends: [rj45, rj45]}}
cable-assets: {cord: {cable: patch, length: 3}}
models: {sw: {ports: {p: {type: lan}}}}
devices: {a: {model: sw}, b: {model: sw}}
links: {wire: {asset: cord, ends: [a/p, b/p], length: 2}}
scenes: {view: {layout: [a, b], routes: {wire: {length: 500}}}}
```

### `case.yaml`

```yaml
title: "Compare physical metres without comparing scene millimetres"
spec: ["11.4"]
class: reader
root: root.network.yaml
expect:
  errors:
    - {code: cable-length-conflict, file: root.network.yaml, line: 7, at: [links, wire, length]}
```

<a name="three-ends"></a>

## Three ends

**Error case** · reader · [10](../yaml-spec.md#links)

A link has exactly two ends.

**Expected outcome** Reject with `wrong-shape`. Report at `root.network.yaml`, `line 17`, `links.up.ends`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
  sfpp: { cage: sfp+ }
modules:
  rj10: { fits: [sfp+], type: rj }
models:
  sw: { ports: { ether1..4: { type: rj }, sfp1: { type: sfpp } } }
racks:
  main: { type: open-rack, units: 6, shelves: { tray: { u: 2 } } }
cable-types:
  c6: { ends: [rj45, rj45] }
devices:
  a: { model: sw }
  b: { model: sw }
links:
  up: { ends: [a/ether1, b/ether1, b/ether2] }
```

### `case.yaml`

```yaml
title: "A link has exactly two ends"
spec: ["10"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: wrong-shape, file: root.network.yaml, line: 17, at: [links, up, ends] }
```

<a name="title-and-description"></a>

## Title and description

**Error case** · reader · [9.5](../yaml-spec.md#titles-and-descriptions), [10](../yaml-spec.md#links)

A link takes a title and a description.

**Expected outcome** Reject with `wrong-shape`. Report at `links.bad.title`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  sw: { ports: { ether1..4: { type: rj } } }
cable-types:
  c6: { ends: [rj45, rj45] }
devices:
  a: { model: sw }
  b: { model: sw }
links:
  up: { ends: [a/ether1, b/ether2], cable: c6, title: Uplink, description: "Replace with Cat 6A.\nSee ticket 4411." }
  bad: { ends: [a/ether3, b/ether3], title: }
```

### `case.yaml`

```yaml
title: "A link takes a title and a description"
spec: ["9.5", "10"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: wrong-shape, at: [links, bad, title] }
  surface:
    entries:
      root.network.yaml#links/up:
        cable: root.network.yaml#cable-types/c6
        fields: { title: Uplink, description: "Replace with Cat 6A.\nSee ticket 4411." }
```

<a name="unknown-device"></a>

## Unknown device

**Error case** · reader · [10](../yaml-spec.md#links)

An end names a device that does not exist.

**Expected outcome** Reject with `unresolved-reference`. Report at `root.network.yaml`, `line 17`, `links.up.ends.1`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
  sfpp: { cage: sfp+ }
modules:
  rj10: { fits: [sfp+], type: rj }
models:
  sw: { ports: { ether1..4: { type: rj }, sfp1: { type: sfpp } } }
racks:
  main: { type: open-rack, units: 6, shelves: { tray: { u: 2 } } }
cable-types:
  c6: { ends: [rj45, rj45] }
devices:
  a: { model: sw }
  b: { model: sw }
links:
  up: { ends: [a/ether1, ghost/ether1] }
```

### `case.yaml`

```yaml
title: "An end names a device that does not exist"
spec: ["10"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unresolved-reference, file: root.network.yaml, line: 17, at: [links, up, ends, "1"] }
```

<a name="unknown-port"></a>

## Unknown port

**Error case** · reader · [10](../yaml-spec.md#links)

An end names a port the device does not have.

**Expected outcome** Reject with `unknown-port`. Report at `root.network.yaml`, `line 17`, `links.up.ends.1`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
  sfpp: { cage: sfp+ }
modules:
  rj10: { fits: [sfp+], type: rj }
models:
  sw: { ports: { ether1..4: { type: rj }, sfp1: { type: sfpp } } }
racks:
  main: { type: open-rack, units: 6, shelves: { tray: { u: 2 } } }
cable-types:
  c6: { ends: [rj45, rj45] }
devices:
  a: { model: sw }
  b: { model: sw }
links:
  up: { ends: [a/ether1, b/ether9] }
```

### `case.yaml`

```yaml
title: "An end names a port the device does not have"
spec: ["10"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unknown-port, file: root.network.yaml, line: 17, at: [links, up, ends, "1"] }
```
