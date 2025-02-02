UnitData contains multiple important parameters concerning unit's stats and values.
Lets use baby gragon as example:
```json
"babydragon": {
  "health": 150,
  "defence": 30,
  "movement": 2,
  "range": 1,
  "attack": 30,
  "cost": 10,
  "hidden": true,
  "upgradesFrom": "dragonegg",
  "unitAbilities": [
    "grow",
    "dash",
    "fly",
    "escape",
    "scout",
    "static"
  ],
  "weapon": 7,
  "promotionLimit": 0,
  "idx": 18,
  "growthRate": 3
},
```

### UnitData.type
Specifies enum value of the unit, used as a key:
```json
"babydragon": {
```

### UnitData.idx
Specifies int enum value of the unit.
```json
"idx": 18,
```

### UnitData.hidden
Specifies if unit is hidden from training in cities.
```json
"hidden": true,
```

### UnitData.cost
Specifies cost of the unit.
```json
```

### UnitData.health
Specifies health of the unit.
```json
```

### UnitData.defence
Specifies defence of the unit.
```json
```

### UnitData.movement
Specifies movement of the unit.
```json
```

### UnitData.weapon
Specifies weapon type of the unit.
```json
```

### UnitData.range
Specifies range of the unit.
```json
```

### UnitData.attack
Specifies attack of the unit.
```json
```

### UnitData.unitAbilities
Specifies unit abilities.
```json
```

### UnitData.movementTerrain
Specifies movement terrain of the unit.
```json
```

### UnitData.upgradesFrom
Specifies unit which you can upgrade to get current unit.
```json
```

### UnitData.promotesTo
Specifies unit to which current unit promotes.
```json
```

### UnitData.growthRate
Specifies how much turns unit needs to grow to the next upgrade.
```json
```