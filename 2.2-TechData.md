
TechData contains multiple important parameters concerning technologies stats and values.
Lets use basic tech as an example:
```json
"basic": {
  "techUnlocks": [
    "organization",
    "climbing",
    "fishing",
    "hunting",
    "riding"
  ],
  "unitUnlocks": [
    "giant",
    "bunny",
    "scout",
    "transportship",
    "warrior",
    "babydragon",
    "firedragon",
    "dagger"
  ],
  "improvementUnlocks": [
    "city",
    "ruin",
    "landfill"
  ],
  "movementUnlocks": {
    "field": 1,
    "forest": 2,
    "ice": 1,
    "wetland":2
  },
  "cost": 0,
  "idx": 0
},
```

### TechData.type
Specifies enum value of the tech, used as a key:
```json
"basic": {
```

### TechData.idx
Specifies int enum value of the tech.
```json
"idx": 0
```

### TechData.cost
Specifies cost tier of the tech.
```json
"cost": 0,
```

### TechData.techUnlocks
Specifies other techs which are can be bought after bying this tech.
```json
"techUnlocks": [
  "organization",
  "climbing",
  "fishing",
  "hunting",
  "riding"
],
```

### TechData.improvementUnlocks
Specifies improvements unlocked after bying this tech.
```json
"improvementUnlocks": [
  "city",
  "ruin",
  "landfill"
],
```

### TechData.unitUnlocks
Specifies units unlocked after bying this tech.
```json
"unitUnlocks": [
  "giant",
  "bunny",
  "scout",
  "transportship",
  "warrior",
  "babydragon",
  "firedragon",
  "dagger"
],
```

### TechData.abilityUnlocks
Specifies player abilities unlocked after bying this tech.
As basic tech has no player abilities unlocked by it, lets take example from free spirit tech:
```json
"abilityUnlocks": [
  "disband"
],
```

### TechData.taskUnlocks
Specifies tasks unlocked after bying this tech.
As basic tech has no task unlocked by it, lets take example from trade tech:
```json
"taskUnlocks": [
  "wealth"
],
```

### TechData.movementUnlocks
Specifies terrain movement unlocked after bying this tech.
```json
"movementUnlocks": {
  "field": 1,
  "forest": 2,
  "ice": 1,
  "wetland":2
},
```

### TechData.defenceBonusUnlocks
Specifies terrain defence bonuses unlocked after bying this tech.
As basic tech has no defence bonuses unlocked by it, lets take example from aquatism tech:
```json
"defenceBonusUnlocks": {
  "water": 15,
  "ocean": 15
},
```