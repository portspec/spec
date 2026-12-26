# Portspec

Portspec is the YAML specification behind [portspec.dev](https://portspec.dev/). It describes physical networks, equipment and connections.

It brings together information usually scattered across network diagrams, rack drawings, spreadsheets and maintenance records. The same files can be used to generate drawings, maintain an inventory and validate an installation.

The files are yours. You can edit them with a text editor, keep them in Git and use them with your own tools.

[Interactive viewer](https://portspec.github.io/spec/) · [Specification](yaml-spec.md#what-this-is) · [Examples](examples/README.md)

## A single rack

A four-unit rack with a single Ethernet switch.

```yaml
network: 1

types:
  lan: { connector: rj45, primitive: rj45 }

models:
  switch:
    role: switch
    mount: 19in
    size: { units: 1 }
    ports:
      p1..4: { type: lan }

racks:
  main: { type: open-rack, units: 4 }

devices:
  edge: { model: switch, in: main, u: 2 }

scenes:
  front: { layout: [main] }
```

![A switch in a four-unit rack](examples/drawings/first-rack-front.png)

Models describe equipment. Devices are individual instances of that equipment. A model can be defined once and reused across installations.

## Multiple racks

Two switches of the same model, installed in different racks and connected by an uplink.

```yaml
devices:
  core: { model: acme/edge, in: west, u: 3 }
  edge: { model: acme/edge, in: east, u: 3 }

links:
  uplink:
    ends: [core/eth8, edge/eth1]
    cable: patch

scenes:
  room: { layout: [west, east] }
  west-only: { layout: [west] }
```

![Two connected racks](examples/drawings/mixed-racks-room.png)

Scenes provide different views of the same installation without duplicating equipment or connections.

[Complete example](examples/mixed-racks.md)

## A small office

![Small office installation](examples/drawings/office-service.png)

This example includes two rooms, two racks, wired and wireless connections, equipment purchases, spare cables and a separate maintenance journal.

```yaml
devices:
  core:
    model: switch
    in: west
    u: 3
    inventory:
      serial: "00071"
      asset-tag: SW-01
      purchase: order-7
```

[Complete example](examples/office.md) · [Maintenance journal](examples/maintenance.network.yaml)

## What the specification covers

| Area | Details |
| --- | --- |
| Equipment | Models, ports, modules, dimensions and faceplates |
| Infrastructure | Facilities, rooms, racks, cabinets and shelves |
| Connectivity | Wired and wireless connections, patch panels and cable types |
| Inventory | Serial numbers, asset tags, purchases and maintenance records |
| Software | Releases, hardware revisions and supported features |
| Visualization | Rack elevations, [device face images](examples/face-images.md), equipment layouts and nested scenes |
| Reuse | Imports, references and inheritance |

## Documentation

- [Interactive specification](https://portspec.github.io/spec/)
- [YAML specification](yaml-spec.md)
- [Examples](examples/README.md)
- [Conformance suite](conformance/README.md)
- [Revision history](examples/changes.md)

Current draft **0.26** · File format `network: 1`
