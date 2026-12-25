# Project records

[Conformance suite](README.md)

<a name="office"></a>

## Office

**Example** · reader · [19.2](../yaml-spec.md#one-office-with-an-imported-journal)

This project connects devices, rooms and purchases across two files. The AP takes its history from an imported journal.

**Expected outcome** Accept. Resolve both racks in the closet, the printer on the staff WLAN and the AP journal in `maintenance.network.yaml`.

### `root.network.yaml`

```yaml
network: 1
imports:
  - { name: ops, path: ./maintenance.network.yaml }
facilities:
  office: { title: Main office }
rooms:
  closet: { facility: office, title: Equipment room }
  lobby: { facility: office, title: Reception }
types:
  copper: { family: ethernet, connector: rj45, primitive: rj45 }
  radio: { family: wireless }
models:
  switch:
    role: switch
    mount: 19in
    size: { units: 1 }
    ports: { eth1: { type: copper }, eth2: { type: copper } }
  access:
    role: ap
    ports: { lan: { type: copper }, wifi: { type: radio } }
  printer:
    role: host
    ports: { wifi: { type: radio } }
cable-types:
  blue: { ends: [rj45, rj45], vendor: Acme, part-number: "006-B", color: blue }
purchases:
  order-7: { date: 2026-09-10, supplier: Office Supply, reference: "0007" }
racks:
  west: { room: closet, type: rack-cabinet, units: 6, door: none }
  east: { room: closet, type: open-rack, units: 4 }
devices:
  core:
    model: switch
    in: west
    u: 3
    inventory: { serial: "00071", asset-tag: "SW-01", purchase: order-7 }
  edge: { model: switch, in: east, u: 3 }
  ap:
    model: access
    room: lobby
    journal: ops:ap-service
  reception: { model: printer, room: lobby }
cable-assets:
  cord-1:
    cable: blue
    inventory: { serial: "00081", asset-tag: "CB-01", purchase: order-7 }
    journal:
      routing: { kind: note, date: 2026-09-12, author: Lee, text: Runs under the tray }
  spare:
    cable: blue
    inventory: { asset-tag: "CB-02", status: spare, purchase: order-7 }
links:
  uplink: { ends: [core/eth1, edge/eth1], asset: cord-1 }
  drop: { ends: [edge/eth2, ap/lan], cable: blue }
wlans:
  staff: { ssid: Office, radios: [ap/wifi] }
wireless-links:
  print: { kind: association, wlan: staff, ends: [ap/wifi, reception/wifi] }
scenes:
  cabinets: { layout: [west, east] }
  service: { layout: [cabinets, { item: lobby, kind: room }] }
  overview: { layout: [{ item: office, kind: facility }] }
```

### `maintenance.network.yaml`

```yaml
network: 1
journals:
  ap-service:
    entries:
      visit-1: { kind: maintenance, date: 2026-10-02, author: Sam, text: Replaced bracket, next: 2027-04-02 }
```

### `case.yaml`

```yaml
title: "Two racks, two rooms, WLAN, purchased cords and an imported journal"
spec: ["19.2"]
class: reader
root: root.network.yaml
expect:
  errors: []
  notices: []
  surface:
    entries:
      root.network.yaml#facilities/office:
        members: [root.network.yaml#rooms/closet, root.network.yaml#rooms/lobby]
      root.network.yaml#rooms/closet:
        members: [root.network.yaml#racks/east, root.network.yaml#racks/west]
      root.network.yaml#devices/core:
        refs: {room: root.network.yaml#rooms/closet, purchase: root.network.yaml#purchases/order-7}
        fields: {u: 3}
      root.network.yaml#devices/edge:
        fields: {u: 3}
      root.network.yaml#devices/ap:
        refs: {journal: maintenance.network.yaml#journals/ap-service}
      root.network.yaml#scenes/service:
        shows: [root.network.yaml#scenes/cabinets, root.network.yaml#rooms/lobby]
      root.network.yaml#wireless-links/print:
        refs: {wlan: root.network.yaml#wlans/staff}
        radios:
          - {device: root.network.yaml#devices/ap, port: wifi}
          - {device: root.network.yaml#devices/reception, port: wifi}
      root.network.yaml#links/uplink:
        refs: {asset: root.network.yaml#cable-assets/cord-1}
        cable: root.network.yaml#cable-types/blue
      root.network.yaml#cable-assets/spare:
        refs: {purchase: root.network.yaml#purchases/order-7}
      root.network.yaml#cable-types/blue:
        fields: {vendor: Acme, part-number: "006-B"}
      maintenance.network.yaml#journals/ap-service:
        fields: {entries: {visit-1: {author: Sam}}}
```

<a name="software"></a>

## Software

**Example** · reader · [5.7](../yaml-spec.md#features-releases-and-device-support)

A version and a serial number are identifiers. Resolving release support must preserve their exact spelling.

**Expected outcome** Accept. Resolve `edge-1.10` as supported on `core` and preserve serial `"000712"`.

### `root.network.yaml`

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

### `case.yaml`

```yaml
title: "Installed releases with quoted builds and serials"
spec: ["5.7"]
class: reader
root: root.network.yaml
expect:
  errors: []
  notices: []
  surface:
    entries:
      root.network.yaml#devices/core:
        refs: {release: root.network.yaml#releases/edge-1.10}
        support: supported
        fields: {inventory: {serial: "000712"}}
      root.network.yaml#releases/edge-1.10:
        fields: {version: "1.10", build: "0042"}
```

<a name="wlan-membership"></a>

## Clients on a shared WLAN

**Example** · reader · [10.5](../yaml-spec.md#wireless)

East serves `staff` on its only radio. West selects `w1`. The laptop has one radio. The tablet has two and joins through `w2`. Both use the same WLAN.

**Expected outcome** Accept. Resolve both memberships without choosing between the east and west access points.

### `root.network.yaml`

```yaml
network: 1
types: {radio: {family: wireless}}
models:
  single: {role: host, ports: {wifi: {type: radio}}}
  dual: {role: host, ports: {w1..2: {type: radio}}}
wlans: {staff: {ssid: Office}}
devices:
  east: {model: single, serves: [staff]}
  west: {model: dual, ports: {w1: {serves: [staff]}}}
  laptop: {model: single, wlan: staff}
  tablet: {model: dual, ports: {w2: {wlan: staff}}}
```

### `case.yaml`

```yaml
title: "Clients on a shared WLAN"
spec: ["10.5"]
class: reader
root: root.network.yaml
expect:
  errors: []
  notices: []
  surface:
    entries:
      root.network.yaml#wlans/staff:
        radios:
          - {device: root.network.yaml#devices/east, port: wifi}
          - {device: root.network.yaml#devices/west, port: w1}
      root.network.yaml#devices/laptop:
        memberships: [{port: wifi, wlan: root.network.yaml#wlans/staff}]
      root.network.yaml#devices/tablet:
        memberships: [{port: w2, wlan: root.network.yaml#wlans/staff}]
```

<a name="ambiguous-radio"></a>

## Choose a client radio

**Error case** · reader · [10.5](../yaml-spec.md#wireless)

The tablet has two radios. Set `wlan` under `ports.w1` or `ports.w2` to select one.

**Expected outcome** Reject with `ambiguous-radio` at `devices.tablet.wlan`.

### `root.network.yaml`

```yaml
network: 1
types: {radio: {family: wireless}}
models:
  single: {role: host, ports: {wifi: {type: radio}}}
  dual: {role: host, ports: {w1..2: {type: radio}}}
wlans: {staff: {ssid: Office, radios: [east/wifi, west/wifi]}}
devices:
  east: {model: single}
  west: {model: single}
  tablet: {model: dual, wlan: staff}
```

### `case.yaml`

```yaml
title: "Choose a client radio"
spec: ["10.5"]
class: reader
root: root.network.yaml
expect:
  errors:
    - {code: ambiguous-radio, file: root.network.yaml, line: 10, at: [devices, tablet, wlan]}
```

<a name="duplicate-client"></a>

## Duplicate client assignment

**Error case** · reader · [10.5](../yaml-spec.md#wireless)

An explicit association already identifies the laptop radio as a client. Remove the device assignment to keep the named AP, or remove the association to allow roaming.

**Expected outcome** Reject with `client-already-associated` at `devices.laptop.wlan`.

### `root.network.yaml`

```yaml
network: 1
types: {radio: {family: wireless}}
models:
  single: {role: host, ports: {wifi: {type: radio}}}
  dual: {role: host, ports: {w1..2: {type: radio}}}
wlans: {staff: {ssid: Office, radios: [east/wifi, west/wifi]}}
devices:
  east: {model: single}
  west: {model: single}
  laptop: {model: single, wlan: staff}
wireless-links:
  fixed: {kind: association, wlan: staff, ends: [east/wifi, laptop/wifi]}
```

### `case.yaml`

```yaml
title: "Duplicate client assignment"
spec: ["10.5"]
class: reader
root: root.network.yaml
expect:
  errors:
    - {code: client-already-associated, file: root.network.yaml, line: 10, at: [devices, laptop, wlan]}
```

<a name="duplicate-radio"></a>

## Duplicate radio

**Error case** · reader · [10.5](../yaml-spec.md#wireless)

The WLAN lists `ap/w` twice. Each serving radio can appear only once in the list.

**Expected outcome** Reject with `duplicate-radio`. Report at `root.network.yaml`, `line 5`, `wlans.office.radios.1`.

### `root.network.yaml`

```yaml
network: 1
types: {r: {family: wireless}}
models: {m: {ports: {w: {type: r}}}}
devices: {ap: {model: m}}
wlans: {office: {ssid: Office, radios: [ap/w, ap/w]}}
```

### `case.yaml`

```yaml
title: "Reject duplicate radio"
spec: ["10.5"]
class: reader
root: root.network.yaml
expect:
  errors:
    - {code: duplicate-radio, file: root.network.yaml, line: 5, at: [wlans, office, radios, 1]}
```

<a name="duplicate-tag"></a>

## Duplicate tag

**Error case** · reader · [9.6](../yaml-spec.md#inventory)

Devices `a` and `b` both claim asset tag `"01"`. An inventory lookup must identify one physical owner.

**Expected outcome** Reject with `duplicate-asset-tag`. Report at `root.network.yaml`, `line 3`, `devices.a.inventory.asset-tag`.

### `root.network.yaml`

```yaml
network: 1
models: {m: {role: ap}}
devices: {a: {model: m, inventory: {asset-tag: "01"}}, b: {model: m, inventory: {asset-tag: "01"}}}
```

### `case.yaml`

```yaml
title: "Reject duplicate tag"
spec: ["9.6"]
class: reader
root: root.network.yaml
expect:
  errors:
    - {code: duplicate-asset-tag, file: root.network.yaml, line: 3, at: [devices, a, inventory, asset-tag]}
```

<a name="invalid-purchase"></a>

## Invalid purchase

**Error case** · reader · [9.8](../yaml-spec.md#purchases)

The order uses 29 February 2025. The date has the right shape, but 2025 is not a leap year.

**Expected outcome** Reject with `wrong-shape`. Report at `root.network.yaml`, `line 2`, `purchases.p.date`.

### `root.network.yaml`

```yaml
network: 1
purchases: {p: {date: 2025-02-29}}
```

### `case.yaml`

```yaml
title: "Reject invalid purchase"
spec: ["9.8"]
class: reader
root: root.network.yaml
expect:
  errors:
    - {code: wrong-shape, file: root.network.yaml, line: 2, at: [purchases, p, date]}
```

<a name="missing-place"></a>

## Missing place

**Error case** · reader · [12.5](../yaml-spec.md#composition)

The scene explicitly asks for room `hall`. The file defines no such room.

**Expected outcome** Reject with `unresolved-reference`. Report at `root.network.yaml`, `line 2`, `scenes.s.layout.0.item`.

### `root.network.yaml`

```yaml
network: 1
scenes: {s: {layout: [{item: hall, kind: room}]}}
```

### `case.yaml`

```yaml
title: "Reject missing place"
spec: ["12.5"]
class: reader
root: root.network.yaml
expect:
  errors:
    - {code: unresolved-reference, file: root.network.yaml, line: 2, at: [scenes, s, layout, 0, item]}
```

<a name="product-code"></a>

## Product code

**Error case** · reader · [10.1](../yaml-spec.md#cable-types)

The product code `0007` must be quoted so a YAML reader preserves the leading zeros.

**Expected outcome** Reject with `wrong-shape`. Report at `root.network.yaml`, `line 2`, `cable-types.c.part-number`.

### `root.network.yaml`

```yaml
network: 1
cable-types: {c: {ends: [a, b], part-number: 0007}}
```

### `case.yaml`

```yaml
title: "Reject product code"
spec: ["10.1"]
class: reader
root: root.network.yaml
expect:
  errors:
    - {code: wrong-shape, file: root.network.yaml, line: 2, at: [cable-types, c, part-number]}
```

<a name="unknown-journal"></a>

## Unknown journal

**Error case** · reader · [9.9](../yaml-spec.md#journals)

The journal reference `ops:log` uses a prefix that does not appear in the imports.

**Expected outcome** Reject with `unknown-import-name`. Report at `root.network.yaml`, `line 2`, `facilities.hq.journal`.

### `root.network.yaml`

```yaml
network: 1
facilities: {hq: {journal: ops:log}}
```

### `case.yaml`

```yaml
title: "Reject unknown journal"
spec: ["9.9"]
class: reader
root: root.network.yaml
expect:
  errors:
    - {code: unknown-import-name, file: root.network.yaml, line: 2, at: [facilities, hq, journal]}
```

<a name="unknown-room"></a>

## Unknown room

**Error case** · reader · [9.7](../yaml-spec.md#places)

Rack `r` declares a room that the project never defines.

**Expected outcome** Reject with `unresolved-reference`. Report at `root.network.yaml`, `line 2`, `racks.r.room`.

### `root.network.yaml`

```yaml
network: 1
racks: {r: {room: missing}}
```

### `case.yaml`

```yaml
title: "Reject unknown room"
spec: ["9.7"]
class: reader
root: root.network.yaml
expect:
  errors:
    - {code: unresolved-reference, file: root.network.yaml, line: 2, at: [racks, r, room]}
```
