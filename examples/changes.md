# What changed in the examples

[Examples](README.md) · [Specification](../yaml-spec.md)

The examples use `network: 1` throughout. Draft numbers refer to the specification.

## Unreleased

- Added [Arrange switch ports](face-grid.md) with eight ports in two rows.
- Added [Choose a cable path](route-options.md) with individual route settings and guide selection.
- Added [Route through rack hardware](rack-paths.md) with a physical ring, a brush crossing and a loose end.
- Added [Mount one switch](first-rack.md) for readers starting with an empty rack.

The [field guide](fields.md) shows one setting at a time. The [validation examples](checks.md) demonstrate errors and notices.

The [routing guide](guides/cable-routing.md) compares the three views introduced in 0.24. Updated drawings show smoother turns at virtual guides.

## 0.24

- Added [Compare three cable routes](cable-routing.md) with direct, bundled and selected paths.

The [selected guide](cable-routing.md#tray) draws a 3 m cable at 1,100 mm. The new [routing settings](../yaml-spec.md#routes) are optional.

## 0.23

- Added [Keep a separate service journal](equipment.md) with the shared `maintenance.network.yaml` file.
- Added [Trace a printer through a small office](office.md) with places, scenes, radio links and purchases.

Keep the journal beside the importing project. An older reader may reject the new fields.
For a wired example without those records, use [the two racks](mixed-racks.md).

## 0.22

- Added [Connect two racks](mixed-racks.md) with a cabinet and an open rack.
- Added [Check a switch before an upgrade](releases-and-inventory.md) with installed releases, model support and serial numbers.

Both examples show the same racks. The upgrade example adds release and inventory records.
