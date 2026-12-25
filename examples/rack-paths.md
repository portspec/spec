# Route through rack hardware

[Examples](README.md) · [Files](#files) · [What changed](changes.md)

Blue connects two front ports. Orange connects the top switch to the rear of a server.

<a name="loose"></a>

## One loose end

**Scene** `loose`

![One loose end on the example rack](drawings/rack-paths-loose.png)

The lead on port 3 hangs free for 140 mm. The free end stands 70 mm in front of the face.

**Fields** [`links.spare.ends`](../yaml-spec.md#routes) · [`links.spare`](../yaml-spec.md#links)

<a name="ring"></a>

## Use a rack ring

**Scene** `ring`

![Use a rack ring on the example rack](drawings/rack-paths-ring.png)

Blue passes through the ring mounted at unit 5. The route references the ring by its rack and ID.

**Fields** [`scenes.ring.routes.office.via`](../yaml-spec.md#routes) · [`racks.main.rings`](../yaml-spec.md#racks)

<a name="brush"></a>

## Cross through a brush panel

**Scene** `brush`

![Cross through a brush panel on the example rack](drawings/rack-paths-brush.png)

The orange cable passes through the brush panel at unit 4 to reach the rear socket.

**Fields** [`scenes.brush.routes.lab.via`](../yaml-spec.md#routes) · [`racks.main.panels`](../yaml-spec.md#racks) · [`links.lab.ends`](../yaml-spec.md#links)

<a name="nearest"></a>

## Automatic brush crossing

**Scene** `nearest`

![Automatic brush crossing on the example rack](drawings/rack-paths-nearest.png)

Without a manual stop, the renderer selects the rack’s only brush panel.

**Fields** [`links.lab.ends`](../yaml-spec.md#routes) · [`racks.main.panels`](../yaml-spec.md#racks)

<a name="files"></a>

## Files

### [rack-paths.network.yaml](rack-paths.network.yaml)

```yaml
network: 1
types:
  lan: { connector: rj45, primitive: rj45 }
models:
  switch:
    role: switch
    size: { units: 1 }
    ports: { p1..4: { type: lan } }
  server: { size: { units: 1 }, ports: { uplink: { type: lan, side: rear } } }
racks:
  main: { type: open-rack, units: 8, rings: { right-5: { side: right, u: 5, z: 60 } }, panels: { brush-4: { type: brush, u: 4 } } }
devices:
  top: { model: switch, in: main, u: 8 }
  bottom: { model: switch, in: main, u: 1 }
  host: { model: server, in: main, u: 2 }
links:
  office: { ends: [top/p1, bottom/p1], length: 3, color: "#1663b8" }
  lab: { ends: [top/p2, host/uplink], length: 2, color: "#c25b10" }
  spare: { ends: [top/p3, { loose: 140, z: 70 }] }
scenes:
  loose:
    layout: [main]
    routes: { office: { hide: true }, lab: { hide: true } }
  ring:
    layout: [main]
    routes: { office: { via: [main/right-5] }, lab: { hide: true }, spare: { hide: true } }
  brush:
    layout: [main]
    routes: { lab: { via: [main/brush-4] }, office: { hide: true }, spare: { hide: true } }
  nearest:
    layout: [main]
    routes: { office: { hide: true }, spare: { hide: true } }
```
