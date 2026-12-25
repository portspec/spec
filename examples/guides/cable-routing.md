# Route two cables through a rack

[Examples](../README.md) · [Complete YAML](../cable-routing.md#files) · [Routing rules](../../yaml-spec.md#routes)

[Download the project](../cable-routing.network.yaml) or compare the three views below. Each shows the same two switches and patch leads.

## 1. Check the endpoints

In [the direct view](../cable-routing.md#straight), `office` connects port 1 on both switches. The `lab` cable connects port 2 on both.

## 2. Group the cables

Select [the edge bundle](../cable-routing.md#grouped). With `routing: edge-bundle`, both cables run together beside the rail.

## 3. Choose a guide

In [the selected guide view](../cable-routing.md#tray), the guide named `left` lists both cables under `links`.
Change the list to `[office]` to let `lab` take its own path.

## 4. Adjust the drawing

The office cable is 3 m long (`links.office.length`). The tray view draws it at 1,100 mm
(`scenes.tray.routes.office.length`). For more slack in this view, increase the second value to `1350`.
The [physical length](../../yaml-spec.md#lengths) stays at 3 m.
