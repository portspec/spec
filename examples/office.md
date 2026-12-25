# Trace a printer through a small office

[Examples](README.md) · [Files](#files) · [What changed](changes.md)

The printer at reception connects over Wi-Fi. Two wired links connect the access point to the core switch.
Keep [the maintenance journal](equipment.md#journal-source) beside the office file.

<a name="cabinets"></a>

## Start in the equipment room

**Scene** `cabinets`

![Two switches connected by the registered blue cable in the equipment room.](drawings/office-cabinets.png)

Order `0007` covers the core switch and two cables. One connects the switches. The other is a spare.

**Fields** [`scenes.cabinets.layout`](../yaml-spec.md#several-racks) · [`racks.west.room`](../yaml-spec.md#places) · [`links.uplink.asset`](../yaml-spec.md#purchases)

<a name="service"></a>

## Follow the printer to the core

**Scene** `service`

![Two wired links reach the access point. A dotted line connects the printer.](drawings/office-service.png)

Follow the dotted line from the printer to the access point. The label `Office` is the SSID. Two patch leads complete the path to the core switch.

| From | To | Connection |
| --- | --- | --- |
| `reception/wifi` | `ap/wifi` | Staff WLAN with SSID `Office` |
| `ap/lan` | `edge/eth2` | Blue patch lead |
| `edge/eth1` | `core/eth1` | Registered asset `CB-01` |

For the access point's next visit see [its maintenance history](equipment.md#visit).

**Fields** [`scenes.service.layout`](../yaml-spec.md#composition) · [`devices.ap.serves`](../yaml-spec.md#devices) · [`devices.reception.wlan`](../yaml-spec.md#wireless) · [`devices.ap.journal`](../yaml-spec.md#journals)

<a name="overview"></a>

## Include the entire facility

**Scene** `overview`

![The facility includes the same four devices, two patch leads and the Wi-Fi connection.](drawings/office-overview.png)

Both views show the same equipment today. If the office adds a room, the facility view includes it automatically.
The service view still shows only the cabinets and reception.

**Fields** [`facilities.office`](../yaml-spec.md#places) · [`rooms.lobby`](../yaml-spec.md#places) · [`scenes.overview.layout`](../yaml-spec.md#composition)

<a name="stock"></a>

## Reconcile the purchase

| Item | Asset tag | Where to find it |
| --- | --- | --- |
| Core switch | SW-01 | West cabinet, unit 3 |
| Installed cord | CB-01 | Uplink, under the tray |
| Spare cord | CB-02 | In stock, with no endpoints |

The access point uses the same cable type. Its link has no asset reference, so `CB-02` remains in stock.

**Fields** [`purchases.order-7`](../yaml-spec.md#purchases) · [`cable-assets.spare`](../yaml-spec.md#purchases) · [`cable-assets.cord-1.journal`](../yaml-spec.md#journals) · [`cable-types.blue`](../yaml-spec.md#cable-types)

<a name="files"></a>

## Files

Also download [maintenance.network.yaml](equipment.md#journal-source) from the journal example.

### [office.network.yaml](office.network.yaml)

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
    serves: [staff]
    room: lobby
    journal: ops:ap-service
  reception: { model: printer, room: lobby, wlan: staff }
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
  staff: { ssid: Office }
scenes:
  cabinets: { layout: [west, east] }
  service: { layout: [cabinets, { item: lobby, kind: room }] }
  overview: { layout: [{ item: office, kind: facility }] }
```

[Return to all examples](README.md)
