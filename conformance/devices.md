# Devices

[Conformance suite](README.md)

<a name="port-settings"></a>

## Port settings

**Example** · reader · [9.2](../yaml-spec.md#ports-on-a-device), [3.2](../yaml-spec.md#substitution)

Port settings are written inside the device, with ranges and placeholders.

**Expected outcome** Accept. Expand the two labels to `Core D-01` and `Core D-02`.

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
devices:
  core:
    model: sw
    name: Core
    in: main
    u: 5
    ports:
      ether1..2: { label: "{name} D-{n:02}" }
      sfp1: { module: rj10 }
      ether4: { plug: true }
```

### `case.yaml`

```yaml
title: "Port settings are written inside the device, with ranges and placeholders"
spec: ["9.2", "3.2"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#devices/core:
        model: root.network.yaml#models/sw
        in: { rack: root.network.yaml#racks/main, part: null }
        fields: { name: Core, u: 5 }
        ports:
          ether1: { label: Core D-01 }
          ether2: { label: Core D-02 }
          sfp1: { module: root.network.yaml#modules/rj10 }
          ether4: { plug: true }
      root.network.yaml#modules/rj10:
        refs: { type: root.network.yaml#types/rj }
```

<a name="shelf-and-top"></a>

## Shelf and top

**Example** · reader · [9.1](../yaml-spec.md#devices)

A device on a shelf and on top of a rack.

**Expected outcome** Accept. Place the NAS on the tray and the PC on top of the same rack.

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
devices:
  nas: { model: sw, in: main/tray }
  pc: { model: sw, in: main/top }
```

### `case.yaml`

```yaml
title: "A device on a shelf and on top of a rack"
spec: ["9.1"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#devices/nas: { in: { rack: root.network.yaml#racks/main, part: tray } }
      root.network.yaml#devices/pc: { in: { rack: root.network.yaml#racks/main, part: top } }
```

<a name="title-and-description"></a>

## Title and description

**Example** · reader · [9.5](../yaml-spec.md#titles-and-descriptions), [9.1](../yaml-spec.md#devices), [9.3](../yaml-spec.md#racks)

A device, a rack and a rack's shelves, panels and rings take a title and a description.

**Expected outcome** Accept. Keep `Core switch` as the title of `core` and leave the title of `edge` absent.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  sw: { name: Edge 24, ports: { ether1..4: { type: rj } } }
racks:
  main:
    type: open-rack
    title: Comms cabinet
    description: By the door of the server room.
    units: 6
    shelves: { tray: { u: 2, title: Network tray, description: What the provider left with us } }
    panels: { brush-4: { u: 4, type: brush, title: 1.10 } }
    rings: { left-3: { side: left, u: 3, description: Holds the uplinks } }
devices:
  core: { model: sw, title: Core switch, description: Feeds the first floor, in: main, u: 5 }
  edge: { model: sw, name: Edge, in: main/tray }
  both: { model: sw, name: sw-03, title: Third switch }
```

### `case.yaml`

```yaml
title: "A device, a rack and a rack's shelves, panels and rings take a title and a description"
spec: ["9.5", "9.1", "9.3"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#devices/core:
        fields: { title: Core switch, description: Feeds the first floor, u: 5 }
      root.network.yaml#devices/edge:
        fields: { name: Edge, title: null }
      root.network.yaml#devices/both:
        fields: { name: sw-03, title: Third switch }
      root.network.yaml#racks/main:
        fields:
          title: Comms cabinet
          description: By the door of the server room.
          shelves: { tray: { title: Network tray, description: What the provider left with us } }
          # Taken as the text written, not as the number 1.1.
          panels: { brush-4: { title: "1.10" } }
          rings: { left-3: { description: Holds the uplinks } }
```

<a name="stack"></a>

## Stack

**Edge case** · reader · [9.1](../yaml-spec.md#devices)

Three devices form a chain. Each device rests on the one below it and the chain never loops back.

**Expected outcome** Accept. Place `mid` on `base` and `top` on `mid`.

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
devices:
  base: { model: sw }
  mid: { model: sw, on: base }
  top: { model: sw, on: mid }
```

### `case.yaml`

```yaml
title: "A stack several high"
spec: ["9.1"]
class: reader
root: root.network.yaml
expect:
  errors: []
  surface:
    entries:
      root.network.yaml#devices/mid: { "on": root.network.yaml#devices/base }
      root.network.yaml#devices/top: { "on": root.network.yaml#devices/mid }
```

<a name="missing-model"></a>

## Missing model

**Error case** · reader · [9.1](../yaml-spec.md#devices)

A device needs a model.

**Expected outcome** Reject with `missing-key`. Report at `root.network.yaml`, `line 3`, `devices.a`.

### `root.network.yaml`

```yaml
network: 1
devices:
  a: { name: A }
```

### `case.yaml`

```yaml
title: "A device needs a model"
spec: ["9.1"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: missing-key, file: root.network.yaml, line: 3, at: [devices, a] }
```

<a name="on-cycle"></a>

## On cycle

**Error case** · reader · [9.1](../yaml-spec.md#devices)

on may not form a cycle; reported once, at the member whose id comes first.

**Expected outcome** Reject with `on-cycle`. Report at `root.network.yaml`, `line 13`, `devices.a.on`.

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
devices:
  b: { model: sw, on: a }
  a: { model: sw, on: b }
```

### `case.yaml`

```yaml
title: "on may not form a cycle; reported once, at the member whose id comes first"
spec: ["9.1"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: on-cycle, file: root.network.yaml, line: 13, at: [devices, a, "on"] }
```

<a name="title-and-description-refused"></a>

## Title and description refused

**Error case** · reader · [9.5](../yaml-spec.md#titles-and-descriptions)

A title is one line of text, a description is text, neither is empty, and a port and the top of a rack take neither.

**Expected outcome** Reject with `wrong-shape`, `unknown-key`. Match all 7 errors.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45 }
models:
  sw: { ports: { ether1..4: { type: rj } } }
racks:
  main:
    type: open-rack
    title: [Comms, cabinet]
    units: 6
    shelves: { tray: { u: 2, title: "" } }
    panels: { brush-4: { u: 4, type: brush, description: { text: Cable passage } } }
    top: { title: Roof }
devices:
  core: { model: sw, title: "Core\nswitch", in: main, u: 5 }
  edge:
    model: sw
    description:
    ports:
      ether1: { description: Uplink }
```

### `case.yaml`

```yaml
title: "A title is one line of text, a description is text, neither is empty, and a port and the top of a rack take neither"
spec: ["9.5"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: wrong-shape, at: [racks, main, title] }
    - { code: wrong-shape, at: [racks, main, shelves, tray, title] }
    - { code: wrong-shape, at: [racks, main, panels, brush-4, description] }
    - { code: unknown-key, at: [racks, main, top, title] }
    - { code: wrong-shape, at: [devices, core, title] }
    - { code: wrong-shape, at: [devices, edge, description] }
    - { code: unknown-key, at: [devices, edge, ports, ether1, description] }
```

<a name="unknown-port"></a>

## Unknown port

**Error case** · reader · [9.2](../yaml-spec.md#ports-on-a-device)

Settings for a port the model does not have.

**Expected outcome** Reject with `unknown-port`. Report at `root.network.yaml`, `line 15`, `devices.core.ports.ether9`.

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
devices:
  core:
    model: sw
    ports:
      ether9: { plug: true }
```

### `case.yaml`

```yaml
title: "Settings for a port the model does not have"
spec: ["9.2"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unknown-port, file: root.network.yaml, line: 15, at: [devices, core, ports, ether9] }
```

<a name="unknown-rack"></a>

## Unknown rack

**Error case** · reader · [9.1](../yaml-spec.md#devices)

A rack that does not exist.

**Expected outcome** Reject with `unresolved-reference`. Report at `root.network.yaml`, `line 12`, `devices.nas.in`.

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
devices:
  nas: { model: sw, in: cellar }
```

### `case.yaml`

```yaml
title: "A rack that does not exist"
spec: ["9.1"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unresolved-reference, file: root.network.yaml, line: 12, at: [devices, nas, in] }
```

<a name="unknown-shelf"></a>

## Unknown shelf

**Error case** · reader · [9.1](../yaml-spec.md#devices)

A shelf the rack does not have.

**Expected outcome** Reject with `unknown-rack-part`. Report at `root.network.yaml`, `line 12`, `devices.nas.in`.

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
devices:
  nas: { model: sw, in: main/attic }
```

### `case.yaml`

```yaml
title: "A shelf the rack does not have"
spec: ["9.1"]
class: reader
root: root.network.yaml
expect:
  errors:
    - { code: unknown-rack-part, file: root.network.yaml, line: 12, at: [devices, nas, in] }
```
