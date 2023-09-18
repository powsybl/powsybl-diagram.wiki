# Diagram APIs modification



## Rationale
NetworkAreaDiagram and SingleLineDiagram APIs have been modified to: 
- Bring more consistency between both APIs, especially now they share the same github repository
- Offer a better user experience for those who want to play around and customize their diagrams.



## Main changes



### Common
SldParameters and NadParameters to customize diagrams



### SLD 

#### New SvgParameters class

##### Previous version
Parameters used for layout purposes and parameters used for svg construction purposes were mixed into a single `LayoutParameters` class

##### New version
Some parameters from the LayoutParameters class have been migrated to a new SvgParameters class:
* `String prefixId`
* `String undefinedValueSymbol`
* `String languageTag`
* `int voltageValuePrecision`
* `int powerValuePrecision`
* `int angleValuePrecision`
* `int currentValuePrecision`
* `double busInfoMargin`
* `double feederInfosIntraMargin`
* `double feederInfosOuterMargin`
* `boolean feederInfoSymmetry`
* `boolean addNodesInfos`
* `boolean useName`
* `double angleLabelShift`
* `boolean labelCentered`
* `boolean labelDiagonal`
* `boolean tooltipEnabled`
* `boolean svgWidthAndHeightAdded`
* `SvgParameters.CssLocation cssLocation`
* `boolean avoidSVGComponentsDuplication`
* `String diagramName`
* `boolean drawStraightWires`
* `boolean showGrid`
* `boolean showInternalNodes`
* `boolean displayCurrentFeederInfo`

NB: the SvgParameters and LayoutParameters distinction was already there for network-area diagrams. Now both diagrams have differenciated LayoutParameters and SvgParameters classes.



### NAD

#### NetworkAreaDiagram draw function is now static

##### Previous version
```
NetworkAreaDiagram nad = new NetworkAreaDiagram(...);
nad.draw(...);
```

#### New version
`NetworkAreaDiagram.draw(...);`

NB: the NetworkAreaDiagram class is now similar to the SingleLineDiagram class which has a SingleLineDiagram.draw(...) static function.