# Fix 3WT feeder info on voltage level graphs

## Rationale
The active power values displayed on this drawing do not comply with the Kirchhoff laws. 

The arrow directions on the three-winding transformer legs that are external to hte voltage level, as well as the associated values, are wrong.

![3wt1](https://github.com/powsybl/powsybl-diagram/assets/93923177/5a05e643-3e62-4186-9d42-ab83b7d4a0a3)

## Bug fix

![3wt2](https://github.com/powsybl/powsybl-diagram/assets/93923177/28a449f1-3043-4c78-b9ca-838fa821a7ec)

Arrow directions have been reversed and we display the opposite of the previous power values. The active power values of this voltage level now verify the Kirchhoff laws.