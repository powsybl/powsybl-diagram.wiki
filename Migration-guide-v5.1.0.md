# SLD
## DefaultLabelProvider changes
Starting from this release,
- The DefaultLabelProvider may provide two new types of FeederInfo: "VALUE_CURRENT" and "VALUE_PERMANENT_LIMIT_PERCENTAGE"
- SvgParameters displayCurrentFeederInfo parameter has been removed and is instead a parameter of DefaultLabelProvider
- DirectionalFeederInfo has been renamed to ValueFeederInfo
- LabelDirection enum has a new NONE item.
- ValueFormatter constructor now takes a new parameter for the percentage value precision 

## Adding a new entry in SldParameters: SVGLegendWriter
In this release, the method `getBusLegendInfos` has been removed from `LabelProvider` interface.
Now SLD legends are managed in the `SVGLegendWriter` interface.

See `DefaultSVGLegendWriter` class for usage.