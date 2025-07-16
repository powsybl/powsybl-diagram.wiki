# Single-line diagrams

TODO

# Network-area diagrams

## [PR 694] Remove spring repulsion

It is not possible anymore to set the springRepulsionFactor. It was equal to 0 by default, if you didn't use the function setSpringRepulsionFactor of com.powsybl.diagram.util.forcelayout.ForceLayout you do not need to change anything.

If you used setSpringRepulsionFactor in your code, you will need to remove any mention of it as the method does not exist anymore.