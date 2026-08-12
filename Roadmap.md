# To be prioritized

## NAD

### Voltage control

- For voltage controlled nodes, add information to know what is the corresponding state:

1. PV node with voltage meeting target value
1. PV node with voltage not meeting target value
1. PV node which turned into PQ node

- Display regulating generators specific signalization

### Miscellaneous
- Display xnode name fot tie line / dangling line

## SLD

### Layout

#### SmartSubstationLayout algorithm 
At the moment, there are only 3 SubstationLayout: CGMES, horizontal and vertical.
We coul imagine a SmartSubsationLayout algorithm that would:
- Decide the layout direction itself
- Shift and rotate voltage levels so that there is a minimum of overlapping, transformer crossing.
- As an option, decide to change the direction and the order of a feeder if it improves the diagram