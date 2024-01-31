# Display ground disconnectors

## Change in display

Before

![groundDisconnectorBefore](https://github.com/powsybl/powsybl-diagram/assets/93923177/d201d4e3-2b29-4df7-84fa-e88466de5df6)

After

![groundDisconnectorAfter](https://github.com/powsybl/powsybl-diagram/assets/93923177/de196122-716d-4901-9028-51fe7c22c3fc)

## Change in .css

### In ConvergenceLibrary > components.css

Before
```css

.
.
.

.sld-lcc {stroke: var(--sld-vl-color, blue); font-size: 7.43px; fill: none}
/* Stroke none & fill: --sld-vl-color */

.
.
.


.sld-busbar-section.sld-fictitious {stroke: var(--sld-vl-color, #c80000); stroke-width: 1}
```

After
```css

.
.
.

.sld-lcc {stroke: var(--sld-vl-color, blue); font-size: 7.43px; fill: none}
.sld-ground {stroke: var(--sld-vl-color, blue); fill: none}
/* Stroke none & fill: --sld-vl-color */

.
.
.

.sld-busbar-section.sld-fictitious {stroke: var(--sld-vl-color, #c80000); stroke-width: 1}
/* ground disconnector specific */
.sld-ground-disconnection-attach {stroke: var(--sld-vl-color, #c80000); fill: none}
.sld-open .sld-ground-disconnection-ground {stroke: black; fill: none}
.sld-closed .sld-ground-disconnection-ground {stroke: var(--sld-vl-color, #c80000); fill: none}
.sld-ground-disconnection .sld-sw-open {stroke: black; fill: none}
.sld-ground-disconnection .sld-sw-closed {stroke: black; fill: none}
```

### In FlatDesignLibrary > components.css

Before
```css

.
.
.

.sld-lcc {fill: var(--sld-vl-color, blue)}
.sld-node-infos {stroke: none; fill: var(--sld-vl-color, black)}

.
.
.


.sld-busbar-section.sld-fictitious {stroke: var(--sld-vl-color, #c80000); stroke-width: 1}
```

After
```css

.
.
.

.sld-lcc {fill: var(--sld-vl-color, blue)}
.sld-ground {stroke-width: 1.5; stroke:  var(--sld-vl-color, black); fill: none}
.sld-node-infos {stroke: none; fill: var(--sld-vl-color, black)}

.
.
.

.sld-busbar-section.sld-fictitious {stroke: var(--sld-vl-color, #c80000); stroke-width: 1}
/* ground disconnector specific */
.sld-ground-disconnection-attach {stroke: var(--sld-vl-color, #c80000); fill: none}
.sld-open .sld-ground-disconnection-ground {stroke: black; fill: none}
.sld-closed .sld-ground-disconnection-ground {stroke: var(--sld-vl-color, #c80000); fill: none}
.sld-open.sld-ground-disconnection {stroke-width: 1.5; stroke: var(--sld-vl-color, black); fill: none}
.sld-closed.sld-ground-disconnection {fill: var(--sld-vl-color, black)}
```