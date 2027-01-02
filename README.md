# Sangue

A port of [xyflow](https://github.com/xyflow/xyflow) (the core behind React Flow and Svelte Flow) to the [Blood](https://github.com/anomalyco/blood) programming language.

Sangue ports xyflow's framework-independent @xyflow/system core: the flow graph model, node internals, edge path geometry, changesets, handle connections, pan/zoom math, dragging, resizing, minimap geometry, sub-flows, and an SVG renderer (background, markers, edges, labels, nodes, handles and minimap). The port targets xyflow's system package at commit `69efc8e` (system version 1.0.2).

## Modules

| File | Ported from |
|---|---|
| [geo.blood](geo.blood) | `types/utils`, `types/general`, `utils/general`: `Position`, points, rects, boxes, `Viewport` (xyflow's Transform), extents, padding, clamping, snapping, renderer transforms, `getViewportForBounds`, auto-pan, overlapping areas |
| [model.blood](model.blood) | `types/nodes`, `types/edges`, `types/handles`, `types/general`: `Node`, `Edge`, `HandleBounds`, `NodeHandle`, `Connection`, markers, `ConnectionMode`, `ZIndexMode` |
| [edge_path.blood](edge_path.blood) | `utils/edges/*`: `getBezierPath`, `getStraightPath`, `getStepPath`, `getSmoothStepPath`, `getSimpleBezierPath`, `getBezierEdgeCenter`, `getEdgeCenter` |
| [graph.blood](graph.blood) | `utils/graph`, `utils/general`, `xyhandle/utils`, `store` internals: default/declared handles, `getEdgePosition`, `getHandlePosition`, `getClosestHandle`, `addEdge`, `reconnectEdge`, `getNodesBounds`, `fitView` bounds, `getNodesInside`, `getIncomers`/`getOutgoers`, `getConnectedEdges`, node extents, `calculateNodePosition`, `update_internals`, `getElementsToRemove`, edge z-index and visibility |
| [changes.blood](changes.blood) | `changes/*`: `NodeChange`, `EdgeChange`, `applyNodeChanges`, `applyEdgeChanges`, selection/deselection changes, changesets, `handleExpandParent` |
| [connection.blood](connection.blood) | `xyhandle`: connection state machine, validation, closest-handle connection, connection line path, node connection lookup |
| [panzoom.blood](panzoom.blood) | `xypanzoom`: input filter, `wheelDelta`, d3-zoom constrain/scale/translate math, pan on scroll, zoom in/out, set center, visible rect |
| [drag.blood](drag.blood) | `xydrag`: drag items, parent selection, multi-drag snap offset, drag item extents, position updates, drag changes |
| [resize.blood](resize.blood) | `xyresizer`: control directions, resize direction, `getDimensionsAfterResize` (min/max size, extents, child extents, aspect ratio), resize changes |
| [minimap.blood](minimap.blood) | `xyminimap`, React Flow MiniMap selectors: viewBox geometry, mask path, node rects, coordinate mapping, zoom/pan |
| [flow.blood](flow.blood) | React Flow store and viewport helpers: `Flow` with selection, deletion, drag, connection, viewport, fit view, resize, `change_parent`, minimap geometry |
| [svg.blood](svg.blood) | React Flow rendering: Background patterns, MarkerDefinitions, edge paths and labels, nodes, handles, connection line, minimap SVG |
| [demo.blood](demo.blood) | A showcase flow and a CLI that writes the example files in [examples/](examples) |
| [examples/flow_ui](examples/flow_ui) | Interactive `pkg/ui` app using `Flow`, canvas rendering, pointer input, sidebar buttons and headless UI tests |

## Quick example

```blood
namespace app

pub fn diagram() -> str {
    let nodes: Vec<sangue.model.Node> = []
    nodes.push(sangue.model.Node {
        id: "a"
        label: "Start"
        position: sangue.geo.Point { x: 0.0, y: 0.0 }
        width: 150.0
        height: 50.0
        source_position: .Right
        target_position: .Left
    })
    nodes.push(sangue.model.Node {
        id: "b"
        label: "Done"
        position: sangue.geo.Point { x: 260.0, y: 0.0 }
        width: 150.0
        height: 50.0
        source_position: .Right
        target_position: .Left
    })
    let edges: Vec<sangue.model.Edge> = []
    edges.push(sangue.model.Edge {
        id: "a-b"
        source: "a"
        target: "b"
        marker_end: .Some(sangue.model.EdgeMarker.new(.ArrowClosed).with_color("#2563eb"))
    })

    let f = sangue.flow.Flow.new(640.0, 360.0).with_nodes(move nodes).with_edges(move edges)
    let _ = f.fit_view(sangue.geo.Padding.all(24.0), false, [])
    sangue.svg.to_svg(f, sangue.svg.SvgOptions.default())
}
```

The `Flow` type is the controller: `select_node`, `select_in_rect`, `delete_selection`, `start_node_drag`/`drag_to`/`end_node_drag`, `start_connection`/`update_connection`/`end_connection`, `set_viewport`, `fit_view`, `handle_wheel`, `resize_start`/`resize_step`/`resize_node`, `change_parent`, `apply_node_changes` and `apply_edge_changes`. Geometry, changes and rendering are also available as free functions for use without `Flow`.

## Demos

### Interactive UI demo

An interactive native window built with Blood's `pkg/ui` lives in [examples/flow_ui](examples/flow_ui). It draws the flow on a `v.canvas` from the same `Flow` state and geometry the library exposes:

```sh
blood run sangue_flow_ui.main
# or: cd examples/flow_ui && blood run sangue_flow_ui.main
```

- **Move nodes**: drag a node; selected nodes move together.
- **Pan**: drag an empty part of the canvas (left, middle or right button).
- **Zoom**: scroll the wheel or pinch; zoom stays within the flow's zoom range and translate extent.
- **Connect**: drag from a handle (cyan source, pink target) to another handle to create an edge.
- **Select**: click a node, Shift+click to add/toggle, or Shift+drag on empty canvas to box-select.
- **Add**: double-click empty canvas, press `A`, or use the sidebar button.
- **Delete**: press Delete/Backspace or use the sidebar button; connected edges go with the node.
- **Fit / Reset / Zoom**: press `F` to fit the view, `R` to reset, `+`/`-` to zoom, or use the sidebar buttons.

The sidebar lists nodes (with their canvas colors) and edges, shows the current selection and status, and the canvas draws a live minimap from `sangue.minimap`. Headless interaction tests in [examples/flow_ui/flow_ui_tests.blood](examples/flow_ui/flow_ui_tests.blood) drive `ui.Scene` with pointer, wheel, key and button input to cover dragging, panning, zooming, connecting, selection, adding and deleting.

### CLI / SVG demo

```sh
blood run sangue.demo.main
# writes examples/basic-flow.svg, examples/basic-flow-minimap.svg and examples/index.html
```

Open [examples/index.html](examples/index.html) in a browser to preview the generated flow diagram. The showcase exercises all five edge styles, markers, labels, selection, handles, background dots and the minimap.

## Verify

```sh
blood test      # library unit tests across geometry, edge paths, graph, changes, connections, pan/zoom, drag, resize, minimap, Flow and SVG, plus the 8 headless UI interaction tests
blood check
blood lint
blood build sangue_flow_ui.main -o flow-ui.exe   # native interactive UI demo
```

The workspace has two members: the `sangue` library at the root and `examples/flow_ui`. The compiler is pinned to Blood `0.0.30` in [workspace.blood](workspace.blood), and dependencies for the UI demo are pinned in [package.lock](package.lock) to the Blood v0.0.30 release (the `ui`, `ui.tokens`, `gpu`, `color`, `motion`, `abi` and ui-internal packages).

## Differences from xyflow

- **Pure Blood, no DOM.** xyflow's framework adapters and DOM measurement/callbacks are replaced by explicit structs and pure functions. `Node` and `Edge` are typed records; a node carries a `label` and an edge carries a `label` instead of arbitrary JS `data` objects.
- **Sizing is declarative.** Nodes use declared `width`/`height` (or measured sizes set through dimension changes) rather than a ResizeObserver. Handles are either declared in `Node.handles` or synthesized as the default 6×6 handles on the node's `source_position`/`target_position` sides.
- **Transforms are one type.** `sangue.geo.Viewport` (`x`, `y`, `zoom`) represents both xyflow's `Viewport` and its `Transform` tuple.
- **Callbacks become state and return values.** Event wiring (`onConnect`, `onNodesChange`, `onViewportChange`, `onError`, etc.) is replaced by mutating `Flow` methods, `NodeChange`/`EdgeChange` values, and `Option` returns. `isValidConnection` has a structural default (`connection_is_allowed`) that callers can check or replace.
- **Rendering is SVG strings.** `svg.to_svg` and `svg.minimap_svg` emit SVG with xyflow-compatible class names and structure; CSS styling and animation are left to the consuming page. There are no React/Svelte components, accessibility descriptions, toolbar components or keyboard handlers.
- **d3-zoom is ported, not vendored.** The constrain, scale, wheel-delta and filter behaviors are ported from d3-zoom's formulas and xyflow's pan/zoom handlers.

## License and attribution

This project is MIT licensed (see [LICENSE](LICENSE)). It is a port of xyflow, Copyright (c) 2019-2025 webkid GmbH, also MIT licensed; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the full notice.