# Trace 24 Wi-Fi clients across a mesh

[Examples](README.md) · [Files](#files) · [What changed](changes.md)

Start with the [automatic overview](automatic.md#overview) for the same network without scenes, sizes or labels.

One WLAN covers the studio, office and workshop. All three access points advertise `Staff`. Each client joins with `wlan: staff`. Only the three bridges need entries in `wireless-links`.

<a name="studio"></a>

## One access point, 12 clients

**Scene** `studio`

![Six laptops, three phones, two tablets and a printer connected to the studio access point.](drawings/wireless-mesh-studio.png)

The studio scene groups 12 clients with one access point. The dotted lines show WLAN membership. A laptop can roam to the office without a change to its YAML.

**Fields** [`devices.laptop-01.wlan`](../yaml-spec.md#wireless) · [`devices.printer-01.wlan`](../yaml-spec.md#wireless) · [`scenes.studio.layout`](../yaml-spec.md#layout-options)

<a name="roaming"></a>

## A phone between two access points

**Scene** `roaming`

![Phone 01 carries the Staff label below two access points joined by a bridge.](drawings/wireless-mesh-roaming.png)

Phone 01 still has `wlan: staff`. Both access points serve that WLAN. The viewer puts the SSID beside the phone because the layout gives neither AP priority. The dashed line is the bridge between them.

**Fields** [`devices.phone-01.wlan`](../yaml-spec.md#devices) · [`wlans.staff`](../yaml-spec.md#wireless) · [`scenes.roaming.layout`](../yaml-spec.md#layout)

<a name="backhaul"></a>

## Links between access points

**Scene** `backhaul`

![Three dashed bridges form a triangle between the studio, office and workshop access points.](drawings/wireless-mesh-backhaul.png)

Each access point has two radios for links to its neighbors. The three `bridge` records describe the mesh backhaul. They show which nodes can communicate directly. The file does not predict which path traffic will take.

**Fields** [`models.access.ports`](../yaml-spec.md#wireless) · [`wireless-links.office-shop`](../yaml-spec.md#wireless)

<a name="mesh"></a>

## All 24 clients

**Scene** `mesh`

![Twelve clients in the studio, six in the office and six in the workshop, with three wireless bridges between access points.](drawings/wireless-mesh-mesh.png)

The mesh view reuses the studio scene at the top. The office and workshop each add six clients.

Find `Scanner 01` in the bottom row. Its dotted line leads to the workshop AP because they share a layout group. The file records the scanner’s WLAN. It leaves the choice of access point open.

| Layout group | Clients shown | AP radio |
| --- | ---: | --- |
| Studio | 12 | `studio-ap/wifi` |
| Office | 6 | `office-ap/wifi` |
| Workshop | 6 | `shop-ap/wifi` |

**Fields** [`devices.studio-ap.ports.wifi.serves`](../yaml-spec.md#wireless) · [`devices.scanner-01.wlan`](../yaml-spec.md#wireless) · [`scenes.mesh.layout`](../yaml-spec.md#placing-a-whole-scene)

<a name="files"></a>

## Files

### [wireless-mesh.network.yaml](wireless-mesh.network.yaml)

```yaml
network: 1
types:
  radio: { family: wireless }
models:
  access:
    role: ap
    size: { width: 120, height: 62 }
    ports:
      wifi: { type: radio }
      backhaul1: { type: radio }
      backhaul2: { type: radio }
  client:
    role: host
    size: { width: 66, height: 24 }
    ports: { wifi: { type: radio } }
devices:
  studio-ap: { model: access, ports: { wifi: { serves: [staff] } }, label: { text: Studio AP, size: 10, width: 96, height: 24, color: "#c5ecf5" } }
  office-ap: { model: access, ports: { wifi: { serves: [staff] } }, label: { text: Office AP, size: 10, width: 96, height: 24, color: "#c5ecf5" } }
  shop-ap: { model: access, ports: { wifi: { serves: [staff] } }, label: { text: Workshop AP, size: 10, width: 96, height: 24, color: "#c5ecf5" } }

  # Studio
  laptop-01: { model: client, wlan: staff, label: { text: Laptop 01, size: 8, width: 60, height: 16 } }
  laptop-02: { model: client, wlan: staff, label: { text: Laptop 02, size: 8, width: 60, height: 16 } }
  laptop-03: { model: client, wlan: staff, label: { text: Laptop 03, size: 8, width: 60, height: 16 } }
  laptop-04: { model: client, wlan: staff, label: { text: Laptop 04, size: 8, width: 60, height: 16 } }
  laptop-05: { model: client, wlan: staff, label: { text: Laptop 05, size: 8, width: 60, height: 16 } }
  laptop-06: { model: client, wlan: staff, label: { text: Laptop 06, size: 8, width: 60, height: 16 } }
  phone-01: { model: client, wlan: staff, label: { text: Phone 01, size: 8, width: 60, height: 16 } }
  phone-02: { model: client, wlan: staff, label: { text: Phone 02, size: 8, width: 60, height: 16 } }
  phone-03: { model: client, wlan: staff, label: { text: Phone 03, size: 8, width: 60, height: 16 } }
  tablet-01: { model: client, wlan: staff, label: { text: Tablet 01, size: 8, width: 60, height: 16 } }
  tablet-02: { model: client, wlan: staff, label: { text: Tablet 02, size: 8, width: 60, height: 16 } }
  printer-01: { model: client, wlan: staff, label: { text: Printer 01, size: 8, width: 60, height: 16 } }

  # Office
  laptop-07: { model: client, wlan: staff, label: { text: Laptop 07, size: 8, width: 60, height: 16 } }
  laptop-08: { model: client, wlan: staff, label: { text: Laptop 08, size: 8, width: 60, height: 16 } }
  laptop-09: { model: client, wlan: staff, label: { text: Laptop 09, size: 8, width: 60, height: 16 } }
  phone-04: { model: client, wlan: staff, label: { text: Phone 04, size: 8, width: 60, height: 16 } }
  phone-05: { model: client, wlan: staff, label: { text: Phone 05, size: 8, width: 60, height: 16 } }
  printer-02: { model: client, wlan: staff, label: { text: Printer 02, size: 8, width: 60, height: 16 } }

  # Workshop
  tablet-03: { model: client, wlan: staff, label: { text: Tablet 03, size: 8, width: 60, height: 16 } }
  tablet-04: { model: client, wlan: staff, label: { text: Tablet 04, size: 8, width: 60, height: 16 } }
  tablet-05: { model: client, wlan: staff, label: { text: Tablet 05, size: 8, width: 60, height: 16 } }
  scanner-01: { model: client, wlan: staff, label: { text: Scanner 01, size: 8, width: 60, height: 16 } }
  scanner-02: { model: client, wlan: staff, label: { text: Scanner 02, size: 8, width: 60, height: 16 } }
  printer-03: { model: client, wlan: staff, label: { text: Printer 03, size: 8, width: 60, height: 16 } }

wlans:
  staff: { ssid: Staff }

wireless-links:
  studio-office: { kind: bridge, ends: [studio-ap/backhaul1, office-ap/backhaul1] }
  studio-shop: { kind: bridge, ends: [studio-ap/backhaul2, shop-ap/backhaul1] }
  office-shop: { kind: bridge, ends: [office-ap/backhaul2, shop-ap/backhaul2] }

scenes:
  studio:
    layout:
      direction: column
      align: center
      gap: 58
      children:
        - row:
            gap: 24
            items: [laptop-01, laptop-02, laptop-03, laptop-04, laptop-05, laptop-06]
        - row:
            gap: 132
            align: center
            items:
              - column: { gap: 36, items: [phone-01, phone-02, phone-03] }
              - studio-ap
              - column: { gap: 36, items: [tablet-01, tablet-02, printer-01] }
  roaming:
    layout:
      direction: column
      align: center
      gap: 50
      children:
        - row: { gap: 104, items: [studio-ap, office-ap] }
        - phone-01
  backhaul:
    layout:
      direction: column
      align: center
      gap: 96
      children:
        - studio-ap
        - row: { gap: 196, items: [office-ap, shop-ap] }
  mesh:
    layout:
      direction: column
      align: center
      gap: 96
      children:
        - studio
        - row:
            gap: 48
            items:
              - column:
                  align: center
                  gap: 120
                  items:
                    - office-ap
                    - row:
                        gap: 12
                        items: [laptop-07, laptop-08, laptop-09, phone-04, phone-05, printer-02]
              - column:
                  align: center
                  gap: 120
                  items:
                    - shop-ap
                    - row:
                        gap: 12
                        items: [tablet-03, tablet-04, tablet-05, scanner-01, scanner-02, printer-03]
```
