# Field examples

[Specification](../yaml-spec.md) · [Runnable projects](README.md)

Each row lists alternative values for one field. Dots indicate nesting. The surrounding object and any referenced IDs must already exist.

## [1. What this is](../yaml-spec.md#what-this-is)

| Field | Example values |
| --- | --- |
| `network` | `1` |

## [3. Document](../yaml-spec.md#document)

| Field | Example values |
| --- | --- |
| `network` | `1` |

## [3.1 Ids and references](../yaml-spec.md#ids-and-references)

| Field | Example values |
| --- | --- |
| `model` | `acme/edge`, `cat:edge` |

## [3.2 Substitution](../yaml-spec.md#substitution)

| Field | Example values |
| --- | --- |
| `ports` | `{ p1..4: { type: lan, label: "LAN {n}" } }` |

## [Ranges](../yaml-spec.md#ranges)

| Field | Example values |
| --- | --- |
| `ports` | `{ p1..4: { type: lan, label: "LAN {n}" } }` |

## [Placeholders](../yaml-spec.md#placeholders)

| Field | Example values |
| --- | --- |
| `label` | `"{id}"`, `"{name}"`, `"{vendor}"`, `"{model}"`, `"{device}"`, `"{n}"`, `"{n+1}"`, `"{n-1}"`, `"{n:02}"`, `"{n-1:02}"` |

## [Not in the format](../yaml-spec.md#not-in-the-format)

| Field | Example values |
| --- | --- |
| `label` | `"Port {n}"` |

## [Rules](../yaml-spec.md#rules)

| Field | Example values |
| --- | --- |
| `ports` | `{ p1..4: { type: lan, label: "LAN {n}" } }` |

## [3.3 Why each section exists](../yaml-spec.md#why-each-section-exists)

| Field | Example values |
| --- | --- |
| `imports` | `[./models.network.yaml]` |
| `collect` | `{ models: all }` |
| `features` | `{ vlan: { name: VLANs, means: "Carries tagged traffic." } }` |
| `releases` | `{ edge: { system: acme, version: "1.10" } }` |
| `types` | `{ lan: { connector: rj45, primitive: rj45 } }` |
| `faces` | `{ panel: { layout: [p1, p2] } }` |
| `modules` | `{ optic: { fits: [sfp+], type: optical } }` |
| `parts` | `{ brand: { kind: logo, text: Acme } }` |
| `cable-types` | `{ patch: { ends: [rj45, rj45] } }` |
| `facilities` | `{ office: { title: Office } }` |
| `rooms` | `{ lobby: { facility: office } }` |
| `purchases` | `{ order: { date: 2026-09-10 } }` |
| `cable-assets` | `{ spare: { cable: patch } }` |
| `journals` | `{ service: { entries: { visit: { kind: note, date: 2026-09-10, author: Sam, text: Inspected } } } }` |
| `wlans` | `{ staff: { ssid: Office } }` |
| `wireless-links` | `{ print: { kind: association, wlan: staff, ends: [ap/wifi, printer/wifi] } }` |
| `links` | `{ lan: { ends: [core/p1, edge/p1] } }` |
| `models` | `{ edge: { role: switch } }` |
| `racks` | `{ main: { type: open-rack, units: 4 } }` |
| `devices` | `{ sw: { model: edge, in: main, u: 2 } }` |
| `scenes` | `{ front: { layout: [main] } }` |

## [3.4 YAML profile](../yaml-spec.md#yaml-profile)

| Field | Example values |
| --- | --- |
| `network` | `1` |

## [3.5 Versions and extensions](../yaml-spec.md#versions-and-extensions)

| Field | Example values |
| --- | --- |
| `network` | `1` |
| `x-inventory` | `{ core: { serial: "007" } }` |

## [3.6 Containers and alignment](../yaml-spec.md#containers-and-alignment)

| Field | Example values |
| --- | --- |
| `gap` | `6` |
| `padding` | `8`, `{ x: 8, y: 4 }`, `{ top: 2, right: 4, bottom: 2, left: 4 }` |
| `justify` | `start`, `center`, `end`, `space-between` |
| `align` | `start`, `center`, `end`, `stretch` |
| `grow` | `1` |
| `position` | `top-left`, `center`, `bottom-right` |
| `width` | `120`, `grow`, `fill` |
| `height` | `36`, `grow`, `fill` |

## [3.6.1 The containers](../yaml-spec.md#the-containers)

| Field | Example values |
| --- | --- |
| `gap` | `6` |
| `padding` | `8`, `{ x: 8, y: 4 }`, `{ top: 2, right: 4, bottom: 2, left: 4 }` |
| `justify` | `start`, `center`, `end`, `space-between` |
| `align` | `start`, `center`, `end`, `stretch` |
| `grow` | `1` |
| `position` | `top-left`, `center`, `bottom-right` |
| `width` | `120`, `grow`, `fill` |
| `height` | `36`, `grow`, `fill` |

## [3.6.2 The settings](../yaml-spec.md#the-settings)

| Field | Example values |
| --- | --- |
| `gap` | `6` |
| `padding` | `8`, `{ x: 8, y: 4 }`, `{ top: 2, right: 4, bottom: 2, left: 4 }` |
| `justify` | `start`, `center`, `end`, `space-between` |
| `align` | `start`, `center`, `end`, `stretch` |
| `grow` | `1` |
| `position` | `top-left`, `center`, `bottom-right` |
| `width` | `120`, `grow`, `fill` |
| `height` | `36`, `grow`, `fill` |
| `margin` | `2` |
| `align-self` | `start`, `center`, `end`, `stretch` |
| `fit` | `contain` |
| `order` | `1` |

## [3.6.3 Limited and unlimited size](../yaml-spec.md#limited-and-unlimited-size)

| Field | Example values |
| --- | --- |
| `width` | `120`, `grow`, `fill` |

## [3.6.4 How a container is drawn](../yaml-spec.md#how-a-container-is-drawn)

| Field | Example values |
| --- | --- |
| `gap` | `6` |
| `padding` | `8`, `{ x: 8, y: 4 }`, `{ top: 2, right: 4, bottom: 2, left: 4 }` |
| `justify` | `start`, `center`, `end`, `space-between` |
| `align` | `start`, `center`, `end`, `stretch` |
| `grow` | `1` |
| `position` | `top-left`, `center`, `bottom-right` |
| `width` | `120`, `grow`, `fill` |
| `height` | `36`, `grow`, `fill` |

## [3.6.5 Defaults, and where the library differs today](../yaml-spec.md#defaults-and-where-the-library-differs-today)

| Field | Example values |
| --- | --- |
| `width` | `120`, `grow`, `fill` |

## [4. Imports](../yaml-spec.md#imports)

| Field | Example values |
| --- | --- |
| `imports` | `[./models.network.yaml]`, `[{ name: ops, path: ./maintenance.network.yaml }]`, `[{ name: cat, catalog: portspec, version: "2026.11" }]` |

## [4.1 Writing an import](../yaml-spec.md#writing-an-import)

| Field | Example values |
| --- | --- |
| `imports` | `[./models.network.yaml]`, `[{ name: ops, path: ./maintenance.network.yaml }]`, `[{ name: cat, catalog: portspec, version: "2026.11" }]` |

## [4.2 Where a file may come from](../yaml-spec.md#where-a-file-may-come-from)

| Field | Example values |
| --- | --- |
| `imports` | `[./models.network.yaml]`, `[{ name: ops, path: ./maintenance.network.yaml }]`, `[{ name: cat, catalog: portspec, version: "2026.11" }]` |

## [4.3 What a file offers](../yaml-spec.md#what-a-file-offers)

| Field | Example values |
| --- | --- |
| `models` | `{ edge: { role: switch } }` |

## [4.4 Resolving a reference](../yaml-spec.md#resolving-a-reference)

| Field | Example values |
| --- | --- |
| `model` | `acme/edge`, `cat:edge` |

## [4.5 A file is closed](../yaml-spec.md#a-file-is-closed)

| Field | Example values |
| --- | --- |
| `model` | `acme/edge`, `cat:edge` |

## [4.6 Loading](../yaml-spec.md#loading)

| Field | Example values |
| --- | --- |
| `imports` | `[./models.network.yaml]`, `[{ name: ops, path: ./maintenance.network.yaml }]`, `[{ name: cat, catalog: portspec, version: "2026.11" }]` |

## [4.7 Collecting entries from imports](../yaml-spec.md#collecting-entries-from-imports)

| Field | Example values |
| --- | --- |
| `from` | `all`, `[ops]` |
| `where` | `{ role: "^switch$" }` |
| `where-not` | `{ id: "-legacy$" }` |

## [4.8 Identity, bundles and images](../yaml-spec.md#identity-bundles-and-images)

| Field | Example values |
| --- | --- |
| `fit` | `contain`, `cover`, `fill` |
| `src` | `./panel.png` |
| `crop` | `{ x: 10, y: 20, width: 150, height: 80 }` |

## [5. Models: the technical part](../yaml-spec.md#models-the-technical-part)

| Field | Example values |
| --- | --- |
| `source` | `{ url: https://example.org/edge, checked: 2026-11-09, licence: own-render }` |
| `name` | `"Branch switch"` |
| `vendor` | `Acme` |
| `role` | `router`, `switch`, `ap`, `server`, `nas`, `modem`, `panel`, `outlet`, `pdu`, `ups`, `host`, `other` |
| `aliases` | `[edge-8]` |
| `size` | `{ units: 1 }`, `{ width: 140, height: 30, depth: 100 }` |
| `weight` | `2.5` |
| `power` | `{ max: 120, inlets: 1 }` |
| `releases` | `[edge-1.9]` |
| `ports` | `{ p1..8: { type: lan } }` |
| `passthrough` | `[[p1, p2]]` |
| `mount` | `19in`, `10in`, `none` |

## [5.1 Ports](../yaml-spec.md#ports)

| Field | Example values |
| --- | --- |
| `type` | `lan` |
| `speed` | `1G`, `10G` |
| `poe` | `af`, `at`, `bt`, `passive`, `af-in`, `at-in`, `bt-in`, `passive-in` |
| `poe-in` | `af`, `at`, `bt`, `passive` |
| `role` | `console`, `management`, `power`, `uplink` |
| `side` | `front`, `rear` |
| `label` | `"Port {n}"` |
| `native` | `"Gi1/0/{n}"` |
| `group` | `"1G Ethernet"` |
| `primitive` | `rj45` |
| `cable-direction` | `[0, 0, 1]`, `[0, -0.5, 1]` |
| `cable-offset` | `2` |

## [5.2 Port types](../yaml-spec.md#port-types)

| Field | Example values |
| --- | --- |
| `name` | `"10G optical"` |
| `family` | `ethernet`, `fibre-channel`, `infiniband`, `wireless`, `mobile`, `serial`, `usb`, `power`, `video`, `audio`, `passive`, `other` |
| `speed` | `10G` |
| `connector` | `rj45`, `lc`, `sc`, `mpo`, `c13`, `c14`, `usb-a` |
| `cage` | `sfp`, `sfp+`, `sfp28`, `sfp56`, `qsfp`, `qsfp+`, `qsfp28`, `qsfp56`, `qsfp-dd`, `osfp` |
| `primitive` | `rj45`, `sfp+` |
| `netbox` | `1000base-t` |
| `extends` | `lan` |

## [5.3 Primitives](../yaml-spec.md#primitives)

| Field | Example values |
| --- | --- |
| `primitive` | `rj45`, `sfp`, `sfp+`, `sfp28`, `sfp56`, `qsfp`, `qsfp+`, `qsfp28`, `qsfp56`, `qsfp-dd`, `osfp`, `gpon`, `power-c14`, `power-c20`, `power-dc`, `dc-jack`, `iec-c6`, `iec-c8`, `iec-c13`, `iec-c16`, `iec-c19`, `iec-c20`, `iec-c22`, `nema-1-15p`, `nema-5-15p`, `nema-l5-30p`, `europlug-type-c`, `mains-type-g`, `molex-micro-fit-1x2`, `molex-micro-fit-2x2`, `molex-micro-fit-2x4`, `ubiquiti-smartpower`, `usb-a`, `usb-c`, `usb-b`, `usb-b-3`, `usb-powered-b-3`, `usb-mini-a`, `usb-mini-b`, `usb-mini-ab`, `usb-micro-b`, `usb-micro-ab`, `usb-micro-b-3`, `usb-micro-ab-3`, `serial-de9`, `rj11`, `vga`, `coax-f`, `coax-bnc`, `coax-n`, `coax-sma`, `coax-rp-sma`, `coax-iec-male`, `coax-iec-female`, `rj45-coupler`, `lc-coupler`, `sc-coupler`, `mpo-coupler`, `custom`, `custom-cage`, `power` |

## [5.4 Modules](../yaml-spec.md#modules)

| Field | Example values |
| --- | --- |
| `name` | `"10G optical"` |
| `fits` | `[sfp+]` |
| `type` | `optical` |
| `cage` | `sfp` |
| `mark` | `"10G"` |
| `vendor` | `Acme` |
| `primitive` | `copper`, `lc`, `sc`, `mpo`, `dac`, `sfp-reducer` |

## [5.5 Connections inside a device](../yaml-spec.md#connections-inside-a-device)

| Field | Example values |
| --- | --- |
| `passthrough` | `[[a, b]]`, `[[a, b, c]]`, `[[p1..24, r1..24]]` |

## [5.6 Mounting and size](../yaml-spec.md#mounting-and-size)

| Field | Example values |
| --- | --- |
| `mount` | `19in`, `10in`, `none` |
| `units` | `1`, `2` |
| `width` | `215` |
| `height` | `42` |
| `depth` | `260` |

## [5.7 Features, releases and device support](../yaml-spec.md#features-releases-and-device-support)

| Field | Example values |
| --- | --- |
| `name` | `VLANs` |
| `means` | `"Carries tagged traffic."` |
| `group` | `switching` |

## [5.7.1 Feature definitions](../yaml-spec.md#features)

| Field | Example values |
| --- | --- |
| `name` | `VLANs` |
| `means` | `"Carries tagged traffic."` |
| `group` | `switching` |

## [5.7.2 Releases](../yaml-spec.md#releases)

| Field | Example values |
| --- | --- |
| `system` | `acme-edge` |
| `version` | `"1.10"` |
| `build` | `"0042"` |
| `line` | `"1"` |
| `target` | `"Board B"` |
| `date` | `2026-09-07` |
| `source` | `https://example.org/releases` |
| `features` | `{ vlan: yes, lacp: { is: partial, note: "Two members." } }` |

## [5.7.3 Features of a release](../yaml-spec.md#features-of-a-release)

| Field | Example values |
| --- | --- |
| `is` | `yes`, `hardware`, `software`, `no`, `unknown` |
| `features` | `{ lacp: yes }`, `{ lacp: hardware }`, `{ lacp: software }`, `{ lacp: { is: partial, note: "Two members." } }`, `{ lacp: { is: licence, note: "Pro tier." } }`, `{ lacp: no }`, `{ lacp: unknown }` |

## [5.7.4 Model support and installed release](../yaml-spec.md#support)

| Field | Example values |
| --- | --- |
| `release` | `edge-1.10` |
| `revision` | `"B"` |
| `support` | `yes`, `no` |
| `features` | `{ lacp: { is: partial, note: "Two ports per group." } }` |
| `note` | `"Requires board B."` |
| `source` | `https://example.org/support` |

## [6. Models: faces](../yaml-spec.md#models-faces)

| Field | Example values |
| --- | --- |
| `layout` | `[p1, p2]` |
| `template` | `server` |

## [6.1 Ways to define a face](../yaml-spec.md#ways-to-define-a-face)

| Field | Example values |
| --- | --- |
| `layout` | `[p1, p2]` |
| `template` | `server` |

## [6.2 Face fields](../yaml-spec.md#face-fields)

Preview on [face-grid](face-grid.md#panel) at `models.switch.faces.front` for `finish`, `mounting-holes`.

| Field | Example values |
| --- | --- |
| `image` | `./front.png`, `{ src: ./rear.svg, fit: contain }` |
| `defaults.container` | `{ gap: 2 }` |
| `defaults.port` | `{ lights: link }` |
| `defaults.caption` | `{ side: below }` |
| `defaults.pattern` | `{ clip: true }` |
| `layout` | `[p1, p2]` |
| `template` | `server` |
| `finish` | `white`, `black`, `stainless-steel` |
| `background` | `powder-white`, `powder-black`, `plastic-white`, `plastic-black`, `stainless-steel`, `brushed-aluminum`, `anodized-aluminum`, `wood` |
| `padding` | `8`, `{ x: 6, y: 2 }`, `{ top: 1, right: 2, bottom: 1, left: 2 }` |
| `mounting-holes` | `true`, `false` |
| `ears` | `{ left: [screw], right: [screw] }` |
| `defaults` | `{ container: { gap: 2 } }` |

## [6.3 Template: server](../yaml-spec.md#template-server)

| Field | Example values |
| --- | --- |
| `template` | `server` |
| `style` | `generic`, `dell`, `hp`, `apple`, `rosewill`, `silverstone`, `supermicro` |
| `label` | `"Storage 01"` |
| `logo` | `false` |
| `drives` | `8`, `{ count: 8, rows: 2, size: 2.5 }` |
| `drives.count` | `8` |
| `drives.rows` | `2` |
| `drives.size` | `2.5`, `3.5` |
| `drives.layout` | `auto`, `standard`, `dense` |
| `drives.access` | `hot`, `cold` |
| `drives.orientation` | `horizontal`, `vertical` |
| `bezel` | `true`, `false` |
| `service-usb` | `usb1`, `false` |
| `front-io` | `{ network: [lan1], placement: top }` |
| `front-io.usb` | `[usb1, usb2]` |
| `front-io.network` | `[lan1]` |
| `front-io.display` | `vga` |
| `front-io.placement` | `top`, `side` |
| `front-io.layout` | `[usb1, lan1]` |
| `front-io.width` | `80` |
| `front-io.height` | `20` |
| `rear-drives` | `2` |
| `motherboard` | `false`, `{ usb: [usb1, usb2], management: mgmt }` |
| `motherboard.usb` | `[usb1, usb2]` |
| `motherboard.network` | `[lan1]` |
| `motherboard.management` | `mgmt` |
| `motherboard.display` | `vga`, `false` |
| `motherboard.layout` | `[lan1, mgmt]` |
| `motherboard.width` | `125` |
| `motherboard.height` | `37` |
| `cards` | `[blank]`, `[{ ports: [p1, p2], slot: pcie }]` |
| `cards[].ports` | `[p1, p2]` |
| `cards[].slot` | `pcie`, `ocp`, `lom` |
| `cards[].label` | `SFP` |
| `cards[].lights` | `link`, `link-activity` |
| `card-layout` | `horizontal`, `vertical` |
| `power-supplies` | `[in1, in2]` |
| `power-supply-type` | `hot-swap`, `atx` |
| `psu-layout` | `row`, `stack` |
| `preset` | `dell-1u`, `dell-2u`, `dell-3u`, `dell-4u`, `dell-5u`, `dell-6u`, `dell-tower`, `hp-1u`, `hp-2u`, `hp-3u`, `hp-4u`, `hp-5u`, `hp-6u`, `hp-tower`, `apple-1u`, `apple-2u`, `apple-3u`, `apple-4u`, `apple-5u`, `apple-6u`, `apple-tower`, `rosewill-1u`, `rosewill-2u`, `rosewill-3u`, `rosewill-4u`, `rosewill-5u`, `rosewill-6u`, `rosewill-tower`, `silverstone-1u`, `silverstone-2u`, `silverstone-3u`, `silverstone-4u`, `silverstone-5u`, `silverstone-6u`, `silverstone-tower`, `supermicro-1u`, `supermicro-2u`, `supermicro-3u`, `supermicro-4u`, `supermicro-5u`, `supermicro-6u`, `supermicro-tower`, `hp-2u-24sff`, `supermicro-4u-24lff`, `supermicro-4u-36lff`, `dell-2u-ocp`, `hp-2u-lom` |

## [6.4 Exact](../yaml-spec.md#exact)

| Field | Example values |
| --- | --- |
| `x` | `15` |
| `y` | `12` |
| `pitch` | `{ x: 16, y: 15 }` |
| `rows` | `2` |
| `order` | `row-major`, `odd-top`, `odd-bottom` |
| `groups` | `4` |
| `group-gap` | `6` |

## [6.5 Faces defined on their own](../yaml-spec.md#faces-defined-on-their-own)

| Field | Example values |
| --- | --- |
| `faces` | `{ front: switch-face }` |

## [6.6 Body](../yaml-spec.md#body)

| Field | Example values |
| --- | --- |
| `type` | `rectangle`, `laptop`, `mini-pc`, `compact-workstation`, `sff-desktop`, `tower-desktop`, `all-in-one`, `macbook-air`, `macbook-pro`, `mac-mini`, `mac-studio`, `imac`, `thinkpad` |
| `corner-radius` | `2` |
| `edge-profile` | `flat`, `rounded`, `beveled` |

## [6.7 Ears](../yaml-spec.md#ears)

| Field | Example values |
| --- | --- |
| `left` | `[screw]` |
| `right` | `[screw]` |

## [7. Face layout](../yaml-spec.md#face-layout)

| Field | Example values |
| --- | --- |
| `gap` | `6` |
| `padding` | `8`, `{ x: 8, y: 4 }`, `{ top: 2, right: 4, bottom: 2, left: 4 }` |
| `justify` | `start`, `center`, `end`, `space-between` |
| `align` | `start`, `center`, `end`, `stretch` |
| `grow` | `1` |
| `position` | `top-left`, `center`, `bottom-right` |
| `width` | `120`, `grow`, `fill` |
| `height` | `36`, `grow`, `fill` |

## [7.1 The simple form](../yaml-spec.md#the-simple-form)

| Field | Example values |
| --- | --- |
| `layout` | `[p1, p2]`, `[p1..4]`, `[fan]`, `[{ logo: Acme }]`, `[grow, p1]`, `[{ space: 6 }, p1]`, `[{ to: 120 }, p1]`, `[{ row: [p1, p2] }]`, `[{ column: [p1, p2] }]`, `[{ grid: { ports: p1..4, rows: 2 } }]`, `[{ overlay: [label] }]` |

## [7.2 Container options](../yaml-spec.md#container-options)

| Field | Example values |
| --- | --- |
| `gap` | `6` |
| `padding` | `8`, `{ x: 8, y: 4 }`, `{ top: 2, right: 4, bottom: 2, left: 4 }` |
| `justify` | `start`, `center`, `end`, `space-between` |
| `align` | `start`, `center`, `end`, `stretch` |
| `grow` | `1` |
| `position` | `top-left`, `center`, `bottom-right` |
| `width` | `120`, `grow`, `fill` |
| `height` | `36`, `grow`, `fill` |
| `margin` | `2` |
| `align-self` | `start`, `center`, `end`, `stretch` |
| `fit` | `contain` |
| `repeat` | `3` |
| `background` | `powder-black` |

## [7.3 Grid](../yaml-spec.md#grid)

Preview on [face-grid](face-grid.md#panel) at `models.switch.faces.front.layout.0.grid` for `order`, `gap`, `lights`, `label-position`, `mirror-rows`.

| Field | Example values |
| --- | --- |
| `ports` | `p1..8`, `[p1, p2, p3..8]` |
| `rows` | `2` |
| `columns` | `4` |
| `order` | `row-major`, `odd-top`, `odd-bottom` |
| `groups` | `4` |
| `gap` | `2`, `4`, `8` |
| `group-gap` | `6` |
| `mirror-rows` | `true`, `false` |
| `lights` | `link`, `link-activity` |
| `label-position` | `above`, `below`, `left`, `right`, `none` |
| `caption` | `"WAN"` |
| `rotation` | `0`, `90`, `180`, `270` |

## [7.4 Position](../yaml-spec.md#position)

| Field | Example values |
| --- | --- |
| `position` | `top-left`, `top`, `top-right`, `left`, `center`, `right`, `bottom-left`, `bottom`, `bottom-right` |
| `left` | `4` |
| `right` | `4` |
| `top` | `2` |
| `bottom` | `2` |
| `align-x` | `start`, `center`, `end` |
| `align-y` | `start`, `center`, `end` |

## [7.5 Options on a placed port](../yaml-spec.md#options-on-a-placed-port)

| Field | Example values |
| --- | --- |
| `margin` | `2` |
| `align-self` | `start`, `center`, `end`, `stretch` |
| `lights` | `link`, `link-activity` |
| `label-position` | `above`, `below`, `left`, `right`, `none` |
| `caption` | `"WAN"` |
| `rotation` | `0`, `90`, `180`, `270` |
| `position` | `top-left`, `top`, `top-right`, `left`, `center`, `right`, `bottom-left`, `bottom`, `bottom-right` |
| `label` | `"WAN"` |
| `width` | `16` |
| `height` | `12` |
| `primitive` | `rj45` |
| `cell` | `[0, 0]` |
| `span` | `[2, 1]` |

## [7.6 Part kinds](../yaml-spec.md#part-kinds)

| Field | Example values |
| --- | --- |
| `items` | `[{ id: status, text: STATUS }]` |
| `direction` | `row`, `column` |
| `gap` | `2` |
| `text-side` | `above`, `below`, `left`, `right` |
| `text-style` | `{ size: 2.5 }` |
| `color` | `"#008855"` |
| `shape` | `round` |
| `id` | `status` |
| `kind` | `logo`, `label`, `image`, `panel`, `blank`, `indicator`, `power-light`, `button`, `button-square`, `screen`, `leds`, `power`, `dc-jack`, `usb-a`, `usb-c`, `usb-b`, `usb-b-3`, `usb-powered-b-3`, `usb-mini-a`, `usb-mini-b`, `usb-mini-ab`, `usb-micro-b`, `usb-micro-ab`, `usb-micro-b-3`, `usb-micro-ab-3`, `iec-c6`, `iec-c8`, `iec-c20`, `nema-1-15p`, `nema-5-15p`, `europlug-type-c`, `mains-type-g`, `molex-micro-fit-2x2`, `vent`, `vent-slots`, `vent-mesh`, `vent-honeycomb`, `vent-rings`, `vent-chevron`, `fan`, `fan-slots`, `fan-mesh`, `fan-honeycomb`, `fan-rings`, `screw`, `screw-black`, `screw-white`, `mask`, `mask-chevron`, `expansion-slot`, `motherboard-io`, `cutout-chevron`, `cutout-chevron-inverted`, `cutout-round-inline`, `cutout-round-staggered`, `cutout-horizontal-slots`, `cutout-vertical-slots`, `cutout-square-grid`, `cutout-hex-grid`, `cutout-diagonal-slots`, `cutout-slash`, `cutout-backslash`, `cutout-sequence`, `cutout-arc-slots`, `psu-module`, `drive-bay`, `fan-module`, `handle`, `knockout`, `rating-plate`, `ground-stud`, `custom-block` |

## [7.7 Your own parts](../yaml-spec.md#your-own-parts)

| Field | Example values |
| --- | --- |
| `kind` | `custom`, `custom-block`, `custom-cage`, `logo` |

## [7.8 The extended form](../yaml-spec.md#the-extended-form)

| Field | Example values |
| --- | --- |
| `lights` | `link`, `link-activity` |
| `margin` | `2` |
| `caption` | `{ text: WAN, side: below }` |
| `position` | `top-right` |
| `pattern` | `hex-grid` |
| `background` | `powder-white` |
| `image` | `{ src: ./mark.png }` |
| `mask` | `{ pattern: hex-grid }` |
| `text-style` | `{ size: 2.5 }` |
| `layout` | `{ direction: row, children: [{ port: p1 }, { port: p2 }] }`, `{ direction: column, gap: 4, children: [{ port: p1 }, { port: p2 }] }` |
| `direction` | `row`, `column` |
| `port` | `p1` |
| `cell` | `[0, 0]` |
| `span` | `[2, 1]` |

## [7.9 Cutouts](../yaml-spec.md#cutouts)

| Field | Example values |
| --- | --- |
| `preset` | `chevron`, `chevron-inverted`, `round-inline`, `round-staggered`, `horizontal-slots`, `vertical-slots`, `square-grid`, `hex-grid`, `diagonal-slots`, `slash`, `backslash`, `sequence`, `arc-slots` |
| `columns` | `6` |
| `rows` | `3` |
| `gap-x` | `2` |
| `gap-y` | `2` |
| `row-offset` | `1` |
| `column-offset` | `1` |
| `phase-x` | `1` |
| `phase-y` | `1` |
| `clip` | `true`, `false` |
| `ends` | `round`, `square`, `cut` |
| `margin` | `2` |
| `alternate-columns` | `-1`, `0`, `1` |

## [7.10 Assemblies](../yaml-spec.md#assemblies)

| Field | Example values |
| --- | --- |
| `kind` | `psu-module`, `drive-bay`, `fan-module`, `handle`, `knockout`, `rating-plate`, `ground-stud` |
| `port` | `psu1` |
| `inlet` | `c14`, `c20`, `dc` |
| `inlet-position` | `left`, `right` |
| `inlet-rotation` | `0`, `90`, `180`, `270` |
| `vent-region` | `{ x: 5, y: 5, width: 30, height: 20 }` |
| `orientation` | `horizontal`, `vertical` |
| `handle` | `loop`, `flat`, `none`, `{ style: loop, side: left }`, `{ style: loop, side: right }`, `{ style: loop, side: top }`, `{ style: loop, side: bottom }` |
| `latch` | `false`, `{ side: left, color: "#80b841" }` |
| `vent` | `false`, `{ preset: hex-grid, size: 2 }` |
| `grille` | `{ mask: { pattern: { preset: hex-grid, size: 2 } } }` |
| `lights` | `[]` |
| `punched` | `true`, `false` |
| `qr` | `./code.png` |

## [7.11 Captions and text](../yaml-spec.md#captions-and-text)

| Field | Example values |
| --- | --- |
| `text` | `"PSU 1"` |
| `side` | `above`, `below`, `left`, `right` |
| `gap` | `1` |
| `text-style` | `{ size: 2.5, line-height: 3 }` |

## [7.12 Where the library differs today](../yaml-spec.md#where-the-library-differs-today)

| Field | Example values |
| --- | --- |
| `layout` | `[usb-c]` |

## [8. Overwriting a model](../yaml-spec.md#overwriting-a-model)

| Field | Example values |
| --- | --- |
| `extends` | `acme/edge` |

## [9. What exists](../yaml-spec.md#what-exists)

| Field | Example values |
| --- | --- |
| `model` | `acme/edge` |
| `serves` | `[staff]`, `[staff, site:guest]` |
| `wlan` | `staff`, `site:guest` |
| `room` | `lobby` |
| `journal` | `ops:ap-service` |
| `release` | `edge-1.10` |
| `inventory` | `{ serial: "000712" }` |
| `name` | `sw01` |
| `ports` | `{ p1: { label: WAN } }` |
| `in` | `main`, `main/tray`, `main/top` |
| `u` | `1`, `2`, `3`, `4` |
| `on` | `core` |
| `x` | `40` |
| `order` | `1` |

## [9.1 Devices](../yaml-spec.md#devices)

Preview on [first-rack](first-rack.md#front) at `devices.edge` for `u`, `label`, `note`.

| Field | Example values |
| --- | --- |
| `model` | `acme/edge` |
| `serves` | `[staff]`, `[staff, site:guest]` |
| `wlan` | `staff`, `site:guest` |
| `room` | `lobby` |
| `journal` | `ops:ap-service` |
| `release` | `edge-1.10` |
| `inventory` | `{ serial: "000712" }` |
| `name` | `sw01` |
| `ports` | `{ p1: { label: WAN } }` |
| `in` | `main`, `main/tray`, `main/top` |
| `u` | `1`, `2`, `3`, `4` |
| `on` | `core` |
| `x` | `40` |
| `order` | `1` |
| `sticker` | `{ icon: network }` |
| `note` | `"Check this port"` |
| `label` | `WAN` |
| `title` | `"Office"` |
| `description` | `"Connects the office equipment."` |

## [9.2 Ports on a device](../yaml-spec.md#ports-on-a-device)

| Field | Example values |
| --- | --- |
| `sticker` | `{ icon: network }` |
| `note` | `"Check this port"` |
| `label` | `WAN` |
| `serves` | `[staff]`, `[staff, site:guest]` |
| `wlan` | `staff`, `site:guest` |
| `module` | `optical` |
| `plug` | `true`, `{ color: blue, label: Spare }` |

## [9.3 Racks](../yaml-spec.md#racks)

Preview on [mixed-racks](mixed-racks.md#room) at `racks.west` for `door`, `finish`.

Preview on [first-rack](first-rack.md#front) at `racks.main` for `units`, `panels`, `rings`.

| Field | Example values |
| --- | --- |
| `note` | `"Check fan"` |
| `sticker` | `{ icon: warning }` |
| `frame` | `{ frame: black }` |
| `type` | `open-rack`, `rack-cabinet`, `ikea-lack`, `cabinet`, `shelving`, `shelf` |
| `units` | `4`, `6`, `8`, `12` |
| `width` | `19in`, `10in`, `600`, `grow`, `fill` |
| `opening` | `450` |
| `rail-width` | `15` |
| `door` | `none`, `open`, `glass`, `mesh`, `solid` |
| `finish` | `white`, `black`, `stainless-steel` |
| `mounting` | `rails`, `legs` |
| `shelves` | `{ tray: { u: 3 } }`, `{ tray: { level: 1 } }` |
| `top` | `{ gap: 8 }` |
| `height` | `600`, `grow` |
| `surface` | `metal`, `wood`, `{ material: wood, thickness: 20 }` |
| `panels` | `{ p: { u: 3, type: blank } }`, `{ p: { u: 3, type: vent } }`, `{ p: { u: 3, type: brush } }` |
| `rings` | `{ r: { u: 3, side: left } }`, `{ r: { u: 3, side: right, z: 70 } }` |
| `rear-cables` | `left`, `right`, `nearest` |
| `gap` | `12` |
| `justify` | `start`, `center`, `end`, `space-between` |
| `align` | `start`, `center`, `end` |
| `padding` | `{ x: 8, y: 0 }` |
| `title` | `"Office"` |
| `description` | `"Connects the office equipment."` |

## [9.4 Labels and notes](../yaml-spec.md#labels-and-notes)

| Field | Example values |
| --- | --- |
| `text` | `"Core"` |
| `color` | `yellow`, `pink`, `green`, `blue`, `"#eecc88"` |
| `size` | `3` |
| `anchor` | `top`, `bottom`, `left`, `right`, `center` |
| `offset` | `{ x: 2, y: 4 }` |
| `rotation` | `0`, `90`, `180`, `270` |
| `width` | `14` |
| `height` | `8` |
| `side` | `front`, `rear` |
| `at` | `from`, `to`, `both` |
| `position` | `top-left`, `top`, `top-right`, `left`, `center`, `right`, `bottom-left`, `bottom`, `bottom-right` |
| `icon` | `network`, `fiber`, `power`, `warning`, `lock`, `info` |
| `image` | `{ src: ./mark.png }` |
| `background` | `white` |

## [9.5 Titles and descriptions](../yaml-spec.md#titles-and-descriptions)

| Field | Example values |
| --- | --- |
| `title` | `"Office"` |
| `description` | `"Connects the office equipment."` |

## [9.6 Device and cable inventory](../yaml-spec.md#inventory)

| Field | Example values |
| --- | --- |
| `serial` | `"000712"` |
| `asset-tag` | `SW-01` |
| `part-number` | `"006-B"` |
| `revision` | `"B"` |
| `status` | `planned`, `active`, `offline`, `spare`, `retired` |
| `purchase` | `order-7` |
| `owner` | `Operations` |
| `purchased` | `2026-09-10` |
| `installed` | `2026-09-12` |
| `warranty-until` | `2029-09-10` |

## [9.7 Facilities and rooms](../yaml-spec.md#places)

| Field | Example values |
| --- | --- |
| `facility` | `office` |
| `room` | `lobby` |
| `journal` | `ops:ap-service` |

## [9.8 Purchases and registered cords](../yaml-spec.md#purchases)

| Field | Example values |
| --- | --- |
| `date` | `2026-09-10` |
| `supplier` | `"Office Supply"` |
| `reference` | `"0007"` |
| `cable` | `blue` |
| `length` | `3` |
| `inventory` | `{ purchase: order-7 }` |

## [9.9 Notes and service history](../yaml-spec.md#journals)

| Field | Example values |
| --- | --- |
| `kind` | `note`, `maintenance` |
| `date` | `2026-10-02` |
| `author` | `Sam` |
| `text` | `"Replaced bracket"` |
| `next` | `2027-04-02` |

## [10. Links](../yaml-spec.md#links)

| Field | Example values |
| --- | --- |
| `title` | `"Office"` |
| `description` | `"Connects the office equipment."` |
| `ends` | `[core/p1, edge/p1]`, `[core/p1, { loose: 120 }]`, `[core/p1, { loose: 120, z: 60 }]` |
| `asset` | `cord-1` |
| `journal` | `{ visit: { kind: note, date: 2026-09-10, author: Sam, text: Inspected } }` |
| `inventory` | `{ serial: "000081" }` |
| `cable` | `blue` |
| `color` | `blue`, `"#226699"` |
| `length` | `3` |
| `label` | `Uplink` |
| `note` | `"Under tray"` |

## [10.1 Cable types](../yaml-spec.md#cable-types)

| Field | Example values |
| --- | --- |
| `name` | `"Blue patch"` |
| `vendor` | `Acme` |
| `part-number` | `"006-B"` |
| `ends` | `[rj45, rj45]`, `[[sfp, sfp+], [sfp, sfp+]]` |
| `into` | `connector`, `cage` |
| `default` | `true`, `false` |
| `color` | `blue` |
| `connector-color` | `white` |
| `width` | `6` |
| `cross-section` | `round`, `flat` |
| `thickness` | `1.4` |
| `roll` | `90` |
| `stiffness` | `0.5` |
| `weight` | `0.8` |
| `flexibility` | `0.6` |
| `slack` | `18` |
| `end-length` | `10` |
| `min-bend-radius` | `20` |
| `bend-radius` | `32` |
| `extends` | `patch` |
| `cable` | `cat6`, `cat6-flex`, `cat6-stiff`, `cat6-flat`, `lc-duplex`, `sc-simplex`, `mpo`, `dac`, `dac-qsfp`, `iec-power` |

## [10.2 What is at a port](../yaml-spec.md#what-is-at-a-port)

| Field | Example values |
| --- | --- |
| `connector` | `rj45`, `lc` |
| `cage` | `sfp`, `sfp+` |
| `module` | `optical` |

## [10.3 Does the cable fit, and which one](../yaml-spec.md#does-the-cable-fit-and-which-one)

| Field | Example values |
| --- | --- |
| `cable` | `cat6`, `cat6-flex`, `cat6-stiff`, `cat6-flat`, `lc-duplex`, `sc-simplex`, `mpo`, `dac`, `dac-qsfp`, `iec-power` |

## [10.4 How cables are drawn](../yaml-spec.md#how-cables-are-drawn)

Preview on [rack-paths](rack-paths.md#brush) at `scenes.brush.routes.lab` for `via`.
Preview on [route-options](route-options.md#slack) at `scenes.slack.routes.office` for `slack`, `length`.

| Field | Example values |
| --- | --- |
| `via` | `[main/brush-4]`, `[main/right-5]`, `[{ x: 390, y: 210, z: 80 }]` |
| `length` | `1100` |
| `slack` | `40` |

## [10.5 Wireless networks and connections](../yaml-spec.md#wireless)

| Field | Example values |
| --- | --- |
| `kind` | `association`, `bridge` |
| `serves` | `[staff]`, `[staff, site:guest]` |
| `wlan` | `staff` |
| `ends` | `[ap/wifi, reception/wifi]` |
| `ssid` | `Office` |
| `radios` | `[ap/wifi]` |

## [11. Scenes](../yaml-spec.md#scenes)

Preview on [route-options](route-options.md#edges) at `scenes.edges` for `routing`.
Preview on [route-options](route-options.md#all) at `scenes.all` for `join-points`, `routes`.

Preview on [first-rack](first-rack.md#front) at `scenes.front` for `view`.

| Field | Example values |
| --- | --- |
| `stickers` | `[{ icon: network, position: top-right }]` |
| `title` | `"Office"` |
| `description` | `"Connects the office equipment."` |
| `layout` | `[main]`, `[west, east]`, `[{ item: lobby, kind: room }]`, `[{ item: office, kind: facility }]`, `[{ main: { view: rear } }]`, `[{ row: [west, east] }]`, `[{ column: [west, east] }]`, `[{ grid: { columns: 2, items: [west, east] } }]`, `[west, grow, east]`, `[west, { space: 200 }, east]` |
| `notes` | `false` |
| `size` | `{ width: 1200, height: 700 }` |
| `routes` | `{ office: { hide: true } }` |
| `join-points` | `[{ id: tray, x: 260, y: 210, links: all }]` |
| `routing` | `direct`, `edge-direct`, `edge-bundle`, `edge-min-crossings` |
| `view` | `front`, `rear` |
| `background` | `"#f0f0f0"` |

## [11.1 Layout, the simple form](../yaml-spec.md#layout)

| Field | Example values |
| --- | --- |
| `layout` | `[main]`, `[west, east]`, `[{ item: lobby, kind: room }]`, `[{ item: office, kind: facility }]`, `[{ main: { view: rear } }]`, `[{ row: [west, east] }]`, `[{ column: [west, east] }]`, `[{ grid: { columns: 2, items: [west, east] } }]`, `[west, grow, east]`, `[west, { space: 200 }, east]` |

## [11.2 Layout options](../yaml-spec.md#layout-options)

| Field | Example values |
| --- | --- |
| `frame` | `{ type: shelf, surface: wood }` |
| `gap` | `6` |
| `padding` | `8`, `{ x: 8, y: 4 }`, `{ top: 2, right: 4, bottom: 2, left: 4 }` |
| `justify` | `start`, `center`, `end`, `space-between` |
| `align` | `start`, `center`, `end`, `stretch` |
| `grow` | `1` |
| `position` | `top-left`, `center`, `bottom-right` |
| `width` | `120`, `grow`, `fill` |
| `height` | `36`, `grow`, `fill` |
| `view` | `front`, `rear` |
| `background` | `"#f0f0f0"` |
| `cell` | `[0, 0]` |
| `span` | `[2, 1]` |

## [11.3 Layout, the extended form](../yaml-spec.md#layout-the-extended-form)

| Field | Example values |
| --- | --- |
| `layout` | `{ direction: row, gap: 80, children: [{ item: west }, { item: east }] }` |

## [11.4 Routes](../yaml-spec.md#routes)

Preview on [rack-paths](rack-paths.md#brush) at `scenes.brush.routes.lab` for `via`.
Preview on [route-options](route-options.md#override) at `scenes.override.routes.office` for `strategy`.
Preview on [route-options](route-options.md#hide) at `scenes.hide.routes.office` for `hide`.
Preview on [route-options](route-options.md#slack) at `scenes.slack.routes.office` for `slack`, `length`, `from-exit`, `to-exit`.

| Field | Example values |
| --- | --- |
| `strategy` | `direct`, `edge-direct`, `edge-bundle`, `edge-min-crossings` |
| `via` | `[]`, `[main/right-5]`, `[main/brush-4]`, `[{ x: 390, y: 210 }]`, `[{ x: 350, y: 210, z: 90 }]` |
| `from-exit` | `up`, `down`, `left`, `right` |
| `to-exit` | `up`, `down`, `left`, `right` |
| `slack` | `60` |
| `length` | `1100` |
| `hide` | `true`, `false` |

## [11.4.1 Automatic routes and join points](../yaml-spec.md#join-points)

Preview on [route-options](route-options.md#edges) at `scenes.edges` for `routing`.
Preview on [route-options](route-options.md#near) at `scenes.near.join-points.0` for `links`, `x`, `y`, `z`, `reach`, `id`.

| Field | Example values |
| --- | --- |
| `routing` | `direct`, `edge-direct`, `edge-bundle`, `edge-min-crossings` |
| `links` | `all`, `[office]`, `[office, lab]`, `optional` |
| `id` | `tray` |
| `x` | `260` |
| `y` | `210` |
| `z` | `70` |
| `reach` | `100` |

## [11.4.2 Real and drawn lengths](../yaml-spec.md#lengths)

| Field | Example values |
| --- | --- |
| `links.office.length` | `3` |
| `scenes.tray.routes.office.length` | `1100` |

## [11.5 The overview](../yaml-spec.md#the-overview)

| Field | Example values |
| --- | --- |
| `racks` | `{ main: { type: open-rack, units: 4 } }` |

## [12.1 Placing a whole scene](../yaml-spec.md#placing-a-whole-scene)

| Field | Example values |
| --- | --- |
| `layout` | `[main]`, `[west, east]`, `[{ item: lobby, kind: room }]`, `[{ item: office, kind: facility }]`, `[{ main: { view: rear } }]`, `[{ row: [west, east] }]`, `[{ column: [west, east] }]`, `[{ grid: { columns: 2, items: [west, east] } }]`, `[west, grow, east]`, `[west, { space: 200 }, east]` |

## [12.2 Showing single devices](../yaml-spec.md#showing-single-devices)

| Field | Example values |
| --- | --- |
| `layout` | `[core, edge]` |

## [12.3 Rules](../yaml-spec.md#rules-12-3)

| Field | Example values |
| --- | --- |
| `view` | `front`, `rear` |

## [12.4 Names](../yaml-spec.md#names)

| Field | Example values |
| --- | --- |
| `model` | `acme/edge`, `cat:edge` |

## [12.5 Virtual containers and place references](../yaml-spec.md#composition)

| Field | Example values |
| --- | --- |
| `layout` | `[main]`, `[west, east]`, `[{ item: lobby, kind: room }]`, `[{ item: office, kind: facility }]`, `[{ main: { view: rear } }]`, `[{ row: [west, east] }]`, `[{ column: [west, east] }]`, `[{ grid: { columns: 2, items: [west, east] } }]`, `[west, grow, east]`, `[west, { space: 200 }, east]` |
| `kind` | `room`, `facility`, `rack`, `device`, `scene` |

## [13. Fallbacks](../yaml-spec.md#fallbacks)

| Field | Example values |
| --- | --- |
| `ports` | `{ p1..4: { type: lan } }` |

## [15. Not in the format](../yaml-spec.md#not-in-the-format-15)

| Field | Example values |
| --- | --- |
| `cable-types` | `{ patch: { ends: [rj45, rj45], slack: 30 } }` |

## [16. Reserved sections](../yaml-spec.md#reserved-sections)

| Field | Example values |
| --- | --- |
| `sites` | `{}` |
| `vlans` | `{}` |
| `subnets` | `{}` |
| `hosts` | `{}` |
| `policy` | `{}` |
| `validation` | `{}` |
| `inventory` | `{}` |
