# Scenes and routing

[Conformance suite](README.md)

<a name="automatic-routing"></a>

## Automatic routing

**Example** · reader · [10.4](../yaml-spec.md#how-cables-are-drawn), [11.4](../yaml-spec.md#routes)

Three scenes show the same two cables. A scene can bundle them or select a guide without changing the physical measurements.

**Expected outcome** Accept. Keep `office` at 3 m. Resolve both link IDs at the left guide. Only the tray view draws `office` at 1,100 mm.

### `root.network.yaml`

```yaml
network: 1
types:
  lan: { connector: rj45, primitive: rj45 }
models:
  switch:
    role: switch
    size: { units: 1 }
    ports: { p1..4: { type: lan } }
racks:
  main: { type: open-rack, units: 8 }
devices:
  top: { model: switch, in: main, u: 8 }
  bottom: { model: switch, in: main, u: 1 }
links:
  office: { ends: [top/p1, bottom/p1], length: 3 }
  lab: { ends: [top/p2, bottom/p2], length: 2 }
scenes:
  straight: { layout: [main], routing: direct }
  grouped: { layout: [main], routing: edge-bundle }
  tray:
    layout: [main]
    join-points:
      - { id: left, x: 16, y: 210, z: 70, links: [office, lab] }
    routes:
      office: { length: 1100 }
```

### `case.yaml`

```yaml
title: "Share a drawing guide without changing a cable's registered length"
spec: ["10.4", "11.4"]
class: reader
root: root.network.yaml
expect:
  errors: []
  notices: []
  surface:
    entries:
      root.network.yaml#links/office:
        fields: {length: 3}
      root.network.yaml#scenes/grouped:
        routing: edge-bundle
      root.network.yaml#scenes/tray:
        joinPoints:
          - {id: left, x: 16, y: 210, z: 70, links: [root.network.yaml#links/office, root.network.yaml#links/lab]}
        routes:
          root.network.yaml#links/office: {length: 1100}
```

<a name="extended-form"></a>

## Extended form

**Example** · reader · [11.3](../yaml-spec.md#layout-the-extended-form)

A layout in the extended form.

**Expected outcome** Accept. Show rack `main`, device `ap` and rack `wall` in that order.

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
  wall: { type: open-rack, units: 4 }
cable-types:
  c6: { ends: [rj45, rj45] }
devices:
  ap: { model: sw }
  core: { model: sw, in: main, u: 1 }
links:
  up: { ends: [ap/ether1, core/ether1], cable: c6 }
scenes:
  closet:
    layout:
      direction: row
      gap: 80
      children:
        - item: main
        - direction: column
          children:
            - item: ap
            - item: wall
```

### `case.yaml`

```yaml
title: "A layout in the extended form"
spec: ["11.3"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#scenes/closet:
        shows: [root.network.yaml#racks/main, root.network.yaml#devices/ap, root.network.yaml#racks/wall]
```

<a name="imported-rack"></a>

## Imported rack

**Example** · reader · [4.5](../yaml-spec.md#a-file-is-closed), [12.3](../yaml-spec.md#rules-12-3)

A scene shows a rack and a device from an import.

**Expected outcome** Accept. Resolve both the rack and the access point to the imported site.

### `root.network.yaml`

```yaml
network: 1
imports:
  - { name: site, path: ./site.network.yaml }
scenes:
  both: { layout: [site:main, ap] }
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
  wall: { type: open-rack, units: 4 }
cable-types:
  c6: { ends: [rj45, rj45] }
devices:
  ap: { model: sw }
  core: { model: sw, in: main, u: 1 }
links:
  up: { ends: [ap/ether1, core/ether1], cable: c6 }
```

### `case.yaml`

```yaml
title: "A scene shows a rack and a device from an import"
spec: ["4.5", "12.3"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#scenes/both:
        shows: [site.network.yaml#racks/main, site.network.yaml#devices/ap]
```

<a name="simple-form"></a>

## Simple form

**Example** · reader · [11.1](../yaml-spec.md#layout)

A layout in the simple form names racks and devices.

**Expected outcome** Accept. Keep the title `Closet` and show `main`, `ap` and `wall` in order.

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
  wall: { type: open-rack, units: 4 }
cable-types:
  c6: { ends: [rj45, rj45] }
devices:
  ap: { model: sw }
  core: { model: sw, in: main, u: 1 }
links:
  up: { ends: [ap/ether1, core/ether1], cable: c6 }
scenes:
  closet:
    title: Closet
    layout:
      - main
      - column: [ap, { wall: { view: rear } }]
      - grow
      - { space: 20 }
```

### `case.yaml`

```yaml
title: "A layout in the simple form names racks and devices"
spec: ["11.1"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#scenes/closet:
        fields: { title: Closet }
        shows: [root.network.yaml#racks/main, root.network.yaml#devices/ap, root.network.yaml#racks/wall]
```

<a name="title-and-description"></a>

## Title and description

**Example** · reader · [9.5](../yaml-spec.md#titles-and-descriptions), [11](../yaml-spec.md#scenes)

A scene's title and description are the text written.

**Expected outcome** Accept. Keep the title `Comms closet` and preserve the line break in its description.

### `root.network.yaml`

```yaml
network: 1
racks:
  main: { type: open-rack, units: 6 }
  wall: { type: open-rack, units: 4 }
scenes:
  closet:
    title: Comms closet
    description: |
      The cabinet by the door.
      Seen from the front.
    layout: [main]
  year: { title: 2026, description: 1.10, layout: [wall] }
  folded:
    title: >
      A title folded
      over two lines
```

### `case.yaml`

```yaml
title: "A scene's title and description are the text written"
spec: ["9.5", "11"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#scenes/closet:
        shows: [root.network.yaml#racks/main]
        # The line break a block scalar leaves at its end is not part of the text.
        fields: { title: Comms closet, description: "The cabinet by the door.\nSeen from the front." }
      root.network.yaml#scenes/year:
        fields: { title: "2026", description: "1.10" }
      root.network.yaml#scenes/folded:
        fields: { title: A title folded over two lines }
```

<a name="rack-called-main"></a>

## Rack called main

**Edge case** · reader · [11.5](../yaml-spec.md#the-overview)

A rack may be called main; a file without scenes is fine.

**Expected outcome** Accept. Preserve `main` as the ID of a four-unit open rack without requiring an explicit scene.

### `root.network.yaml`

```yaml
network: 1
racks:
  main: { type: open-rack, units: 4 }
```

### `case.yaml`

```yaml
title: "A rack may be called main; a file without scenes is fine"
spec: ["11.5"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#racks/main: { fields: { type: open-rack, units: 4 } }
```

<a name="scene-in-scene"></a>

## Scene in scene

**Edge case** · reader · [12.1](../yaml-spec.md#placing-a-whole-scene), [12.2](../yaml-spec.md#showing-single-devices)

A scene places another scene and shows a device outside its rack.

**Expected outcome** Accept. The floor shows the closet and the wall rack. The wiring view shows the two individual devices.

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
  wall: { type: open-rack, units: 4 }
cable-types:
  c6: { ends: [rj45, rj45] }
devices:
  ap: { model: sw }
  core: { model: sw, in: main, u: 1 }
links:
  up: { ends: [ap/ether1, core/ether1], cable: c6 }
scenes:
  closet: { layout: [main] }
  floor:
    layout: [closet, { space: 600 }, wall]
    routes:
      up: { hide: true }
  wiring: { layout: [core, ap] }
```

### `case.yaml`

```yaml
title: "A scene places another scene and shows a device outside its rack"
spec: ["12.1", "12.2"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#scenes/floor:
        shows: [root.network.yaml#scenes/closet, root.network.yaml#racks/wall]
        routes:
          root.network.yaml#links/up: { hide: true }
      root.network.yaml#scenes/wiring:
        shows: [root.network.yaml#devices/core, root.network.yaml#devices/ap]
```

<a name="invalid-guide"></a>

## Invalid guide

**Error case** · reader · [11.4](../yaml-spec.md#routes)

The optional guide specifies a reach of zero. A supplied reach must be positive.

**Expected outcome** Reject with `wrong-shape`. Report at `root.network.yaml`, `line 4`, `scenes.office.join-points.0.reach`.

### `root.network.yaml`

```yaml
network: 1
scenes:
  office:
    join-points: [{id: west, x: 10, y: 100, reach: 0}]
```

### `case.yaml`

```yaml
title: "Require positive reach for optional join points"
spec: ["11.4"]
class: reader
root: root.network.yaml
expect:
  errors:
    - {code: wrong-shape, file: root.network.yaml, line: 4, at: [scenes, office, join-points, 0, reach]}
```

<a name="invalid-routing"></a>

## Invalid routing

**Error case** · reader · [11.4](../yaml-spec.md#routes)

The strategy `edge-bundel` is a typo for `edge-bundle`. Falling back to a direct route would hide the error.

**Expected outcome** Reject with `wrong-shape`. Report at `root.network.yaml`, `line 2`, `scenes.office.routing`.

### `root.network.yaml`

```yaml
network: 1
scenes: {office: {routing: edge-bundel}}
```

### `case.yaml`

```yaml
title: "Reject a misspelled routing strategy"
spec: ["11.4"]
class: reader
root: root.network.yaml
expect:
  errors:
    - {code: wrong-shape, file: root.network.yaml, line: 2, at: [scenes, office, routing]}
```

<a name="scene-cycle"></a>

## Scene cycle

**Error case** · reader · [12.1](../yaml-spec.md#placing-a-whole-scene)

A scene may not contain itself.

**Expected outcome** Reject with `scene-cycle`. Report at `root.network.yaml`, `line 4`, `scenes.a`.

### `root.network.yaml`

```yaml
network: 1
scenes:
  b: { layout: [a] }
  a: { layout: [b] }
```

### `case.yaml`

```yaml
title: "A scene may not contain itself"
spec: ["12.1"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: scene-cycle, file: root.network.yaml, line: 4, at: [scenes, a] }
```

<a name="shared-id"></a>

## Shared id

**Error case** · reader · [12.4](../yaml-spec.md#names)

A device, a rack and a scene may not share an id.

**Expected outcome** Reject with `shared-id`. Report at `root.network.yaml`, `line 5`, `scenes.main`.

### `root.network.yaml`

```yaml
network: 1
racks:
  main: { type: open-rack, units: 4 }
scenes:
  main: { layout: [] }
```

### `case.yaml`

```yaml
title: "A device, a rack and a scene may not share an id"
spec: ["12.4"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: shared-id, file: root.network.yaml, line: 5, at: [scenes, main] }
```

<a name="title-and-description-refused"></a>

## Title and description refused

**Error case** · reader · [9.5](../yaml-spec.md#titles-and-descriptions), [11](../yaml-spec.md#scenes)

A scene's title of two lines, a description that is a list, and empty ones.

**Expected outcome** Reject with `wrong-shape`. Match all 4 errors.

### `root.network.yaml`

```yaml
network: 1
racks:
  main: { type: open-rack, units: 6 }
scenes:
  closet:
    title: |
      Comms closet,
      first floor
    description: [The cabinet, by the door]
    layout: [main]
  empty: { title: "", description: " " }
```

### `case.yaml`

```yaml
title: "A scene's title of two lines, a description that is a list, and empty ones"
spec: ["9.5", "11"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: wrong-shape, at: [scenes, closet, title] }
    - { code: wrong-shape, at: [scenes, closet, description] }
    - { code: wrong-shape, at: [scenes, empty, title] }
    - { code: wrong-shape, at: [scenes, empty, description] }
```

<a name="unknown-join-link"></a>

## Unknown join link

**Error case** · reader · [11.4](../yaml-spec.md#routes)

The guide selects a closed list of links. Every ID in that list must resolve in the declaring file.

**Expected outcome** Reject with `unresolved-reference`. Report at `root.network.yaml`, `line 5`, `scenes.v.join-points.0.links.0`.

### `root.network.yaml`

```yaml
network: 1
scenes:
  v:
    join-points:
      - {id: p, x: 1, y: 2, links: [missing]}
```

### `case.yaml`

```yaml
title: "A selected join point link must resolve where it was named"
spec: ["11.4"]
class: reader
root: root.network.yaml
expect:
  errors:
    - {code: unresolved-reference, file: root.network.yaml, line: 5, at: [scenes, v, join-points, 0, links, 0]}
```

<a name="unknown-name"></a>

## Unknown name

**Error case** · reader · [11.1](../yaml-spec.md#layout)

A layout names something that does not exist.

**Expected outcome** Reject with `unresolved-reference`. Report at `root.network.yaml`, `line 5`.

### `root.network.yaml`

```yaml
network: 1
scenes:
  a:
    layout:
      - attic
```

### `case.yaml`

```yaml
title: "A layout names something that does not exist"
spec: ["11.1"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unresolved-reference, file: root.network.yaml, line: 5 }
```

<a name="unknown-route"></a>

## Unknown route

**Error case** · reader · [11.4](../yaml-spec.md#routes)

A route for a link that does not exist.

**Expected outcome** Reject with `unresolved-reference`. Report at `root.network.yaml`, `line 5`.

### `root.network.yaml`

```yaml
network: 1
scenes:
  a:
    routes:
      ghost: { hide: true }
```

### `case.yaml`

```yaml
title: "A route for a link that does not exist"
spec: ["11.4"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unresolved-reference, file: root.network.yaml, line: 5 }
```
