# Arrange switch ports

[Examples](README.md) · [Files](#files) · [What changed](changes.md)

The grid arranges eight ports in two rows.

<a name="panel"></a>

## Number the top row with odd ports

**Scene** `panel`

![A switch with odd numbered ports above the even ones](drawings/face-grid-panel.png)

With `odd-top`, port 1 sits above port 2. Use `odd-bottom` to reverse the rows or `row-major` to number ports across each row.

**Fields** [`models.switch.faces.front.layout`](../yaml-spec.md#grid) · [`models.switch.faces.front.finish`](../yaml-spec.md#face-fields)

<a name="files"></a>

## Files

### [face-grid.network.yaml](face-grid.network.yaml)

```yaml
network: 1
types:
  lan: { connector: rj45, primitive: rj45 }
models:
  switch:
    role: switch
    mount: 19in
    size: { units: 1 }
    ports: { p1..8: { type: lan } }
    faces:
      front:
        finish: white
        layout:
          - grid: { ports: p1..8, rows: 2, order: odd-top, gap: 2 }
devices:
  edge: { model: switch }
scenes:
  panel: { layout: [edge] }
```
