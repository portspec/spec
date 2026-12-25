# Compare three cable routes

[Examples](README.md) · [Files](#files) · [What changed](changes.md)

All three views show the same cables, a 3 m office lead and a 2 m lab lead. See the [routing guide](guides/cable-routing.md).

[Direct](#straight) · [Edge bundle](#grouped) · [Selected guide](#tray)

<a name="straight"></a>

## Direct

**Scene** `straight`

![Two cables run between ports 1 and 2 of two switches next to the right rail.](drawings/cable-routing-straight.png)

Each cable runs directly between its ports. The renderer chooses the drawn length.

**Fields** [`scenes.straight.routing`](../yaml-spec.md#routes) · [`links.office.length`](../yaml-spec.md#lengths)

<a name="grouped"></a>

## Edge bundle

**Scene** `grouped`

![Two leads turn out to the right, share the run beside the rack and turn back in.](drawings/cable-routing-grouped.png)

Both cables follow the same rack edge between the switches.

**Fields** [`scenes.grouped.routing`](../yaml-spec.md#join-points)

<a name="tray"></a>

## Selected guide

**Scene** `tray`

![Both leads sweep left to a shared guide and turn back toward the lower switch.](drawings/cable-routing-tray.png)

The list `[office, lab]` sends both cables through `left` at (16, 210, 70) mm.
Only `office` has a drawn length override of 1,100 mm. Its physical length remains 3 m.

**Fields** [`scenes.tray.join-points`](../yaml-spec.md#join-points) · [`scenes.tray.routes.office.length`](../yaml-spec.md#lengths) · [`links.office.length`](../yaml-spec.md#lengths)

<a name="files"></a>

## Files

### [cable-routing.network.yaml](cable-routing.network.yaml)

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

[Keep service history in a separate file](equipment.md)
