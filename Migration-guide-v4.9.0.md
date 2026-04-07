# Single-line diagrams

## Components
If you have added your own custom library with a `components.json` file, its structure has changed: it contains directly the array of components instead of an object with a single components array field.

Before:

```json
{
  "components" : [ {
    "type" : "BREAKER",
(...)
    "styleClass": "sld-current"
  }]
}
```

After:

```json
[ {
    "type" : "BREAKER",
(...)
    "styleClass": "sld-current"
  }]
```

## CSS changes
### Topological styles
The nominal voltage / bus number classes have been separated in two parts; replace for instance
```css
.sld-vl300to500-0 {--sld-vl-color: #FF0000}
.sld-vl300to500-1 {--sld-vl-color: #7F6C00}
.sld-vl300to500-2 {--sld-vl-color: #F6B2FF}
.sld-vl300to500-3 {--sld-vl-color: #996700}
.sld-vl300to500-4 {--sld-vl-color: #FF85EB}
.sld-vl300to500-5 {--sld-vl-color: #B25B00}
.sld-vl300to500-6 {--sld-vl-color: #FF59B5}
.sld-vl300to500-7 {--sld-vl-color: #CC4400}
.sld-vl300to500-8 {--sld-vl-color: #FF2C67}
.sld-vl300to500-9 {--sld-vl-color: #E52600}
```
with
```css
.sld-vl300to500.sld-bus-0 {--sld-vl-color: #FF0000}
.sld-vl300to500.sld-bus-1 {--sld-vl-color: #7F6C00}
.sld-vl300to500.sld-bus-2 {--sld-vl-color: #F6B2FF}
.sld-vl300to500.sld-bus-3 {--sld-vl-color: #996700}
.sld-vl300to500.sld-bus-4 {--sld-vl-color: #FF85EB}
.sld-vl300to500.sld-bus-5 {--sld-vl-color: #B25B00}
.sld-vl300to500.sld-bus-6 {--sld-vl-color: #FF59B5}
.sld-vl300to500.sld-bus-7 {--sld-vl-color: #CC4400}
.sld-vl300to500.sld-bus-8 {--sld-vl-color: #FF2C67}
.sld-vl300to500.sld-bus-9 {--sld-vl-color: #E52600}
```
# Network-area diagrams

## CSS changes

### Text nodes
The structure of text nodes has changed, hence the default CSS rules
```css
.nad-text-nodes foreignObject {overflow: visible; color: black}
.nad-legend-square {width: 20px; height: 20px; background: var(--nad-vl-color, lightgrey);}
```
have been replaced by
```css
foreignObject.nad-text-nodes {overflow: visible; color: black}
.nad-legend-square {display: inline-block; margin-right: 10px; width: 20px; height: 20px; background: var(--nad-vl-color, lightgrey);}
```

### Text edges
The text edges may be bent and thus contain several points, `fill: none` needs to be added to the corresponding CSS rule, that is, in the default CSS:
```css
.nad-text-edges {stroke: black; stroke-width: 3; stroke-dasharray: 6,7; fill: none}
```

### Topological styles
Similarly to SLD, the nominal voltage / bus number classes have been separated in two parts; replace for instance
```css
.nad-vl0to30-line {--nad-vl-color: #afb42b}
.nad-vl0to30-0 {--nad-vl-color: #827717}
.nad-vl0to30-1 {--nad-vl-color: #d4e157}
.nad-vl0to30-2 {--nad-vl-color: #e6ee9c}
.nad-vl0to30-3 {--nad-vl-color: #c0ca33}
.nad-vl0to30-4 {--nad-vl-color: #f0fc83}
.nad-vl0to30-5 {--nad-vl-color: #9e9d24}
.nad-vl0to30-6 {--nad-vl-color: #cddc39}
.nad-vl0to30-7 {--nad-vl-color: #dce775}
.nad-vl0to30-8 {--nad-vl-color: #ddfc88}
```
with
```css
:is(.nad-branch-edges, .nad-3wt-edges, .nad-3wt-nodes) .nad-vl0to30 {--nad-vl-color: #afb42b}
.nad-vl0to30.nad-bus-0 {--nad-vl-color: #827717}
.nad-vl0to30.nad-bus-1 {--nad-vl-color: #d4e157}
.nad-vl0to30.nad-bus-2 {--nad-vl-color: #e6ee9c}
.nad-vl0to30.nad-bus-3 {--nad-vl-color: #c0ca33}
.nad-vl0to30.nad-bus-4 {--nad-vl-color: #f0fc83}
.nad-vl0to30.nad-bus-5 {--nad-vl-color: #9e9d24}
.nad-vl0to30.nad-bus-6 {--nad-vl-color: #cddc39}
.nad-vl0to30.nad-bus-7 {--nad-vl-color: #dce775}
.nad-vl0to30.nad-bus-8 {--nad-vl-color: #ddfc88}
```

## Remove spring repulsion

It is not possible anymore to set the springRepulsionFactor. It was equal to 0 by default, if you didn't use the function setSpringRepulsionFactor of com.powsybl.diagram.util.forcelayout.ForceLayout you do not need to change anything.

If you used setSpringRepulsionFactor in your code, you will need to remove any mention of it as the method does not exist anymore.