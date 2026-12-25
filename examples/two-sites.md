# Join two sites

[Examples](README.md) · [Files](#files) · [What changed](changes.md)

Both sites call their rack `main` and their switch `edge`. Save the three files together. Open `two-sites.network.yaml`.

<a name="both"></a>

## Connect the racks

**Scene** `both`

![One uplink joins the two switches labeled North and South.](drawings/two-sites-both.png)

The import name identifies each switch. The uplink runs from port 8 in North to port 1 in South.

**Fields** [`imports`](../yaml-spec.md#imports) · [`scenes.both.layout`](../yaml-spec.md#several-racks) · [`links.uplink.ends`](../yaml-spec.md#links)

<a name="service"></a>

## Add a work note

**Scene** `service`

![The two imported closet views with an inspection note and a warning sticker.](drawings/two-sites-service.png)

This view places each site's `closet` scene. The note and sticker appear only here. The printed switch labels stay in both views.

**Fields** [`scenes.service.layout`](../yaml-spec.md#placing-a-whole-scene) · [`scenes.service.notes`](../yaml-spec.md#labels-and-notes) · [`scenes.service.stickers`](../yaml-spec.md#labels-and-notes)

<a name="files"></a>

## Files

### [two-sites.network.yaml](two-sites.network.yaml)

```yaml
network: 1
imports:
  - { name: north, path: ./north.network.yaml }
  - { name: south, path: ./south.network.yaml }
links:
  uplink: { ends: [north:edge/p8, south:edge/p1], color: "#286aa3" }
scenes:
  both: { layout: [north:main, south:main] }
  service:
    layout: [north:closet, south:closet]
    notes:
      visit: { text: Check port 8, position: { left: 80, top: 4 } }
    stickers:
      warning: { icon: warning, width: 24, height: 24, position: { left: 48, top: 8 } }
```

### [north.network.yaml](north.network.yaml)

```yaml
network: 1
types:
  lan: { connector: rj45, primitive: rj45 }
models:
  switch:
    role: switch
    mount: 19in
    size: { units: 1 }
    ports: { p1..8: { type: lan } }
racks:
  main: { type: open-rack, units: 3 }
devices:
  edge: { model: switch, in: main, u: 2, label: { text: North, size: 7, height: 14 } }
scenes:
  closet: { layout: [main] }
```

### [south.network.yaml](south.network.yaml)

```yaml
network: 1
types:
  lan: { connector: rj45, primitive: rj45 }
models:
  switch:
    role: switch
    mount: 19in
    size: { units: 1 }
    ports: { p1..8: { type: lan } }
racks:
  main: { type: open-rack, units: 3 }
devices:
  edge: { model: switch, in: main, u: 2, label: { text: South, size: 7, height: 14 } }
scenes:
  closet: { layout: [main] }
```
