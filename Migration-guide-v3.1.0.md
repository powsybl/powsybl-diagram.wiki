# powsybl-single-line-diagram

## `AbstractBaseVoltageDiagramStyleProvider` changes
`isNodeConnectingVoltageLevels(node)` protected method has been renamed to `isNodeConnectingElectricalNodes(node)` because of the voltage level internal phase-shift transformers and because of the voltage level internal two-winding transformers. To return that property, we can use the underlying network equipments, that's why a new `isMultiTerminalNode(node)` protected method has been introduced. In case you're using that class with a `null` network, you can override this with the following code based on the componentType:
```java
        return ComponentTypeName.TWO_WINDINGS_TRANSFORMER.equals(node.getComponentType())
                || ComponentTypeName.THREE_WINDINGS_TRANSFORMER.equals(node.getComponentType())
                || ComponentTypeName.PHASE_SHIFT_TRANSFORMER.equals(node.getComponentType())
                || ComponentTypeName.VSC_CONVERTER_STATION.equals(node.getComponentType())
                || ComponentTypeName.LINE.equals(node.getComponentType());
```

