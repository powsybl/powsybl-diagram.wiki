# SLD
## Permanent limit percentage calculation in DefaultLabelProvider
In `com.powsybl.sld.svg.DefaultLabelProvider`, the local permanent limit percentage calculation has been removed in favor of `com.powsybl.diagram.util.PermanentLimitPercentageMax#getPermanentLimitPercentageMax`.

**Impacts**:
* **Undefined limits value**: When no permanent current limit is defined on an equipment, the calculated percentage is now `Double.NaN` instead of `0.0`.
* **Diagram rendering**: For equipment without defined permanent limits, the label now displays `— %` (or the configured `undefinedValueSymbol`) instead of `0 %` or `0.0 %`.
* **Feeder info**: `ValueFeederInfo` with label `VALUE_PERMANENT_LIMIT_PERCENTAGE` will now contain `Double.NaN` instead of `0.0` when limits are missing. Existing tests or custom post-processors relying on this value should be updated accordingly.