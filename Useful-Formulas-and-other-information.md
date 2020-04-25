# Accuracy rating
> accuracy > 0.0005 = S++   
> accuracy > 0.0025 = S+   
> accuracy > 0.005 = S   
> accuracy > 0.01 = A+   
> accuracy > 0.015 = A   
> accuracy > 0.02 = A-   
> accuracy > 0.03 = B+   
> accuracy > 0.05 = B   
> accuracy > 0.1 = B-   
> accuracy > 0.15 = C+   
> accuracy > 0.2 = C   
> accuracy > 0.25 = C-   
> accuracy > 0.3 = D   
> accuracy > 0.4 = E   
> accuracy > 0.5 = F   
> accuracy > 0.6 = G   
> accuracy > 0.8 = I   
> accuracy > 1.0 = J   
> accuracy > 1.2 = K   
> accuracy > 1.4 = L   

# Star level result Formula  
Part from *SomeWeapon.SGO :  
```json
      "type": "ptr",
      "name": "AmmoDamage",
      "value": [
        {
          "type": "float",
          "value": 12000    // base value
        },
        {
          "type": "int",
          "value": 8       // type, ReloadTime, FireRate, AmmoSpeed,
        },                 // FireAccuracy, FireAccuracy are different
        {
          "type": "int",
          "value": 1
        },
        {
          "type": "int",
          "value": 8      // Max Star Level
        },
        {
          "type": "float",
          "value": 0.5    // parameter_1 (p1)
        },
        {
          "type": "float",
          "value": 0.5   // parameter_2 (p2)
        }
      ]
```
```
result = BASE_VALUE * (p1 * (TARGET_LEVEL / 5)^p2 - p1 + 1)
```
LaTeX:  
![](http://latex.codecogs.com/png.latex?\\z={b}\times{(p1\times({S\over5})^{p2}-p1+1)})

# Weapon Categories
### EDF 5
|Class|Category|ID|
|---|---|---|
|Ranger|Assualt Rifles|000|
|Ranger|Shotguns|1|
|Ranger|Sniper Rifles|2|
|Ranger|Rocket Launcher|3|
|Ranger|Missile Launcher|4|
|Ranger|Grenades|5|
|Ranger|Special|6|
|Ranger|Support|7|
|Ranger|Vehicle 1|8|
|Ranger|Vehicle 2|9|
|Ranger|Vehicle 3|10|
|Wing Diver|Short Range|100|
|Wing Diver|Middle Laser|101|
|Wing Diver|Middle Thunder|102|
|Wing Diver|Middle Beam|103|

### EDF 4.1
|Class|Category|ID|
|---|---|---|
|Ranger|Assualt Rifles|00|