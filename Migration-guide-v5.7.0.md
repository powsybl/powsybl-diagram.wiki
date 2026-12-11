# NAD

## Refactor `Layout` interface

### New maps
The node position setters and getters are replaced. The initial positions map is now split in two: one for nodes the layout can move and one for nodes that stay fixed.
 
| Old | New |
|---|---|
| `setInitialNodePositions(Map<String, Point>)` | `setMovableNodesInitialPositions(Map<String, Point>)` |
| `setNodesWithFixedPosition(Set<String>)` | `setFixedNodesPositions(Map<String, Point>)` |
| `getInitialNodePositions()` | `getMovableNodesInitialPositions()` |
| `getNodesWithFixedPosition()` | `getFixedNodesPositions()` (now returns `Map<String, Point>`) |
 
### Migration
 
- **For movable nodes:** using the old `setInitialNodePositions` map, remove all the entries that are fixed nodes and pass this to `setMovableNodesInitialPositions`.
- **For fixed nodes:** using the same old map, keep only nodes that are fixed (the entries that corresponded to the `Set<String>` passed to the old `setNodesWithFixedPosition)`, and give this to `setFixedNodesPositions`.

### Implementors

Classes that implement `Layout` should add a check to their `run` function to check that a node is not present in both the fixed and movable nodes. The new setter should not throw even if a node is both set in fixed and movable, the exception should only be raised during the `run`

### Other information

For the use of the new Layout interface, please see `LayoutWithInitialPositionsTest` test class

## Add generator subtype icons

Css change in components.css: 

Before:

```
.nad-generator {stroke: var(--nad-vl-color, lightgrey); stroke-width: 3; stroke-linecap: round; fill: none}
.nad-capacitor {stroke: var(--nad-vl-color, lightgrey); stroke-width: 3; fill: none}
```

After:

```
.nad-generator {stroke: var(--nad-vl-color, lightgrey); stroke-width: 3; stroke-linecap: round; fill: none}
.nad-generator-type {stroke: var(--nad-vl-color, lightgrey); stroke-width: 1; stroke-linecap: round; fill: white}
.nad-capacitor {stroke: var(--nad-vl-color, lightgrey); stroke-width: 3; fill: none}
```