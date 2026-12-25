# Compare a Wi-Fi client and a bridge

[Examples](README.md) · [Files](#files) · [What changed](changes.md)

The access point at the front desk serves a printer on one radio. Its second radio connects to the workshop.

<a name="client"></a>

## Printer on the staff WLAN

**Scene** `client`

![A dotted line labeled Staff connects the access point and the printer.](drawings/wireless-client.png)

The access point has two radios. Its `wifi` port serves `staff` and its `backhaul` port carries the bridge. The printer has one radio, so it can set `wlan: staff` directly.

**Fields** [`devices.desk.ports.wifi.serves`](../yaml-spec.md#wireless) · [`devices.printer.wlan`](../yaml-spec.md#wireless)

<a name="bridge"></a>

## Workshop bridge

**Scene** `bridge`

![A dashed line spans the two radios on the point-to-point bridge.](drawings/wireless-bridge.png)

The two buildings share a point-to-point radio link. A bridge has no `wlan` field.

**Fields** [`wireless-links.shop`](../yaml-spec.md#wireless) · [`scenes.bridge.layout`](../yaml-spec.md#layout)

<a name="files"></a>

## Files

### [wireless.network.yaml](wireless.network.yaml)

```yaml
network: 1
types:
  radio: { family: wireless }
models:
  access:
    role: ap
    size: { width: 90, height: 40 }
    ports: { wifi: { type: radio }, backhaul: { type: radio } }
  printer:
    role: host
    size: { width: 90, height: 40 }
    ports: { wifi: { type: radio } }
devices:
  desk: { model: access, ports: { wifi: { serves: [staff] } }, label: { text: Front desk, size: 5, width: 46, height: 12 } }
  printer: { model: printer, wlan: staff, label: { text: Printer, size: 5, width: 46, height: 12 } }
  workshop: { model: access, label: { text: Workshop, size: 5, width: 46, height: 12 } }
wlans:
  staff: { ssid: Staff }
wireless-links:
  shop: { kind: bridge, ends: [desk/backhaul, workshop/backhaul] }
scenes:
  client: { layout: [desk, printer] }
  bridge: { layout: [desk, workshop] }
```
