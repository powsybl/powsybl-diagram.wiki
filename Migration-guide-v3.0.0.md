# powsybl-single-line-diagram

## CSS changes

### More specific CSS classes

1. New class `nad-edge-path` to discriminate lines drawn within `nad-branch-edges` and `nad-3wt-edges`.

Before
```css
.nad-branch-edges polyline, .nad-branch-edges path {stroke: var(--nad-vl-color, lightgrey); stroke-width: 5; fill: none}
(...)
.nad-3wt-edges polyline {stroke: var(--nad-vl-color, lightgrey); stroke-width: 5; fill: none}
(...)
.nad-branch-edges .nad-disconnected polyline, .nad-3wt-edges .nad-disconnected polyline {stroke-dasharray: 10,10}
(...)
.nad-branch-edges .nad-overload polyline, .nad-branch-edges .nad-overload path {animation: line-blink 3s infinite}
```

After
```css
.nad-branch-edges .nad-edge-path, .nad-3wt-edges .nad-edge-path {stroke: var(--nad-vl-color, lightgrey); stroke-width: 5; fill: none}
(...)
.nad-disconnected .nad-edge-path {stroke-dasharray: 10,10}
(...)
.nad-branch-edges .nad-overload .nad-edge-path {animation: line-blink 3s infinite}
```

***

2. New class `nad-winding` to discriminate winding element

Before
```css
.nad-branch-edges circle {stroke: var(--nad-vl-color, lightgrey); stroke-width: 5; fill: none}
(...)
.nad-3wt-nodes circle {stroke: var(--nad-vl-color, lightgrey); stroke-width: 5; fill: none}
```

After
```css
.nad-branch-edges .nad-winding, .nad-3wt-nodes .nad-winding {stroke: var(--nad-vl-color, lightgrey); stroke-width: 5; fill: none}
```

***
3. New class `nad-busnode` to discriminate bus nodes

Before
```css
.nad-vl-nodes circle, .nad-vl-nodes path {fill: var(--nad-vl-color, lightblue)}
```

After
```css
.nad-vl-nodes .nad-busnode {fill: var(--nad-vl-color, lightblue)}
```

***
4. New class `sld-feeder-info` to discriminate the elements generated from a `FeederInfo`

See next paragraph.

***
5. New classes `sld-active-power`/`sld-reactive-power` to discriminate more explicitly active/reactive power elements

In `components.json`, `sld-arrow-p` (resp. `sld-arrow-q`) is replaced by `sld-active-power` (resp. `sld-reactive-power`)

In CSS, before
```css
.sld-arrow-p .sld-label {dominant-baseline: middle}
.sld-arrow-q .sld-label {dominant-baseline: middle}
(...)
.sld-arrow-p {fill:black}
.sld-arrow-q {fill:blue}
```

After
```css
.sld-arrow-p {fill:black}
.sld-arrow-q {fill:blue}
(..)
.sld-feeder-info.sld-active-power {fill:black}
.sld-feeder-info.sld-reactive-power {fill:blue}
```

***
6. New `sld-angle` and `sld-voltage` classes to discriminate the text in the legend (nodes info)

By default, this is now displayed with following style:
```css
.sld-angle, .sld-voltage {font: 10px "Verdana"}
```

***
7. New `sld-legend` class to discriminate the legend (nodes info) elements

No style is applied by default to this class



