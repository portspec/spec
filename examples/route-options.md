# Choose a cable path

[Examples](README.md) · [Files](#files) · [What changed](changes.md)

Blue marks `office` and orange marks `lab`. The [basic views](cable-routing.md) use the same ports.

<a name="edges"></a>

## Edge to edge

**Scene** `edges`

![Edge to edge on the example rack](drawings/route-options-edges.png)

The blue cable takes the shorter path along the right edge, crossing the orange cable near its fixed stop.

**Fields** [`scenes.edges.routing`](../yaml-spec.md#join-points)

<a name="crossings"></a>

## Minimize crossings

**Scene** `crossings`

![Minimize crossings on the example rack](drawings/route-options-crossings.png)

The blue cable takes the longer path along the left edge to avoid the orange cable. The orange cable’s stop stays fixed.

**Fields** [`scenes.crossings.routing`](../yaml-spec.md#join-points)

<a name="override"></a>

## Per-link strategy

**Scene** `override`

![Per-link strategy on the example rack](drawings/route-options-override.png)

Blue takes the direct route. Orange still follows the scene’s edge strategy.

**Fields** [`scenes.override.routes.office.strategy`](../yaml-spec.md#routes) · [`scenes.override.routing`](../yaml-spec.md#join-points)

<a name="all"></a>

## All free cables

**Scene** `all`

![All free cables on the example rack](drawings/route-options-all.png)

Every free cable must pass through this guide, including any added later.

**Fields** [`scenes.all.join-points`](../yaml-spec.md#join-points)

<a name="one"></a>

## Only the office cable

**Scene** `one`

![Only the office cable on the example rack](drawings/route-options-one.png)

Only the blue office lead must turn at the tray. Orange can run straight.

**Fields** [`scenes.one.join-points`](../yaml-spec.md#join-points)

<a name="near"></a>

## Optional within reach

**Scene** `near`

![Optional within reach on the example rack](drawings/route-options-near.png)

The projection of each socket path is within 100 mm of the guide. The planner can use the detour if the leads fit.

**Fields** [`scenes.near.join-points`](../yaml-spec.md#join-points)

<a name="far"></a>

## Optional outside reach

**Scene** `far`

![Optional outside reach on the example rack](drawings/route-options-far.png)

Omitting `links` makes the guide optional. Both leads miss its default 40 mm reach and take the direct path.

**Fields** [`scenes.far.join-points`](../yaml-spec.md#join-points)

<a name="ordered"></a>

## Two guides in order

**Scene** `ordered`

![Two guides in order on the example rack](drawings/route-options-ordered.png)

Both cables pass through the upper guide before the lower one.

**Fields** [`scenes.ordered.join-points`](../yaml-spec.md#join-points)

<a name="empty"></a>

## Skip the guides

**Scene** `empty`

![Skip the guides on the example rack](drawings/route-options-empty.png)

An empty path explicitly exempts blue from the shared guide. Only orange turns at it.

**Fields** [`scenes.empty.routes.office.via`](../yaml-spec.md#routes) · [`scenes.empty.join-points`](../yaml-spec.md#join-points)

<a name="point"></a>

## Manual point

**Scene** `point`

![Manual point on the example rack](drawings/route-options-point.png)

The blue cable passes through a point measured from the scene’s top left. Its depth is implicit.

**Fields** [`scenes.point.routes.office.via`](../yaml-spec.md#routes)

<a name="depth"></a>

## Point with depth

**Scene** `depth`

![Point with depth on the example rack](drawings/route-options-depth.png)

The third coordinate puts the stop 90 mm out from the face. The front view shows only its horizontal and vertical position.

**Fields** [`scenes.depth.routes.office.via`](../yaml-spec.md#routes)

<a name="replace"></a>

## Replace a child route

**Scene** `replace`

![Replace a child route on the example rack](drawings/route-options-replace.png)

The parent replaces the child’s `office` route with `hide: true`. The child alone still shows both cables.

**Fields** [`scenes.replace.routes.office.hide`](../yaml-spec.md#routes) · [`scenes.replace.layout`](../yaml-spec.md#composition)

<a name="multi"></a>

## Ordered manual stops

**Scene** `multi`

![Ordered manual stops on the example rack](drawings/route-options-multi.png)

The cable follows the stops in list order. Coordinates are relative to the scene.

**Fields** [`scenes.multi.routes.office.via`](../yaml-spec.md#routes)

<a name="fallback"></a>

## Optional detour cannot fit

**Scene** `fallback`

![Optional detour cannot fit on the example rack](drawings/route-options-fallback.png)

The 500 mm drawn lead cannot reach a point 900 mm in front. Because the guide is optional, the renderer retries without it.

**Fields** [`scenes.fallback.join-points`](../yaml-spec.md#join-points) · [`scenes.fallback.routes.office.length`](../yaml-spec.md#lengths)

<a name="slack"></a>

## Extra slack

**Scene** `slack`

![Extra slack on the example rack](drawings/route-options-slack.png)

The route overrides the cable type’s slack in millimetres. A front view may hide slack taken up in depth.

**Fields** [`scenes.slack.routes.office.slack`](../yaml-spec.md#routes)

<a name="hide"></a>

## Hide one cable

**Scene** `hide`

![Hide one cable on the example rack](drawings/route-options-hide.png)

The orange link remains visible. The blue cable stays connected and is hidden in this scene only.

**Fields** [`scenes.hide.routes.office.hide`](../yaml-spec.md#routes) · [`scenes.hide.routes.lab.hide`](../yaml-spec.md#routes)

<a name="exit-down"></a>

## Exit down / up

**Scene** `exit-down`

![Exit down / up on the example rack](drawings/route-options-exit-down.png)

The blue cable leaves the first socket downward and the second upward.

**Fields** [`scenes.exit-down.routes.office.from-exit`](../yaml-spec.md#routes) · [`scenes.exit-down.routes.office.to-exit`](../yaml-spec.md#routes)

<a name="exit-up"></a>

## Exit up / down

**Scene** `exit-up`

![Exit up / down on the example rack](drawings/route-options-exit-up.png)

The blue cable leaves the first socket upward and the second downward.

**Fields** [`scenes.exit-up.routes.office.from-exit`](../yaml-spec.md#routes) · [`scenes.exit-up.routes.office.to-exit`](../yaml-spec.md#routes)

<a name="exit-left"></a>

## Exit left / right

**Scene** `exit-left`

![Exit left / right on the example rack](drawings/route-options-exit-left.png)

The blue cable leaves the first socket toward the left and the second toward the right.

**Fields** [`scenes.exit-left.routes.office.from-exit`](../yaml-spec.md#routes) · [`scenes.exit-left.routes.office.to-exit`](../yaml-spec.md#routes)

<a name="exit-right"></a>

## Exit right / left

**Scene** `exit-right`

![Exit right / left on the example rack](drawings/route-options-exit-right.png)

The blue cable leaves the first socket toward the right and the second toward the left.

**Fields** [`scenes.exit-right.routes.office.from-exit`](../yaml-spec.md#routes) · [`scenes.exit-right.routes.office.to-exit`](../yaml-spec.md#routes)

<a name="files"></a>

## Files

### [route-options.network.yaml](route-options.network.yaml)

```yaml
network: 1
types:
  lan: { connector: rj45, primitive: rj45 }
models:
  switch:
    role: switch
    size: { units: 1 }
    ports: { p1..4: { type: lan } }
racks:
  main: { type: open-rack, units: 8 }
devices:
  top: { model: switch, in: main, u: 8 }
  bottom: { model: switch, in: main, u: 1 }
links:
  office: { ends: [top/p1, bottom/p1], length: 3, color: "#1663b8" }
  lab: { ends: [top/p2, bottom/p2], length: 2, color: "#c25b10" }
scenes:
  edges:
    layout: [main]
    routing: edge-direct
    routes:
      lab: { via: [{ x: 590, y: 210, z: 110 }] }
  crossings:
    layout: [main]
    routing: edge-min-crossings
    routes:
      lab: { via: [{ x: 590, y: 210, z: 110 }] }
  override:
    layout: [main]
    routing: edge-direct
    routes: { office: { strategy: direct } }
  all:
    layout: [main]
    join-points: [{ id: tray, x: 260, y: 210, links: all }]
  one:
    layout: [main]
    join-points: [{ id: tray, x: 260, y: 210, links: [office] }]
  near:
    layout: [main]
    join-points:
      - { id: near, x: 430, y: 200, z: 75, links: optional, reach: 100 }
  far:
    layout: [main]
    join-points: [{ id: far, x: 260, y: 210 }]
  ordered:
    layout: [main]
    join-points:
      - { id: upper, x: 310, y: 130, links: all }
      - { id: lower, x: 310, y: 290, links: all }
  empty:
    layout: [main]
    join-points: [{ id: mid, x: 260, y: 210, links: all }]
    routes: { office: { via: [] } }
  point:
    layout: [main]
    routes: { office: { via: [{ x: 390, y: 210 }] } }
  depth:
    layout: [main]
    routes: { office: { via: [{ x: 350, y: 210, z: 90 }] } }
  replace:
    layout: [point]
    routes: { office: { hide: true } }
  multi:
    layout: [main]
    routes: { office: { via: [{ x: 390, y: 155, z: 80 }, { x: 390, y: 265, z: 80 }] } }
  fallback:
    layout: [main]
    join-points: [{ id: high, x: 260, y: 200, z: 900, reach: 250 }]
    routes: { office: { length: 500 }, lab: { hide: true } }
  slack:
    layout: [main]
    routes: { office: { slack: 60 } }
  hide:
    layout: [main]
    routes:
      office: { hide: true }
      lab: { hide: false }
  exit-down:
    layout: [main]
    routes:
      office:
        from-exit: down
        to-exit: up
  exit-up:
    layout: [main]
    routes:
      office:
        from-exit: up
        to-exit: down
  exit-left:
    layout: [main]
    routes:
      office:
        from-exit: left
        to-exit: right
  exit-right:
    layout: [main]
    routes:
      office:
        from-exit: right
        to-exit: left
```
