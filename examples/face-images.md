# Place a port over a device image

[Examples](README.md) · [Files](#files) · [What changed](changes.md)

This gateway uses two embedded SVGs so the example works offline. In a project with separate
files, replace each quoted data URI with a path such as `./images/front.png`.

<a name="front"></a>

## Align the LAN port

**Scene** `front`

![Gateway with an RJ45 port inside the light rectangle](drawings/face-images-front.png)

The face measures 200 × 40 mm. The socket starts 162 mm from the left and 12 mm from the top.
A cable can connect to `gate/lan`. The green light is part of the picture. Both labels use the standard `label` block, so the text stays editable.

**Fields** [`models.gateway.faces.front.image`](../yaml-spec.md#face-fields) · [`models.gateway.faces.front.exact.ports.lan`](../yaml-spec.md#exact)

<a name="rear"></a>

## Change the back

**Scene** `rear`

![Dark rear panel with vents and a serial number label](drawings/face-images-rear.png)

Remove the `rear` face to reuse the front picture. The LAN socket stays on the front.
For a plain rear panel, replace the rear mapping with `rear: { finish: black }`.

**Fields** [`models.gateway.faces.rear.image`](../yaml-spec.md#face-fields)

<a name="files"></a>

## Files

### [face-images.network.yaml](face-images.network.yaml)

```yaml
network: 1
types: { eth: { name: Ethernet, connector: rj45, primitive: rj45 } }
models:
  gateway:
    size: { width: 200, height: 40 }
    ports: { lan: { type: eth } }
    faces:
      front:
        image: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyMDAiIGhlaWdodD0iNDAiPjxyZWN0IHdpZHRoPSIyMDAiIGhlaWdodD0iNDAiIGZpbGw9IiMyYjY0N2EiLz48Y2lyY2xlIGN4PSIxNCIgY3k9IjIwIiByPSIzIiBmaWxsPSIjOGNmZGFjIi8+PHJlY3QgeD0iMTYwIiB5PSIxMCIgd2lkdGg9IjE4IiBoZWlnaHQ9IjE2IiByeD0iMSIgZmlsbD0iI2NjYyIvPjwvc3ZnPg=="
        exact:
          ports: { lan: { x: 162, y: 12, label-position: none } }
          blocks:
            - { kind: label, text: GATEWAY, x: 24, y: 15, width: 48, height: 10, color: "#ffffff" }
      rear:
        image: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyMDAiIGhlaWdodD0iNDAiPjxyZWN0IHdpZHRoPSIyMDAiIGhlaWdodD0iNDAiIGZpbGw9IiMyNzM3NDUiLz48cGF0aCBkPSJNMTQgMTNoNzVtLTc1IDVoNzVtLTc1IDVoNzVtLTc1IDVoNzUiIHN0cm9rZT0iIzEwMTkyMiIgc3Ryb2tlLXdpZHRoPSIyIi8+PHJlY3QgeD0iMTQyIiB5PSIxMyIgd2lkdGg9IjQyIiBoZWlnaHQ9IjE0IiBmaWxsPSIjZGRkIi8+PC9zdmc+"
        exact:
          blocks:
            - { kind: label, text: GW-001, x: 145, y: 16, width: 36, height: 8 }
devices: { gate: { model: gateway } }
scenes:
  front: { layout: [gate], view: front }
  rear: { layout: [gate], view: rear }
```
