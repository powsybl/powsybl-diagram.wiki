# CSS changes

In this release the CSS class names have changed for voltage levels / topological coloring, to enable dealing with base voltage ranges: the `sld-vlXXX` CSS classes are replaced by `sld-vlXXXtoYYY`. This allows to narrow down the number of CSS classes used.
These styles are defined through a `BaseVoltageStyle` which is needed when constructing a `NominalVoltageDiagramStyleProvider` or a `TopologicalStyleProvider`. This `BaseVoltageStyle` can be defined by a `base-voltages.yml` file, very similarly to what it used to be with `BaseVoltageColor` (used before v1.9.0).