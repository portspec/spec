# Draw a mesh without a layout

[Examples](README.md) · [Files](#files) · [What changed](changes.md)

Three access points serve 24 clients on the `Staff` network. Each AP sets `serves: [staff]` on its `wifi` port. Each client sets `wlan: staff`.

<a name="overview"></a>

## Automatic overview

**Overview**

![Three access points joined by bridges above four rows of six clients on Staff.](drawings/automatic-overview.png)

The overview uses device IDs as labels. The `Staff` badge shows which network a client joined. It can roam between all three access points.

For a closer look at the studio or the bridges, see [the same mesh with scenes](wireless-mesh.md#mesh).

**Fields** [`devices`](../yaml-spec.md#the-overview) · [`devices.office-ap.ports.wifi.serves`](../yaml-spec.md#ports-on-a-device) · [`wlans.staff`](../yaml-spec.md#wireless) · [`devices.laptop-01.wlan`](../yaml-spec.md#devices)

<a name="files"></a>

## Files

### [automatic.network.yaml](automatic.network.yaml)

```yaml
network: 1
types:
  radio: { family: wireless }

models:
  access:
    role: ap
    ports:
      wifi: { type: radio }
      backhaul1: { type: radio }
      backhaul2: { type: radio }
  client:
    role: host
    ports: { wifi: { type: radio } }

devices:
  studio-ap: { model: access, ports: { wifi: { serves: [staff] } } }
  office-ap: { model: access, ports: { wifi: { serves: [staff] } } }
  shop-ap: { model: access, ports: { wifi: { serves: [staff] } } }
  laptop-01: { model: client, wlan: staff }
  laptop-02: { model: client, wlan: staff }
  laptop-03: { model: client, wlan: staff }
  laptop-04: { model: client, wlan: staff }
  laptop-05: { model: client, wlan: staff }
  laptop-06: { model: client, wlan: staff }
  phone-01: { model: client, wlan: staff }
  phone-02: { model: client, wlan: staff }
  phone-03: { model: client, wlan: staff }
  tablet-01: { model: client, wlan: staff }
  tablet-02: { model: client, wlan: staff }
  printer-01: { model: client, wlan: staff }
  laptop-07: { model: client, wlan: staff }
  laptop-08: { model: client, wlan: staff }
  laptop-09: { model: client, wlan: staff }
  phone-04: { model: client, wlan: staff }
  phone-05: { model: client, wlan: staff }
  printer-02: { model: client, wlan: staff }
  tablet-03: { model: client, wlan: staff }
  tablet-04: { model: client, wlan: staff }
  tablet-05: { model: client, wlan: staff }
  scanner-01: { model: client, wlan: staff }
  scanner-02: { model: client, wlan: staff }
  printer-03: { model: client, wlan: staff }

wlans:
  staff: { ssid: Staff }

wireless-links:
  studio-office: { kind: bridge, ends: [studio-ap/backhaul1, office-ap/backhaul1] }
  studio-shop: { kind: bridge, ends: [studio-ap/backhaul2, shop-ap/backhaul1] }
  office-shop: { kind: bridge, ends: [office-ap/backhaul2, shop-ap/backhaul2] }
```
