# powsybl-single-line-diagram

## Styles refactor

### Nominal voltage style provider
If you are using `NominalVoltageDiagramStyleProvider`, be aware that it has been moved in this release to package `com.powsybl.sld.svg.styles` and renamed to `NominalVoltageStyleProvider`. Note that you don't need a network to construct such a provider anymore. Besides, if you were using the highlight line state `layoutParameters.setHighlightLineStateStyle(true)`, you should replace 
```java
new NominalVoltageDiagramStyleProvider(network);
```
with
```java
new StyleProvidersList(new NominalVoltageStyleProvider(), new HighlightLineStateStyleProvider(network));
```

### Topological style provider
If you are using `TopologicalStyleProvider`, be aware that it has been moved in this release to package `com.powsybl.sld.svg.styles.iidm`. Besides, if you were using the highlight line state `layoutParameters.setHighlightLineStateStyle(true)`, you should replace 
```java
new TopologicalStyleProvider(network);
```
with
```java
new StyleProvidersList(new TopologicalStyleProvider(network), new HighlightLineStateStyleProvider(network));
```

### Style provider interface
`DiagramStyleProvider` has been renamed to `StyleProvider` and moved to package `com.powsybl.sld.svg.styles`. The methods name have been renamed:
- `DiagramStyleProvider::getSvgWireStyles` is renamed into `StyleProvider::getEdgeStyles`
- `DiagramStyleProvider::getSvgNodeStyles` is renamed into `StyleProvider::getNodeStyles`
- `DiagramStyleProvider::getSvgNodeDecoratorStyles` is renamed into `StyleProvider::getNodeDecoratorStyles`
- `DiagramStyleProvider::getZoneLineStyles` is renamed into `StyleProvider::getBranchEdgeStyles`
- `DiagramStyleProvider::getSvgNodeSubcomponentStyles` is renamed into `StyleProvider::getNodeSubcomponentStyles`
- `StyleProvider::getBusInfoStyle` should now return a `List<String>` instead of an `Optional<String>`

### Other style providers
- `BasicStyleProvider` has been moved to package `com.powsybl.sld.svg.styles`,
- `AbstractBaseVoltageDiagramStyleProvider` has been renamed to `AbstractVoltageStyleProvider` and moved to package `com.powsybl.sld.svg.styles`,
- a new style provider `AnimatedFeederInfoStyleProvider` for animating arrows of feeder infos has been added
- a new abstract basic style provider `AbstractStyleProvider` has been added
- a new style provider `StyleProvidersList` has been added to have multiple style providers at once

### Id escaping
If you are using id escaping which was in `DiagramStyles` utility class, these methods have been moved to `com.powsybl.sld.util.IdUtil` in this release.

### Style classes
If you are using style classes constants which were in `DiagramStyles` utility class, this class has been renamed to `com.powsybl.sld.svg.styles.StyleClassConstants` in this release.

### Highlight line state
The `highlightLineStateStyle` parameter in `LayoutParameters` has been removed and replaced by a style provider class `HighlightLineStateStyleProvider`. As mentioned above, if you were using a `TopologicalStyleProvider` with `layoutParameters.setHighlightLineStateStyle(true)`, you should replace
```java
new NominalVoltageDiagramStyleProvider(network);
```
with
```java
new StyleProvidersList(new NominalVoltageStyleProvider(), new HighlightLineStateStyleProvider(network));
```

## CSS changes

### For single-line diagrams

#### components.css

##### In ConvergenceLibrary

Before
```css
...
.sld-wire {stroke: var(--sld-vl-color, #c80000); fill: none}
/* Stroke --sld-vl-color with fallback blue */
.sld-load {stroke: var(--sld-vl-color, blue); fill: none}
.sld-generator {stroke: var(--sld-vl-color, blue); fill: none}
.sld-two-wt {stroke: var(--sld-vl-color, blue); fill: none}
...
.sld-node {stroke: none; fill: black}
.sld-flash {stroke: none; fill: black}
.sld-lock {stroke: none; fill: black}
/* Fonts */
.sld-label {stroke: none; fill: black; font: 8px serif}
...
.sld-feeder-info.sld-active-power {fill:black}
.sld-feeder-info.sld-reactive-power {fill:blue}
.sld-frame {fill: var(--sld-background-color, transparent)}
/* Stroke maroon for fictitious switch */
```

After
```css
...
.sld-wire {stroke: var(--sld-vl-color, #c80000); fill: none}
/* Stroke --sld-vl-color with fallback blue */
.sld-load {stroke: var(--sld-vl-color, blue); fill: none}
**.sld-battery {stroke: var(--sld-vl-color, blue); fill: none}**
.sld-generator {stroke: var(--sld-vl-color, blue); fill: none}
.sld-two-wt {stroke: var(--sld-vl-color, blue); fill: none}
...
.sld-node {stroke: none; fill: black}
.sld-flash {stroke: none; fill: black}
.sld-lock {stroke: none; fill: black}
**.sld-unknown {stroke: none; fill: black}**
/* Fonts */
.sld-label {stroke: none; fill: black; font: 8px serif}
...
.sld-feeder-info.sld-active-power {fill:black}
.sld-feeder-info.sld-reactive-power {fill:blue}
**.sld-feeder-info.sld-current {fill:purple}**
.sld-frame {fill: var(--sld-background-color, transparent)}
/* Stroke maroon for fictitious switch */
```
There are also changes in the corresponding components.json file: 

Before
```json
      "fileName" : "load.svg"
    } ],
    "styleClass" : "sld-load"
  }, {
    "type" : "GENERATOR",
    "anchorPoints" : [ {
...
"styleClass" : "sld-lock"
  }, {
    "type" : "ARROW_ACTIVE",
...
   "styleClass" : "sld-arrow-in"
    } ],
    "styleClass" : "sld-reactive-power"
  } ]
}
```json

After
```json
      "fileName" : "load.svg"
    } ],
    "styleClass" : "sld-load"
  }, **{**
    **"type" : "BATTERY",**
    **"anchorPoints" : [ {**
      **"x" : 0,**
      **"y" : -4,**
      **"orientation" : "VERTICAL"**
    **}, {**
      **"x" : 0,**
      **"y" : 5,**
      **"orientation" : "VERTICAL"**
    **} ],**
    **"size" : {**
      **"width" : 16.0,**
      **"height" : 10.0**
    **},**
    **"transformations" : {},**
    **"subComponents" : [ {**
      **"name" : "BATTERY",**
      **"fileName" : "battery.svg"**
    **} ],**
    **"styleClass" : "sld-battery"**
  **}**, {
    "type" : "GENERATOR",
    "anchorPoints" : [ {
...
"styleClass" : "sld-lock"
  }, **{**
    **"type" : "UNKNOWN_COMPONENT",**
    **"anchorPoints" : [ {**
      **"x" : 0.0,**
      **"y" : -5.5,**
      **"orientation" : "VERTICAL"**
    **}, {**
      **"x" : 0.0,**
      **"y" : 5.5,**
      **"orientation" : "VERTICAL"**
    **}, {**
      **"x" : -9.5,**
      **"y" : 0.0,**
      **"orientation" : "HORIZONTAL"**
    **}, {**
      **"x" : 9.5,**
      **"y" : 0.0,**
      **"orientation" : "HORIZONTAL"**
    **} ],**
    **"size" : {**
      **"width" : 20.0,**
      **"height" : 20.0**
    **},**
    **"transformations" : {},**
    **"subComponents" : [ {**
      **"name" : "UNKNOWN_COMPONENT",**
      **"fileName" : "unknown-component.svg"**
    **} ],**
    **"styleClass" : "sld-unknown"**
  **}**,{
    "type" : "ARROW_ACTIVE",
...
   "styleClass" : "sld-arrow-in"
    } ],
    "styleClass" : "sld-reactive-power"
  }**, {**
    **"type": "ARROW_CURRENT",**
    **"size": {**
      **"width": 10.0,**
      **"height": 10.0**
    **},**
    **"transformations": {**
      **"LEFT": "ROTATION",**
      **"RIGHT": "ROTATION"**
    **},**
    **"subComponents": [**
      **{**
        **"name": "UP",**
        **"fileName": "arrow-up.svg",**
        **"styleClass": "sld-arrow-out"**
      **},**
      **{**
        **"name": "DOWN",**
        **"fileName": "arrow-down.svg",**
        **"styleClass": "sld-arrow-in"**
      **}**
    **],**
    **"styleClass": "sld-current"**
  **}**]
}
```json

##### In FlatDesignLibrary

Before
```css
.sld-wire {stroke: var(--sld-vl-color, #c80000); fill: none}
.sld-load {fill: var(--sld-vl-color, blue)}
.sld-generator {fill: var(--sld-vl-color, blue)}
.sld-winding {fill: var(--sld-vl-color, blue)}
...
.sld-node {stroke: none; fill: black}
.sld-flash {stroke: none; fill: black}
.sld-lock {stroke: none; fill: black}
/* Fonts */
.sld-label {stroke: none; fill: black; font: 8px serif}
...
.sld-feeder-info.sld-active-power {fill: #37474f}
.sld-feeder-info.sld-reactive-power {fill: #0277bd}
.sld-frame {fill: var(--sld-background-color, transparent)}
/* fictitious switches and busbar */
...
```

After
```css
.sld-wire {stroke: var(--sld-vl-color, #c80000); fill: none}
.sld-load {fill: var(--sld-vl-color, blue)}
**.sld-battery {fill: var(--sld-vl-color, blue)}**
.sld-generator {fill: var(--sld-vl-color, blue)}
.sld-winding {fill: var(--sld-vl-color, blue)}
...
.sld-node {stroke: none; fill: black}
.sld-flash {stroke: none; fill: black}
.sld-lock {stroke: none; fill: black}
**.sld-unknown {stroke: none; fill: black}**
/* Fonts */
.sld-label {stroke: none; fill: black; font: 8px serif}
...
.sld-feeder-info.sld-active-power {fill: #37474f}
.sld-feeder-info.sld-reactive-power {fill: #0277bd}
.sld-feeder-info.sld-current {fill:#800080}
.sld-frame {fill: var(--sld-background-color, transparent)}
/* fictitious switches and busbar */
...
```

There are also changes in the corresponding components.json file: 

Before
```json
      "styleClass": "sld-load"
    },
    {
      "type": "GENERATOR",
      "anchorPoints": [
...
 "styleClass": "sld-node"
    },
    {
      "type": "ARROW_ACTIVE",
...
 ],
      "styleClass": "sld-reactive-power"
    }
  ]
}
```

After
```json
      "styleClass": "sld-load"
    },
    {
      "type": "BATTERY",
      "anchorPoints": [
        {
          "x": 0,
          "y": -4.5,
          "orientation": "VERTICAL"
        },
        {
          "x": 0,
          "y": 6,
          "orientation": "VERTICAL"
        }
      ],
      "size": {
        "width": 16.0,
        "height": 12.0
      },
      "subComponents": [
        {
          "name": "BATTERY",
          "fileName": "battery.svg"
        }
      ],
      "styleClass": "sld-battery"
    },
    {
      "type": "GENERATOR",
      "anchorPoints": [
...
"styleClass": "sld-node"
    },
**    {**
      **"type" : "UNKNOWN_COMPONENT",**
      **"anchorPoints" : [ {**
        **"x" : 0.0,**
        **"y" : -5.5,**
        **"orientation" : "VERTICAL"**
      **}, {**
        **"x" : 0.0,**
        **"y" : 5.5,**
        **"orientation" : "VERTICAL"**
      **}, {**
        **"x" : -9.5,**
        **"y" : 0.0,**
        **"orientation" : "HORIZONTAL"**
      **}, {**
        **"x" : 9.5,**
        **"y" : 0.0,**
        **"orientation" : "HORIZONTAL"**
      **} ],**
      **"size" : {**
        **"width" : 20.0,**
        **"height" : 20.0**
      **},**
      **"transformations" : {},**
      **"subComponents" : [ {**
        **"name" : "UNKNOWN_COMPONENT",**
        **"fileName" : "unknown-component.svg"**
      **} ],**
      **"styleClass" : "sld-unknown"**
    **},**
    {
      "type": "ARROW_ACTIVE",
...
 ],
      "styleClass": "sld-reactive-power"
    }**, {**
      **"type": "ARROW_CURRENT",**
      **"size": {**
        **"width": 10.0,**
        **"height": 10.0**
      **},**
      **"transformations": {**
        **"LEFT": "ROTATION",**
        **"RIGHT": "ROTATION"**
      **},**
      **"subComponents": [**
        **{**
          **"name": "UP",**
          **"fileName": "arrow-up.svg",**
          **"styleClass": "sld-arrow-out"**
        **},**
        **{**
          **"name": "DOWN",**
          **"fileName": "arrow-down.svg",**
          **"styleClass": "sld-arrow-in"**
        **}**
      **],**
      **"styleClass": "sld-current"**
    **}**
  ]
}
```

#### In tautologies.css

Before
```css
.sld-bottom-feeder .sld-label {dominant-baseline: hanging}
.sld-active-power .sld-label {dominant-baseline: middle}
.sld-reactive-power .sld-label {dominant-baseline: middle}
```
After
```css
.sld-bottom-feeder .sld-label {dominant-baseline: hanging}
.sld-active-power .sld-label {dominant-baseline: **mathematical**}
.sld-reactive-power .sld-label {dominant-baseline: **mathematical**}
**.sld-current .sld-label {dominant-baseline: mathematical}**
```

### In network-area diagrams

#### In nominalStyle.css and in topologicalStyle.css

Before
```css
.nad-active path {stroke: none; fill: #546e7a}
.nad-active {visibility: visible}
.nad-reactive {visibility: hidden}
.nad-reactive path {stroke: none; fill: #0277bd}
.nad-text-background {flood-color: #90a4aeaa}
```

After
```css
.nad-active path {stroke: none; fill: #546e7a}
.nad-reactive path {stroke: none; fill: #0277bd}
.nad-current path {stroke: none; fill: #bd4802}
.nad-text-background {flood-color: #90a4aeaa}
```