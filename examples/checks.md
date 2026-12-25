# Validation examples

Each file triggers the check in its heading. The viewer shows the resulting error or notice.

## [14. Model checks](../yaml-spec.md#compiling-and-checking)

### `model-without-ports-or-role`

```yaml
network: 1
types: { lan: { connector: rj45 } }
models:
  switch: { name: Switch }
```

### `poe-unknown`

```yaml
network: 1
types: { lan: { connector: rj45 } }
models:
  switch: { ports: { p: { type: lan, poe: fake } } }
```

### `poe-not-on-rj45`

```yaml
network: 1
types: { fiber: { connector: lc } }
models: { optical: { ports: { p: { type: fiber, poe: at-in } } } }
```

### `power-not-a-number`

```yaml
network: 1
types: { lan: { connector: rj45 } }
models:
  switch: { role: switch, power: { max: high } }
```

### `poe-budget-without-poe`

```yaml
network: 1
types: { lan: { connector: rj45 } }
models:
  switch: { role: switch, power: { poe-budget: 40 } }
```

### `poe-budget-over-ports`

```yaml
network: 1
types: { lan: { connector: rj45 } }
models:
  switch: { power: { poe-budget: 60 }, ports: { p: { type: lan, poe: af } } }
```

### `poe-out-without-budget`

```yaml
network: 1
types: { lan: { connector: rj45 } }
models:
  switch: { ports: { p: { type: lan, poe: af } } }
```

### `poe-out-above-in`

```yaml
network: 1
types: { lan: { connector: rj45 } }
models:
  switch: { power: { poe-budget: 10 }, ports: {
    a: { type: lan, poe: af-in }, b: { type: lan, poe: at } } }
```

### `passthrough-without-socket`

```yaml
network: 1
types: { radio: { family: wireless } }
models: { panel: { ports: { p1..2: { type: radio } }, passthrough: [[p1,p2]] } }
```

### `passthrough-expected`

```yaml
network: 1
types: { lan: { connector: rj45 } }
models:
  switch: { role: panel, ports: { p1..2: { type: lan } } }
```

## [14.1 Release checks](../yaml-spec.md#checks-for-releases-features-and-inventory)

### `duplicate-feature`

```yaml
network: 1
imports:
  - { name: a, path: releases-and-inventory.network.yaml }
  - { name: b, path: releases-and-inventory.network.yaml }
releases:
  fw: { system: edge, version: "1", features: { a:lacp: no, b:lacp: yes } }
```

### `duplicate-release-support`

```yaml
network: 1
releases: { fw: { system: edge, version: "1" } }
models: { sw: { role: switch, releases: [fw, fw] } }
```

### `release-support-unknown`

```yaml
network: 1
releases: { fw: { system: edge, version: "1" } }
models: { sw: { role: switch } }
devices: { edge: { model: sw, release: fw } }
```

### `release-unsupported`

```yaml
network: 1
releases: { fw: { system: edge, version: "1" } }
models: { sw: { role: switch, releases: [{ release: fw, support: no }] } }
devices: { edge: { model: sw, release: fw } }
```

### `duplicate-asset-tag`

```yaml
network: 1
models: { sw: { role: switch } }
devices:
  west: { model: sw, inventory: { asset-tag: "72" } }
  east: { model: sw, inventory: { asset-tag: "72" } }
```

### `unknown-key`

```yaml
network: 1
releases: { fw: { system: edge, version: "1", typo: yes } }
```

### `unquoted-version`

```yaml
network: 1
releases: { fw: { system: edge, version: 1.2 } }
```

### `duplicate-key`

```yaml
network: 1
releases:
  fw: { system: edge, version: "1", version: "2" }
```

## [14.2 Project checks](../yaml-spec.md#project-checks)

### `duplicate-asset-tag`

```yaml
network: 1
models: { sw: { role: switch } }
devices:
  west: { model: sw, inventory: { asset-tag: "72" } }
  east: { model: sw, inventory: { asset-tag: "72" } }
```

### `cable-length-conflict`

```yaml
network: 1
cable-types: { blue: { ends: [rj45, rj45], part-number: "001" } }
cable-assets: { lead: { cable: blue, length: 3 } }
types: { lan: { connector: rj45 } }
models: { sw: { ports: { p1..2: { type: lan } } } }
devices: { west: { model: sw }, east: { model: sw } }
links:
  first: { ends: [west/p1, east/p1], asset: lead, length: 4 }
```

### `part-number-conflict`

```yaml
network: 1
cable-types: { blue: { ends: [rj45, rj45], part-number: "001" } }
cable-assets: { lead: { cable: blue, inventory: { part-number: "002" } } }
```

### `purchase-date-conflict`

```yaml
network: 1
purchases: { order: { date: 2026-11-05 } }
cable-types: { blue: { ends: [rj45, rj45], part-number: "001" } }
cable-assets: { lead: { cable: blue, inventory: { purchase: order, purchased: 2026-11-06 } } }
```

### `cable-already-linked`

```yaml
network: 1
cable-types: { blue: { ends: [rj45, rj45], part-number: "001" } }
cable-assets: { lead: { cable: blue, length: 3 } }
types: { lan: { connector: rj45 } }
models: { sw: { ports: { p1..2: { type: lan } } } }
devices: { west: { model: sw }, east: { model: sw } }
links:
  first: { ends: [west/p1, east/p1], asset: lead }
  second: { ends: [west/p2, east/p2], asset: lead }
```

### `inactive-cable`

```yaml
network: 1
cable-types: { blue: { ends: [rj45, rj45], part-number: "001" } }
cable-assets: { lead: { cable: blue, inventory: { status: spare } } }
types: { lan: { connector: rj45 } }
models: { sw: { ports: { p1..2: { type: lan } } } }
devices: { west: { model: sw }, east: { model: sw } }
links:
  first: { ends: [west/p1, east/p1], asset: lead }
```

### `ambiguous-radio`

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

### `duplicate-radio`

```yaml
network: 1
types: { wifi: { family: wireless }, lan: { connector: rj45 } }
models: { unit: { ports: { r: { type: wifi }, p: { type: lan } } } }
devices: { ap: { model: unit }, a: { model: unit }, b: { model: unit } }
wlans: { staff: { ssid: Office, radios: [ap/r] } }
wireless-links:
  first: { kind: association, wlan: staff, ends: [ap/r, ap/r] }
```

### `not-a-radio`

```yaml
network: 1
types: { wifi: { family: wireless }, lan: { connector: rj45 } }
models: { unit: { ports: { r: { type: wifi }, p: { type: lan } } } }
devices: { ap: { model: unit }, a: { model: unit }, b: { model: unit } }
wlans: { staff: { ssid: Office, radios: [ap/r] } }
wireless-links:
  first: { kind: association, wlan: staff, ends: [ap/r, a/p] }
```

### `radio-not-serving`

```yaml
network: 1
types: { wifi: { family: wireless }, lan: { connector: rj45 } }
models: { unit: { ports: { r: { type: wifi }, p: { type: lan } } } }
devices: { ap: { model: unit }, a: { model: unit }, b: { model: unit } }
wlans: { staff: { ssid: Office, radios: [ap/r] } }
wireless-links:
  first: { kind: association, wlan: staff, ends: [b/r, a/r] }
```

### `client-already-associated`

```yaml
network: 1
types: { wifi: { family: wireless }, lan: { connector: rj45 } }
models: { unit: { ports: { r: { type: wifi }, p: { type: lan } } } }
devices: { ap: { model: unit }, a: { model: unit }, b: { model: unit } }
wlans: { staff: { ssid: Office, radios: [ap/r] } }
wireless-links:
  first: { kind: association, wlan: staff, ends: [ap/r, a/r] }
  second: { kind: association, wlan: staff, ends: [ap/r, a/r] }
```

### `radio-on-cable`

```yaml
network: 1
types: { wifi: { family: wireless }, lan: { connector: rj45 } }
models: { unit: { ports: { r: { type: wifi }, p: { type: lan } } } }
devices: { ap: { model: unit }, a: { model: unit }, b: { model: unit } }
wlans: { staff: { ssid: Office, radios: [ap/r] } }
links: { patch: { ends: [ap/r, a/r] } }
```

### `rack-overlap`

```yaml
network: 1
types: { lan: { connector: rj45 } }
models: { sw: { ports: { p1..2: { type: lan } } } }
devices: { west: { model: sw, in: main, u: 1 }, east: { model: sw, in: main, u: 1 } }
racks: { main: { type: open-rack, units: 4 } }
```

### `duplicate-scene-item`

```yaml
network: 1
types: { lan: { connector: rj45 } }
models: { sw: { ports: { p1..2: { type: lan } } } }
devices: { west: { model: sw }, east: { model: sw } }
scenes: { room: { layout: [west, west] } }
```

### `unresolved-reference`

```yaml
network: 1
devices: { edge: { model: missing } }
```

### `unknown-import-name`

```yaml
network: 1
devices: { edge: { model: missing:switch } }
```

### `unknown-port`

```yaml
network: 1
types: { wifi: { family: wireless } }
models: { unit: { ports: { r: { type: wifi } } } }
devices: { ap: { model: unit } }
wlans: { staff: { ssid: Office, radios: [ap/missing] } }
```

### `wrong-shape`

```yaml
network: 1
devices: []
```

### `missing-key`

```yaml
network: 1
devices: { edge: {} }
```
