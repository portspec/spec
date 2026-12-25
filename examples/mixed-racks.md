# Connect two racks

[Examples](README.md) · [Files](#files) · [What changed](changes.md)

A patch lead connects `core/eth8` in the six-unit cabinet to `edge/eth1` in the four-unit open rack.

<a name="room"></a>

## See the whole room

**Scene** `room`

![A cable crosses from the cabinet on the left to the open rack on the right.](drawings/mixed-racks-room.png)

Both switches sit three units from the bottom. The uplink appears because both ends are visible.

**Fields** [`scenes.room.layout`](../yaml-spec.md#several-racks) · [`racks.east.type`](../yaml-spec.md#racks) · [`links.uplink.ends`](../yaml-spec.md#links) · [`cable-types.patch`](../yaml-spec.md#cable-types)

<a name="west-only"></a>

## Inspect the west cabinet

**Scene** `west-only`

![The west cabinet and its switch, with no visible uplink.](drawings/mixed-racks-west-only.png)

This view omits the east rack and the uplink. The connection still exists in the project.

**Fields** [`scenes.west-only.layout`](../yaml-spec.md#layout) · [`links.uplink`](../yaml-spec.md#links)

<a name="files"></a>

## Files

### [mixed-racks.network.yaml](mixed-racks.network.yaml)

```yaml
network: 1
types:
  copper: { family: ethernet, connector: rj45, primitive: rj45 }
models:
  acme/edge:
    role: switch
    mount: 19in
    size: { units: 1 }
    ports:
      eth1..8: { type: copper }
cable-types:
  patch: { ends: [rj45, rj45], color: "#2463a5" }
racks:
  west: { type: rack-cabinet, units: 6, door: none }
  east: { type: open-rack, units: 4 }
devices:
  core: { model: acme/edge, in: west, u: 3 }
  edge: { model: acme/edge, in: east, u: 3 }
links:
  uplink: { ends: [core/eth8, edge/eth1], cable: patch }
scenes:
  room: { title: Equipment room, layout: [west, east] }
  west-only: { layout: [west] }
```

[Compare cable paths](cable-routing.md)
