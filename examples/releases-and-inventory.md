# Check a switch before an upgrade

[Examples](README.md) · [Files](#files) · [What changed](changes.md)

The [two switches](mixed-racks.md) have different hardware revisions and installed releases.

<a name="support"></a>

## Can both switches run LACP?

| Device | Serial | Revision | Installed | VLANs | LACP |
| --- | --- | --- | --- | --- | --- |
| core | `000712` | B | 1.10 | Yes | Two ports per group |
| edge | `000713` | A | 1.9 | Yes | No |

Only the core switch supports LACP, with two ports per group. Release 1.10 is unsupported on the edge switch’s revision A hardware.
Quote serial numbers to preserve leading zeros.

**Fields** [`features.lacp`](../yaml-spec.md#features) · [`releases`](../yaml-spec.md#releases) · [`models.acme/edge.releases`](../yaml-spec.md#support) · [`devices.core.inventory`](../yaml-spec.md#inventory)

<a name="room"></a>

## Identify the installed cable

**Scene** `room`

![A single uplink connects the two inventoried switches.](drawings/releases-and-inventory-room.png)

The lead between the switches is asset `CB-01`. Its serial number is `000089`.
Compare the [same drawing without asset data](mixed-racks.md#room).

**Fields** [`links.uplink.inventory`](../yaml-spec.md#inventory) · [`scenes.room.layout`](../yaml-spec.md#several-racks)

<a name="west-only"></a>

## Isolate the core switch

**Scene** `west-only`

![Only the cabinet containing the core switch is visible.](drawings/releases-and-inventory-west-only.png)

The west cabinet holds the revision B switch.

**Fields** [`devices.core.release`](../yaml-spec.md#support) · [`scenes.west-only.layout`](../yaml-spec.md#layout)

<a name="files"></a>

## Files

### [releases-and-inventory.network.yaml](releases-and-inventory.network.yaml)

```yaml
network: 1
features:
  vlan: { name: VLANs, means: "Carries tagged 802.1Q traffic.", group: switching }
  lacp: { name: LACP, means: "Negotiates an aggregate link.", group: switching }
releases:
  edge-1.9:
    system: acme-edge
    version: "1.9"
    features: { vlan: yes, lacp: no }
  edge-1.10:
    system: acme-edge
    version: "1.10"
    build: "0042"
    date: 2026-09-07
    features: { vlan: yes, lacp: yes }
types:
  copper: { family: ethernet, connector: rj45, primitive: rj45 }
models:
  acme/edge:
    role: switch
    mount: 19in
    size: { units: 1 }
    ports:
      eth1..8: { type: copper }
    releases:
      - edge-1.9
      - release: edge-1.10
        revision: "B"
        features:
          lacp: { is: partial, note: "Two ports per group." }
      - { release: edge-1.10, revision: "A", support: no }
cable-types:
  patch: { ends: [rj45, rj45], color: "#2463a5" }
racks:
  west: { type: rack-cabinet, units: 6, door: none }
  east: { type: open-rack, units: 4 }
devices:
  core:
    model: acme/edge
    in: west
    u: 3
    release: edge-1.10
    inventory: { serial: "000712", asset-tag: "SW-01", revision: "B", status: active }
  edge:
    model: acme/edge
    in: east
    u: 3
    release: edge-1.9
    inventory: { serial: "000713", asset-tag: "SW-02", revision: "A", status: active }
links:
  uplink:
    ends: [core/eth8, edge/eth1]
    cable: patch
    inventory: { serial: "000089", asset-tag: "CB-01", status: active, installed: 2026-09-12 }
scenes:
  room: { title: Equipment room, layout: [west, east] }
  west-only: { layout: [west] }
```

[Trace an office connection](office.md)
