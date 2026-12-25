# Mount one switch

[Examples](README.md) · [Files](#files) · [What changed](changes.md)

A four-port switch occupies one unit in a four-unit rack.

<a name="front"></a>

## Find unit 2

**Scene** `front`

![One switch in the second slot from the bottom of a four-unit rack.](drawings/first-rack-front.png)

Rack units count from the bottom. At `u: 2` the switch has one empty unit below it and two above.
The range `p1..4` defines the four ports.

**Fields** [`devices.edge.u`](../yaml-spec.md#devices) · [`racks.main.units`](../yaml-spec.md#racks) · [`models.switch.ports`](../yaml-spec.md#ports) · [`scenes.front.layout`](../yaml-spec.md#layout)

<a name="files"></a>

## Files

### [first-rack.network.yaml](first-rack.network.yaml)

```yaml
network: 1
types:
  lan: { connector: rj45, primitive: rj45 }
models:
  switch:
    role: switch
    mount: 19in
    size: { units: 1 }
    ports: { p1..4: { type: lan } }
racks:
  main: { type: open-rack, units: 4 }
devices:
  edge: { model: switch, in: main, u: 2 }
scenes:
  front: { layout: [main] }
```

[Connect a second rack](mixed-racks.md)
