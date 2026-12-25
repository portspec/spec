# Conformance suite

[Specification](../yaml-spec.md) · [Worked examples](../examples/README.md)

Each case includes input files, an explanation and the expected result in `case.yaml`.

- **Example** — a supported input, such as the [smallest valid file](profile.md#minimal).
- **Edge case** — a valid input that needs special handling, such as [numeric port names](profile.md#number-like-keys).
- **Error case** — an invalid input, such as a [misspelled routing strategy](scenes.md#invalid-routing). The test passes when the tool reports the expected errors.

## Cases by topic

- [YAML profile](profile.md) — syntax, extensions and versions.
- [Imports](imports.md) — scope, paths, pinning and name resolution.
- [Collection](collect.md) — selectors, filters and identity.
- [Models](models.md) — inheritance, ranges, passthrough and face definitions.
- [Face layout](faces.md) — dimensions, port placement and rendering errors.
- [Devices](devices.md) — positions, stacks and per-port settings.
- [Links](links.md) — endpoints, physical lengths and cable geometry.
- [Scenes and routing](scenes.md) — nested views, automatic routes and guides.
- [Project records](project.md) — releases, inventory, purchases, locations and radio links.

## Running a case

Save the files together, preserving their paths and contents. Start with the file named by `root`
in `case.yaml`. Use the local files for any declared source locations.

Run the class listed in the case. A **reader** parses files, resolves imports and applies collection
and inheritance. A **renderer** also checks and lays out faces.

## Comparing results

| Expected result | What to compare |
| --- | --- |
| `errors` | Match every error exactly once by code and any supplied file, line and key path. Extra or missing errors fail the case. |
| `notices` | Compare notices only when the case specifies them. |
| `surface` | Compare the listed map entries. Lists and scalar values must match exactly. A null expectation means the key must be absent. Identities combine the defining file, section and ID. |
| `layout` | Compare the listed rectangles in millimetres from the top left of the face. Each rectangle gives x, y, width and height, with a tolerance of 0.01 mm. |

Report which classes ran and which cases failed or were skipped. The suite covers readers and renderers.
It does not yet test bundle equivalence, rack capacity or the physical compatibility checks required of a validator.
