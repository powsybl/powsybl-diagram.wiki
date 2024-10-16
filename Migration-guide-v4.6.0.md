# WIP

# Single Line Diagram

## PR #643
### Changes in animations.css 
After:

`.sld-arrow-animation-high-speed { --sld-arrow-animation-parameters: 1s infinite linear }`

Add:

`@keyframes sld-overload-blink-animation {`
  `0%,`
  `80%,`
  `100% {`
    `stroke-width: 1;`
  `}`
  `40% {`
    `stroke: #ffeb3b; /* Yellow for overload */`
    `stroke-width: 2;`
  `}`
`}`

`@keyframes sld-overvoltage-blink-animation {`
  `0%,`
  `80%,`
  `100% {`
    `stroke-width: 1;`
  `}`
  `40% {`
    `stroke: #ff5722;`
    `stroke-width: 2;`
  `}`
`}`

`@keyframes sld-undervoltage-blink-animation {`
  `0%,`
  `80%,`
  `100% {`
    `stroke-width: 1;`
  `}`
  `40% {`
    `stroke: #00BCD4; /* Blue for undervoltage */`
    `stroke-width: 2;`
  `}`
`}`

`.sld-overload {`
  `animation: sld-overload-blink-animation 3s infinite;`
`}`

`.sld-vl-overvoltage {`
  `animation: sld-overvoltage-blink-animation 3s infinite;`
`}`

`.sld-vl-undervoltage {`
  `animation: sld-undervoltage-blink-animation 3s infinite;`
`}`

## PR #633
TODO

## PR #638
TODO

# Network-Area Diagram

## PR #637
TODO

## PR #646
TODO