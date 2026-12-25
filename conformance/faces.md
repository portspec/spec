# Face layout

[Conformance suite](README.md)

<a name="captions"></a>

## Captions

**Example** · renderer · [7.11](../yaml-spec.md#captions-and-text)

A caption counts in its item's room: above, below with two lines and a line height, the short form, and to the right.

**Expected outcome** Accept. Place `a` at y = 4 mm and `b` at y = 14 mm, allowing for their captions.

### `root.network.yaml`

```yaml
network: 1
models:
  box:
    size: { width: 100, height: 50 }
    faces:
      front:
        padding: 0
        layout:
          column:
            gap: 0
            align: start
            items:
              # Text 3 tall (1.2 × 2.5) and 1 of gap above: the panel starts at 4.
              - panel: { id: a, width: 20, height: 10, caption: { text: A, side: above, text-style: { size: 2.5 } } }
              # Below: 10 + 1 + 2.4 + 3 = 16.4 tall, so the next item starts at 30.4.
              - panel: { id: b, width: 20, height: 10, caption: { text: "A\nB", side: below, text-style: { size: 2, line-height: 3 } } }
              # The short form is below: 5 + 1 + 3 = 9.
              - panel: { id: c, width: 5, height: 5, caption: "X" }
              # To the right: as tall as the taller of the two, the panel centred down.
              - panel: { id: d, width: 5, height: 5, caption: { text: R, side: right } }
devices:
  d: { model: box }
```

### `case.yaml`

```yaml
title: "A caption counts in its item's room: above, below with two lines and a line height, the short form, and to the right"
spec: ["7.11"]
class: renderer
root: root.network.yaml
expect:
  errors: []
  layout:
    d:
      front:
        a: [0, 4, 20, 10]
        b: [0, 14, 20, 10]
        c: [0, 30.4, 5, 5]
        d: [0, 39.4, 5, 5]
```

<a name="defaults"></a>

## Defaults

**Example** · renderer · [6.2](../yaml-spec.md#face-fields), [3.6.5](../yaml-spec.md#defaults-and-where-the-library-differs-today)

A face's defaults give containers their gap and alignment and ports their options; what an entry writes wins; a rear with no defaults takes the front's.

**Expected outcome** Accept. Hide the label on `p1` and place the label below `p2`. Both ports keep link lights.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45, primitive: rj45 }
models:
  switch:
    size: { width: 100, height: 50 }
    ports:
      p1..4: { type: rj }
      p5..6: { type: rj, side: rear }
    faces:
      front:
        padding: 0
        defaults:
          container: { gap: 0, align: start }
          port: { label-position: none, lights: link }
        layout:
          row:
            - row: [p1, { p2: { label-position: below } }]
            - row: { gap: 5, items: [p3, p4] }
      rear:
        padding: 0
        layout:
          row: [p5, p6]
devices:
  d: { model: switch }
```

### `case.yaml`

```yaml
title: "A face's defaults give containers their gap and alignment and ports their options; what an entry writes wins; a rear with no defaults takes the front's"
spec: ["6.2", "3.6.5"]
class: renderer
root: root.network.yaml
expect:
  errors: []
  layout:
    d:
      front:
        # rj45 is 14 × 12 (5.3). Gap 0 and align start from the defaults; the second row writes its own gap.
        p1: { box: [0, 0, 14, 12], label-position: none, lights: link }
        p2: { box: [14, 0, 14, 12], label-position: below, lights: link }
        p3: { box: [28, 0, 14, 12], label-position: none }
        p4: { box: [47, 0, 14, 12], label-position: none }
      rear:
        p5: { box: [0, 0, 14, 12], label-position: none, lights: link }
        p6: { box: [14, 0, 14, 12], label-position: none, lights: link }
```

<a name="grid-port-options"></a>

## Grid port options

**Example** · renderer · [7.3](../yaml-spec.md#grid), [7.5](../yaml-spec.md#options-on-a-placed-port)

A grid gives its port options to every port; mirror-rows turns the second row and prints its labels below.

**Expected outcome** Accept. Rotate the second port 180° and place its label below it. Keep the first upright.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45, primitive: rj45 }
models:
  switch:
    size: { width: 100, height: 50 }
    ports:
      port-1..4: { type: rj }
    faces:
      front:
        padding: 0
        layout:
          row:
            gap: 0
            align: start
            items:
              # rj45 is 14 × 12 (5.3); cells 1 apart.
              - grid: { ports: port-1..4, rows: 2, order: odd-top, gap: 1, lights: link, label-position: above, mirror-rows: true }
devices:
  d: { model: switch }
```

### `case.yaml`

```yaml
title: "A grid gives its port options to every port; mirror-rows turns the second row and prints its labels below"
spec: ["7.3", "7.5"]
class: renderer
root: root.network.yaml
expect:
  errors: []
  layout:
    d:
      front:
        port-1: { box: [0, 0, 14, 12], rotation: 0, label-position: above, lights: link }
        port-2: { box: [0, 13, 14, 12], rotation: 180, label-position: below, lights: link }
        port-3: { box: [15, 0, 14, 12], rotation: 0, label-position: above, lights: link }
        port-4: { box: [15, 13, 14, 12], rotation: 180, label-position: below, lights: link }
```

<a name="light-list"></a>

## Light list

**Example** · renderer · [7.6](../yaml-spec.md#part-kinds), [7.11](../yaml-spec.md#captions-and-text)

A light list draws each light 2.5 mm square with its name beside it, named under the list's id, lined up on the side away from the names.

**Expected outcome** Accept. Draw two 2.5 mm squares with their top edges 5 mm apart.

### `root.network.yaml`

```yaml
network: 1
models:
  box:
    size: { width: 100, height: 50 }
    faces:
      front:
        padding: 0
        layout:
          row:
            gap: 0
            align: start
            items:
              # Each light and its name are 3 tall (the name's line); 2 apart.
              - leds: { id: status, gap: 2, items: [{ id: user, text: USER }, { id: fault, text: FAULT, color: "#d83b2d" }] }
devices:
  d: { model: box }
```

### `case.yaml`

```yaml
title: "A light list draws each light 2.5 mm square with its name beside it, named under the list's id, lined up on the side away from the names"
spec: ["7.6", "7.11"]
class: renderer
root: root.network.yaml
expect:
  errors: []
  layout:
    d:
      front:
        status/user: [0, 0.25, 2.5, 2.5]
        status/fault: [0, 5.25, 2.5, 2.5]
```

<a name="margins-and-alignment"></a>

## Margins and alignment

**Example** · renderer · [3.6.2](../yaml-spec.md#the-settings), [3.6.3](../yaml-spec.md#limited-and-unlimited-size), [3.6.4](../yaml-spec.md#how-a-container-is-drawn), [7.2](../yaml-spec.md#container-options)

Margins move an item and count in its room; align-self overrides align; padding by side; fill across and along.

**Expected outcome** Accept. Place `a` at (5, 3) and `b` at (15, 40) in millimetres.

### `root.network.yaml`

```yaml
network: 1
models:
  box:
    size: { width: 100, height: 50 }
    faces:
      front:
        padding: 0
        layout:
          row:
            gap: 0
            align: start
            items:
              # 5 + 10 wide, 3 + 10 tall; placed inside its margin.
              - panel: { id: a, width: 10, height: 10, margin: { left: 5, top: 3 } }
              # At the bottom of the row, where the row aligns everything else to the top.
              - panel: { id: b, width: 10, height: 10, align-self: end }
              # Asks for 14 by 14; centred across, then 2 in.
              - panel: { id: c, width: 10, height: 10, align-self: center, margin: 2 }
              # As tall as the row; its child starts inside the padding.
              - column: { id: col, width: 20, height: fill, padding: { top: 1, left: 2 }, align: start, items: [{ panel: { id: d, width: 5, height: 5 } }] }
              # Takes the 41 left along the row; its child packed at the end.
              - row: { id: tail, width: fill, height: 10, justify: end, items: [{ panel: { id: e, width: 4, height: 4 } }] }
devices:
  d: { model: box }
```

### `case.yaml`

```yaml
title: "Margins move an item and count in its room; align-self overrides align; padding by side; fill across and along"
spec: ["3.6.2", "3.6.3", "3.6.4", "7.2"]
class: renderer
root: root.network.yaml
expect:
  errors: []
  layout:
    d:
      front:
        a: [5, 3, 10, 10]
        b: [15, 40, 10, 10]
        c: [27, 20, 10, 10]
        d: [41, 1, 5, 5]
        e: [96, 3, 4, 4]
```

<a name="overlay"></a>

## Overlay

**Example** · renderer · [3.6.4](../yaml-spec.md#how-a-container-is-drawn), [7.1](../yaml-spec.md#the-simple-form)

An overlay gives every entry the whole box, placed by justify across and align down; a later entry is drawn over an earlier one; a fill container takes the box.

**Expected outcome** Accept. Place the 6 mm square `c` at (34, 14) inside the 40 × 20 mm box.

### `root.network.yaml`

```yaml
network: 1
models:
  box:
    size: { width: 100, height: 50 }
    faces:
      front:
        padding: 0
        layout:
          row:
            gap: 0
            align: start
            items:
              - overlay:
                  id: plate
                  width: 40
                  height: 20
                  justify: end
                  align: start
                  items:
                    - panel: { id: a, width: 40, height: 20 }
                    - panel: { id: b, width: 10, height: 4 }
                    - panel: { id: c, width: 6, height: 6, align-self: end }
              - overlay:
                  id: holder
                  width: 30
                  height: 30
                  items:
                    - column: { id: inner, width: fill, height: fill, justify: end, items: [{ panel: { id: f, width: 5, height: 5 } }] }
devices:
  d: { model: box }
```

### `case.yaml`

```yaml
title: "An overlay gives every entry the whole box, placed by justify across and align down; a later entry is drawn over an earlier one; a fill container takes the box"
spec: ["3.6.4", "7.1"]
class: renderer
root: root.network.yaml
expect:
  errors: []
  layout:
    d:
      front:
        a: [0, 0, 40, 20]
        b: [30, 0, 10, 4]
        c: [34, 14, 6, 6]
        f: [52.5, 25, 5, 5]
```

<a name="part-with-ports"></a>

## Part with ports

**Example** · renderer · [7.7](../yaml-spec.md#your-own-parts)

A container part holds the ports its use gives it, takes the use's settings over its own, and names what is inside it under the use.

**Expected outcome** Accept. Keep the two reset buttons distinct and position `p1` and `p2` at x = 16 and 64 mm.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45, primitive: rj45 }
parts:
  bay:
    ports: [socket]
    row: { width: 40, gap: 6, items: [{ button: { id: reset, width: 10, height: 10 } }, socket] }
models:
  switch:
    size: { width: 120, height: 50 }
    ports:
      p1..2: { type: rj }
    faces:
      front:
        padding: 0
        layout:
          row:
            gap: 0
            align: start
            items:
              - bay: { id: left, socket: p1 }
              - bay: { socket: p2, width: 50, margin: { left: 8 } }
devices:
  d: { model: switch }
```

### `case.yaml`

```yaml
title: "A container part holds the ports its use gives it, takes the use's settings over its own, and names what is inside it under the use"
spec: ["7.7"]
class: renderer
root: root.network.yaml
expect:
  errors: []
  layout:
    d:
      front:
        # Each use is a row 40 wide: a 10 × 10 button, 6 clear, then the port. The second use is 50 wide and
        # starts 8 after the first.
        left/reset: { box: [0, 1, 10, 10] }
        p1: { box: [16, 0, 14, 12] }
        bay-2/reset: { box: [48, 1, 10, 10] }
        p2: { box: [64, 0, 14, 12] }
```

<a name="server-template"></a>

## Server template

**Example** · renderer · [6.3](../yaml-spec.md#template-server)

A server template, rack and tower, places the model's ports where the library's server puts its sockets: each keeps its id and drawing, takes the template's label unless it has its own, and turns with an upright card; front I/O, a mixed card and an OCP plate.

**Expected outcome** Accept. Place `usb3` on the front of `r2` and show the rear management port as `MGMT`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45, primitive: rj45 }
  sfp: { cage: sfp+ }
  sfp28: { cage: sfp28 }
  usb: { connector: usb-a, primitive: usb-a }
  vga: { connector: vga, primitive: vga }
  de9: { connector: de-9, primitive: serial-de9 }
  c14: { connector: c14, primitive: power-c14 }
models:
  r2:
    name: R2
    mount: 19in
    size: { units: 2 }
    ports:
      usb3: { type: usb }
      bmc: { type: rj, side: rear }
      eth0..1: { type: rj, side: rear }
      usb1..2: { type: usb, side: rear }
      video: { type: vga, side: rear }
      sfp1..2: { type: sfp, side: rear }
      psu1..2: { type: c14, side: rear }
    faces:
      front: { template: server, style: dell, drives: { count: 8, rows: 2 }, service-usb: usb3 }
      rear:
        template: server
        motherboard: { usb: [usb1..2], network: [eth0..1], management: bmc, display: video }
        cards: [{ ports: [sfp1..2], label: SFP }, blank]
        power-supplies: [psu1..2]
  g1:
    name: G1
    mount: 19in
    size: { units: 1 }
    ports:
      console: { type: de9, side: rear }
      eth0: { type: rj, side: rear, label: WAN }
      psu1: { type: c14, side: rear }
    faces:
      front: { template: server, drives: 2, service-usb: false }
      rear:
        template: server
        motherboard: { layout: [console, eth0] }
        power-supplies: [psu1]
  s4:
    name: S4
    mount: 19in
    size: { units: 4 }
    ports:
      p1..2: { type: sfp28, side: rear }
      psu1: { type: c14, side: rear }
    faces:
      front: { template: server, preset: supermicro-4u }
      rear: { template: server, cards: [{ ports: [p1..2] }], card-layout: vertical, power-supplies: [psu1] }
  t1:
    name: T1
    size: { width: 200, height: 430 }
    ports:
      fusb1..2: { type: usb }
      eth0: { type: rj, side: rear }
      nic1..2: { type: rj, side: rear }
      nsfp1..2: { type: sfp28, side: rear }
      psu1: { type: c14, side: rear }
    faces:
      front: { template: server, preset: dell-tower, front-io: { usb: [fusb1..2] } }
      rear: { template: server, motherboard: { network: [eth0] }, cards: [{ ports: [nic1..2, nsfp1..2] }], power-supplies: [psu1] }
  r5:
    name: R5
    mount: 19in
    size: { units: 5 }
    ports:
      fnet: { type: rj }
      eth0: { type: rj, side: rear }
      ocp1..2: { type: sfp28, side: rear }
      psu1..2: { type: c14, side: rear }
    faces:
      front: { template: server, style: supermicro, drives: { count: 20, size: 3.5 }, front-io: { network: [fnet], placement: side } }
      rear:
        template: server
        rear-drives: { count: 8, size: 3.5 }
        motherboard: { network: [eth0] }
        cards: [{ ports: [ocp1..2], slot: ocp }]
        power-supplies: [psu1..2]
devices:
  r2: { model: r2 }
  g1: { model: g1 }
  s4: { model: s4 }
  t1: { model: t1 }
  r5: { model: r5 }
```

### `case.yaml`

```yaml
title: "A server template, rack and tower, places the model's ports where the library's server puts its sockets: each keeps its id and drawing, takes the template's label unless it has its own, and turns with an upright card; front I/O, a mixed card and an OCP plate"
spec: ["6.3"]
class: renderer
root: root.network.yaml
expect:
  errors: []
  layout:
    r2:
      front:
        usb3: {}
      rear:
        bmc: { label: MGMT }
        eth0: { label: LAN 1 }
        eth1: { label: LAN 2 }
        usb1: {}
        usb2: {}
        video: {}
        sfp1: { label: SFP 1 }
        sfp2: { label: SFP 2 }
        psu1: {}
        psu2: {}
    g1:
      rear:
        console: {}
        eth0: { label: WAN }
        psu1: {}
    s4:
      rear:
        p1: { rotation: 90 }
        p2: { rotation: 90 }
        psu1: {}
    t1:
      front:
        fusb1: {}
        fusb2: {}
      rear:
        eth0: { label: LAN 1 }
        nic1: { label: "1" }
        nsfp2: { label: "4" }
        psu1: {}
    r5:
      front:
        fnet: { label: LAN 1 }
      rear:
        eth0: {}
        ocp1: {}
        ocp2: {}
        psu2: {}
```

<a name="stops"></a>

## Stops

**Example** · renderer · [7.1](../yaml-spec.md#the-simple-form), [3.6.4](../yaml-spec.md#how-a-container-is-drawn)

A stop puts what follows at a distance from the start of its row or column, measured inside the padding.

**Expected outcome** Accept. Place the four ports at x = 5, 65, 79 and 125 mm.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45, primitive: rj45 }
models:
  switch:
    size: { width: 200, height: 50 }
    ports:
      p1..4: { type: rj }
    faces:
      front:
        padding: 5
        layout:
          row:
            gap: 0
            align: start
            items: [p1, { to: 60 }, p2, p3, { to: 120 }, p4]
devices:
  d: { model: switch }
```

### `case.yaml`

```yaml
title: "A stop puts what follows at a distance from the start of its row or column, measured inside the padding"
spec: ["7.1", "3.6.4"]
class: renderer
root: root.network.yaml
expect:
  errors: []
  layout:
    d:
      front:
        # rj45 is 14 × 12 (5.3). The face has 5 of padding; stops are measured from inside it.
        p1: { box: [5, 5, 14, 12] }
        p2: { box: [65, 5, 14, 12] }
        p3: { box: [79, 5, 14, 12] }
        p4: { box: [125, 5, 14, 12] }
```

<a name="ears-layout"></a>

## Ears layout

**Edge case** · renderer · [6.7](../yaml-spec.md#ears)

Ears are drawn outside the face, as tall as it: a 19in face's left ear runs from -21.3 to 0 and its right from 440 to 461.3; their content is centred; a port on an ear counts as placed.

**Expected outcome** Accept. Place the power control left of the panel and keep `usb1` inside the right ear.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45, primitive: rj45 }
  usb: { connector: usb-a, primitive: usb-a }
models:
  nas:
    mount: 19in
    size: { units: 1 }
    ports:
      lan1: { type: rj }
      usb1: { type: usb }
    faces:
      front:
        ears:
          left: { row: { gap: 0, items: [{ button: { id: power, width: 4, height: 8 } }] } }
          right: [usb1]
        layout: [lan1]
devices:
  d: { model: nas }
```

### `case.yaml`

```yaml
title: "Ears are drawn outside the face, as tall as it: a 19in face's left ear runs from -21.3 to 0 and its right from 440 to 461.3; their content is centred; a port on an ear counts as placed"
spec: ["6.7"]
class: renderer
root: root.network.yaml
expect:
  errors: []
  layout:
    d:
      front:
        power: [-12.65, 18.225, 4, 8]
        usb1: { inside: [440, 0, 21.3, 44.45] }
```

<a name="printed-label"></a>

## Printed label

**Edge case** · renderer · [7.5](../yaml-spec.md#options-on-a-placed-port)

A label written on a placed port replaces the model's on that face; an empty one prints nothing; a light outside its port keeps the port's light.

**Expected outcome** Accept. Print `SFP 49` on `sfp1`, leave `sfp2` blank and retain `1` on `ether1`.

### `root.network.yaml`

```yaml
network: 1
types:
  cage: { cage: sfp+, primitive: sfp+ }
  rj: { connector: rj45, primitive: rj45 }
models:
  box:
    size: { width: 100, height: 50 }
    ports:
      sfp1..2: { type: cage, label: "SFP+ {n}" }
      ether1: { type: rj }
    faces:
      front:
        layout:
          - { sfp1: { label: "SFP 49" } }
          - { sfp2: { label: "" } }
          - { ether1: { lights: [{ id: link, position: bottom-left, placement: outside, offset: { x: 0, y: 1 } }] } }
devices:
  d: { model: box }
```

### `case.yaml`

```yaml
title: "A label written on a placed port replaces the model's on that face; an empty one prints nothing; a light outside its port keeps the port's light"
spec: ["7.5"]
class: renderer
root: root.network.yaml
expect:
  errors: []
  layout:
    d:
      front:
        sfp1: { label: "SFP 49" }
        sfp2: { label: "" }
        ether1: { label: "1" }
```

<a name="psu-inlet-port"></a>

## Psu inlet port

**Edge case** · renderer · [7.10](../yaml-spec.md#assemblies)

A supply's inlet is the model's port: it is placed there once, keeps its id, and is not reported as unplaced.

**Expected outcome** Accept. Place `psu1` inside the rear supply’s 100 × 40 mm frame.

### `root.network.yaml`

```yaml
network: 1
types:
  c14: { connector: c14, primitive: power-c14 }
models:
  box:
    size: { width: 200, height: 50 }
    ports:
      psu1: { type: c14, side: rear }
    faces:
      rear:
        padding: 0
        layout:
          row:
            gap: 0
            align: start
            items:
              - psu-module: { id: supply1, port: psu1, width: 100, height: 40 }
devices:
  d: { model: box }
```

### `case.yaml`

```yaml
title: "A supply's inlet is the model's port: it is placed there once, keeps its id, and is not reported as unplaced"
spec: ["7.10"]
class: renderer
root: root.network.yaml
expect:
  errors: []
  layout:
    d:
      rear:
        supply1/frame: [0, 0, 100, 40]
        psu1: { inside: supply1/frame }
```

<a name="assembly-in-exact"></a>

## Assembly in exact

**Error case** · renderer · [7.10](../yaml-spec.md#assemblies)

Assemblies are written in the layout form; in the exact form they are an error.

**Expected outcome** Reject with `assembly-not-allowed`. Report at `root.network.yaml`.

### `root.network.yaml`

```yaml
network: 1
models:
  box:
    size: { width: 200, height: 50 }
    faces:
      front:
        exact:
          blocks:
            - { kind: psu-module, x: 0, y: 0, width: 100, height: 40 }
devices:
  d: { model: box }
```

### `case.yaml`

```yaml
title: "Assemblies are written in the layout form; in the exact form they are an error"
spec: ["7.10"]
class: renderer
root: root.network.yaml
expect:
  errors:
    - { code: assembly-not-allowed, file: root.network.yaml }
```

<a name="defaults-not-allowed"></a>

## Defaults not allowed

**Error case** · renderer · [6.2](../yaml-spec.md#face-fields)

Defaults go with a layout: beside the exact form they are refused.

**Expected outcome** Reject with `defaults-not-allowed`. Report at `root.network.yaml`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45, primitive: rj45 }
models:
  switch:
    size: { width: 100, height: 50 }
    ports: { p1: { type: rj } }
    faces:
      front:
        defaults: { container: { gap: 0 } }
        exact: { ports: { p1: { x: 10, y: 10 } } }
devices:
  d: { model: switch }
```

### `case.yaml`

```yaml
title: "Defaults go with a layout: beside the exact form they are refused"
spec: ["6.2"]
class: renderer
root: root.network.yaml
expect:
  errors:
    - { code: defaults-not-allowed, file: root.network.yaml }
```

<a name="ears-not-allowed"></a>

## Ears not allowed

**Error case** · renderer · [6.7](../yaml-spec.md#ears)

Ears are refused on a model with no rack mount, beside the exact form, and on a face defined on its own when a model uses it as its rear.

**Expected outcome** Reject with `ears-not-allowed`. Match all 3 errors.

### `root.network.yaml`

```yaml
network: 1
faces:
  eared:
    ears: { left: [{ logo: Acme }] }
    layout: []
models:
  desk:
    size: { width: 200, height: 40 }
    faces:
      front:
        ears: { left: [{ logo: Acme }] }
        layout: []
  traced:
    mount: 19in
    size: { units: 1 }
    faces:
      front:
        ears: { left: [{ logo: Acme }] }
        exact: { blocks: [] }
  back:
    mount: 19in
    size: { units: 1 }
    faces:
      rear: eared
devices:
  a: { model: desk }
  b: { model: traced }
  c: { model: back }
```

### `case.yaml`

```yaml
title: "Ears are refused on a model with no rack mount, beside the exact form, and on a face defined on its own when a model uses it as its rear"
spec: ["6.7"]
class: renderer
root: root.network.yaml
expect:
  errors:
    - { code: ears-not-allowed, file: root.network.yaml }
    - { code: ears-not-allowed, file: root.network.yaml }
    - { code: ears-not-allowed, file: root.network.yaml }
```

<a name="light-list-ids"></a>

## Light list ids

**Error case** · renderer · [7.6](../yaml-spec.md#part-kinds)

Two light lists on one face need different ids; a light list's items need unique ids.

**Expected outcome** Reject with `duplicate-id`. Match all 2 errors.

### `root.network.yaml`

```yaml
network: 1
models:
  box:
    size: { width: 100, height: 50 }
    faces:
      front:
        layout:
          - leds: { items: [{ id: a, text: A }] }
          - leds: { items: [{ id: b, text: B }] }
          - leds: { id: other, items: [{ id: c, text: C }, { id: c, text: C }] }
devices:
  d: { model: box }
```

### `case.yaml`

```yaml
title: "Two light lists on one face need different ids; a light list's items need unique ids"
spec: ["7.6"]
class: renderer
root: root.network.yaml
expect:
  errors:
    - { code: duplicate-id, file: root.network.yaml }
    - { code: duplicate-id, file: root.network.yaml }
```

<a name="margin-on-pinned"></a>

## Margin on pinned

**Error case** · renderer · [3.6.4](../yaml-spec.md#how-a-container-is-drawn), [7.4](../yaml-spec.md#position)

A pinned entry with a margin is an error: its offsets say the same.

**Expected outcome** Reject with `margin-on-pinned`. Report at `root.network.yaml`.

### `root.network.yaml`

```yaml
network: 1
models:
  box:
    size: { width: 100, height: 50 }
    faces:
      front:
        layout:
          - panel: { width: 10, height: 10, position: { top: 0, right: 0 }, margin: 2 }
devices:
  d: { model: box }
```

### `case.yaml`

```yaml
title: "A pinned entry with a margin is an error: its offsets say the same"
spec: ["3.6.4", "7.4"]
class: renderer
root: root.network.yaml
expect:
  errors:
    - { code: margin-on-pinned, file: root.network.yaml }
```

<a name="part-refused"></a>

## Part refused

**Error case** · renderer · [7.7](../yaml-spec.md#your-own-parts)

A part is refused when its use leaves out a port it holds, gives it a port the model does not have, or when a part uses itself.

**Expected outcome** Reject with `missing-key`, `unknown-port`, `part-cycle`. Match all 3 errors.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45, primitive: rj45 }
parts:
  bay: { ports: [socket], row: [screw, socket] }
  loop: { row: [screw, loop] }
models:
  a:
    size: { width: 120, height: 50 }
    ports: { p1: { type: rj } }
    faces: { front: { layout: [p1, bay] } }
  b:
    size: { width: 120, height: 50 }
    ports: { p1: { type: rj } }
    faces: { front: { layout: [p1, { bay: { socket: p9 } }] } }
  c:
    size: { width: 120, height: 50 }
    ports: { p1: { type: rj } }
    faces: { front: { layout: [p1, loop] } }
devices:
  da: { model: a }
  db: { model: b }
  dc: { model: c }
```

### `case.yaml`

```yaml
title: "A part is refused when its use leaves out a port it holds, gives it a port the model does not have, or when a part uses itself"
spec: ["7.7"]
class: renderer
root: root.network.yaml
expect:
  errors:
    - { code: missing-key, file: root.network.yaml }
    - { code: unknown-port, file: root.network.yaml }
    - { code: part-cycle, file: root.network.yaml }
```

<a name="port-in-supply-and-elsewhere"></a>

## Port in supply and elsewhere

**Error case** · renderer · [6.1](../yaml-spec.md#ways-to-define-a-face), [7.10](../yaml-spec.md#assemblies)

A port that is a supply's inlet and is placed again is placed twice; an inlet port of the other side is refused, and stays on its own face.

**Expected outcome** Reject with `port-placed-twice`, `port-on-other-side`. Match all 2 errors.

### `root.network.yaml`

```yaml
network: 1
types:
  c14: { connector: c14, primitive: power-c14 }
models:
  box:
    size: { width: 300, height: 50 }
    ports:
      psu1: { type: c14, side: rear }
      psu2: { type: c14, side: front }
    faces:
      rear:
        layout:
          - psu-module: { id: supply1, port: psu1, width: 100, height: 40 }
          - psu1
          - psu-module: { id: supply2, port: psu2, width: 100, height: 40 }
devices:
  d: { model: box }
```

### `case.yaml`

```yaml
title: "A port that is a supply's inlet and is placed again is placed twice; an inlet port of the other side is refused, and stays on its own face"
spec: ["6.1", "7.10"]
class: renderer
root: root.network.yaml
expect:
  errors:
    - { code: port-placed-twice, file: root.network.yaml }
    - { code: port-on-other-side, file: root.network.yaml }
```

<a name="server-template-does-not-fit"></a>

## Server template does not fit

**Error case** · renderer · [6.3](../yaml-spec.md#template-server)

Drive bays keep their size: thirty 3.5-inch bays do not fit in 1U, and the face is generated instead.

**Expected outcome** Reject with `template-does-not-fit`. Report at `root.network.yaml`.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45, primitive: rj45 }
  sfp: { cage: sfp+ }
  sfp28: { cage: sfp28 }
  usb: { connector: usb-a, primitive: usb-a }
  vga: { connector: vga, primitive: vga }
  de9: { connector: de-9, primitive: serial-de9 }
  c14: { connector: c14, primitive: power-c14 }
models:
  r1:
    mount: 19in
    size: { units: 1 }
    ports:
      eth0: { type: rj, side: rear }
    faces:
      front: { template: server, drives: { count: 30, size: 3.5 } }
      rear: { template: server, motherboard: { network: [eth0] } }
devices:
  d: { model: r1 }
```

### `case.yaml`

```yaml
title: "Drive bays keep their size: thirty 3.5-inch bays do not fit in 1U, and the face is generated instead"
spec: ["6.3"]
class: renderer
root: root.network.yaml
expect:
  errors:
    - { code: template-does-not-fit, file: root.network.yaml }
```

<a name="server-template-ports"></a>

## Server template ports

**Error case** · renderer · [6.3](../yaml-spec.md#template-server)

A template's lists take ports of their side and drawing, once each, and every port of the side: a cage in `network`, a port named twice, a name that is no port, a front port in a rear list, and ports left out.

**Expected outcome** Reject with `template-port-type`, `unknown-port`, `port-on-other-side`, `port-placed-twice`, `port-not-placed`. Match all 7 errors.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45, primitive: rj45 }
  sfp: { cage: sfp+ }
  sfp28: { cage: sfp28 }
  usb: { connector: usb-a, primitive: usb-a }
  vga: { connector: vga, primitive: vga }
  de9: { connector: de-9, primitive: serial-de9 }
  c14: { connector: c14, primitive: power-c14 }
models:
  r1:
    mount: 19in
    size: { units: 1 }
    ports:
      fp: { type: rj }
      eth0..1: { type: rj, side: rear }
      sfp1: { type: sfp, side: rear }
      con: { type: de9, side: rear }
    faces:
      front: { template: server }
      rear:
        template: server
        motherboard: { network: [eth0, sfp1, eth0, nope, fp] }
devices:
  d: { model: r1 }
```

### `case.yaml`

```yaml
title: "A template's lists take ports of their side and drawing, once each, and every port of the side: a cage in `network`, a port named twice, a name that is no port, a front port in a rear list, and ports left out"
spec: ["6.3"]
class: renderer
root: root.network.yaml
expect:
  errors:
    - { code: template-port-type, file: root.network.yaml }
    - { code: unknown-port, file: root.network.yaml }
    - { code: port-on-other-side, file: root.network.yaml }
    - { code: port-placed-twice, file: root.network.yaml }
    - { code: port-not-placed, file: root.network.yaml }
    - { code: port-not-placed, file: root.network.yaml }
    - { code: port-not-placed, file: root.network.yaml }
```

<a name="server-template-size"></a>

## Server template size

**Error case** · renderer · [6.3](../yaml-spec.md#template-server)

The server template draws rack gear of 1 to 6 units, or a tower: refused at 7U, with a preset of another height, a tower preset on rack gear, and a rack preset on a tower.

**Expected outcome** Reject with `template-size`. Match all 4 errors.

### `root.network.yaml`

```yaml
network: 1
types:
  rj: { connector: rj45, primitive: rj45 }
  sfp: { cage: sfp+ }
  sfp28: { cage: sfp28 }
  usb: { connector: usb-a, primitive: usb-a }
  vga: { connector: vga, primitive: vga }
  de9: { connector: de-9, primitive: serial-de9 }
  c14: { connector: c14, primitive: power-c14 }
models:
  r7:
    mount: 19in
    size: { units: 7 }
    faces: { front: { template: server } }
  r2:
    mount: 19in
    size: { units: 2 }
    faces: { front: { template: server, preset: dell-4u } }
  r1:
    mount: 19in
    size: { units: 1 }
    faces: { front: { template: server, preset: hp-tower } }
  t:
    size: { width: 200, height: 430 }
    faces: { front: { template: server, preset: dell-2u } }
devices:
  a: { model: r7 }
  b: { model: r2 }
  c: { model: r1 }
  d: { model: t }
```

### `case.yaml`

```yaml
title: "The server template draws rack gear of 1 to 6 units, or a tower: refused at 7U, with a preset of another height, a tower preset on rack gear, and a rack preset on a tower"
spec: ["6.3"]
class: renderer
root: root.network.yaml
expect:
  errors:
    - { code: template-size, file: root.network.yaml }
    - { code: template-size, file: root.network.yaml }
    - { code: template-size, file: root.network.yaml }
    - { code: template-size, file: root.network.yaml }
```

<a name="space-in-overlay"></a>

## Space in overlay

**Error case** · renderer · [3.6.4](../yaml-spec.md#how-a-container-is-drawn)

A space in an overlay is an error, and so is space-between.

**Expected outcome** Reject with `space-in-overlay`, `wrong-shape`. Match all 2 errors.

### `root.network.yaml`

```yaml
network: 1
models:
  box:
    size: { width: 100, height: 50 }
    faces:
      front:
        layout:
          - overlay: { items: [{ panel: { width: 10, height: 10 } }, { space: 4 }] }
          - overlay: { justify: space-between, items: [{ panel: { width: 10, height: 10 } }] }
devices:
  d: { model: box }
```

### `case.yaml`

```yaml
title: "A space in an overlay is an error, and so is space-between"
spec: ["3.6.4"]
class: renderer
root: root.network.yaml
expect:
  errors:
    - { code: space-in-overlay, file: root.network.yaml }
    - { code: wrong-shape, file: root.network.yaml }
```
