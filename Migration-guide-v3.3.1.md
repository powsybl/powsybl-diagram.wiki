# powsybl-single-line-diagram

## CSS changes

### In highlightLineStates.css

Before
```css
.sld-feeder-disconnected {stroke: black}
.sld-feeder-connected-disconnected {stroke-dasharray: 3,3}
.sld-feeder-disconnected-connected {stroke: black; stroke-dasharray: 3,3}
```

After
```css
.sld-wire.sld-feeder-disconnected {stroke: black}
.sld-wire.sld-feeder-connected-disconnected {stroke-dasharray: 3,3}
.sld-wire.sld-feeder-disconnected-connected {stroke: black; stroke-dasharray: 3,3}
```
