# SLD

## Decrease path finding grid memory usage

In com.powsybl.sld.layout.pathfinding.Grid.Node

| Old method                                          | New method                       |
|-----------------------------------------------------|----------------------------------|
| `Node(Point p, boolean available, double distance)` | `Node(Point p, double distance)` |

The availability that was previously stored in the node is now stored inside a BitSet in the Grid itself. All nodes are considered unavailable at the start (as they were before).

com.powsybl.sld.layout.pathfinding.Grid(int width, int height) now throws PowsyblException for non positive width/heigth

com.powsybl.sld.layout.pathfinding.Grid accessors (setAvailability(double x, double y, boolean available) and updateNode(Point point, int cost, double distance, Node parent)) now throw PowsyblException for nodes outside of the Grid.


## HighlightLineStateStyleProvider and null Network parameter

`HighlightLineStateStyleProvider(Network network)` now rejects a null network at construction time.
Pass a non-null `Network` to `HighlightLineStateStyleProvider`.

## insertHookNodesAtFeeders
`insertHookNodesAtFeeders` now takes a `LayoutParameters` parameter.  
`insertHookNodesAtFeeders()` --> `insertHookNodesAtFeeders(layoutParameters)`

# NAD

## Customize injection style

### Network Area Diagram customStyle.css change

This version adds support for customizing injection styles in Network Area Diagrams.

The default CSS now contains:

```
.nad-injections .nad-edge-path,
.nad-injections g > * {
    stroke: var(--nad-vl-color, inherit);
    stroke-width: inherit;
    stroke-dasharray: inherit;
}
```

This rule propagates the style properties defined by CustomStyleProvider to the graphical elements of an injection.

### Required action

No action is required if the application uses the customStyle.css provided by PowSyBl.

Applications that provide or override their own customStyle.css must add the following rule:

```
.nad-injections .nad-edge-path,
.nad-injections g > * {
    stroke: var(--nad-vl-color, inherit);
    stroke-width: inherit;
    stroke-dasharray: inherit;
}
```

Without this rule, custom injection styles—color, width, and dash pattern—may not be applied correctly.

### Additional API change

The CustomStyleProvider constructor now takes an additional map:

```
public CustomStyleProvider(
        Map<String, BusNodeStyles> busNodesStyles,
        Map<String, EdgeStyles> edgesStyles,
        Map<String, ThreeWtStyles> threeWtsStyles,
        Map<String, InjectionStyles> injectionStyles)
```

Existing calls must be updated as follows:

```
new CustomStyleProvider(
    busNodesStyles,
    edgesStyles,
    threeWtsStyles,
    Map.of()
);
```
## getNextDepthVoltageLevels

Use `VoltageLevelFilter#getNextDepthVoltageLevels(List<VoltageLevel>)` instead of `VoltageLevelFilter#getNextDepthVoltageLevels(Network, List<VoltageLevel>)`
