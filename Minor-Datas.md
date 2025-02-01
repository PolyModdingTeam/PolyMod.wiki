## TerrainData
TerrainData specifies type and idx of a terrain.

### TerrainData.type
Specifies enum value of the terrain, used as a key:
```json
```

### TerrainData.idx
Specifies int enum value of the terrain.
```json
```

## ResourceData
ResourceData contains multiple important parameters concerning units stats and values.

### ResourceData.type
Specifies enum value of the resource, used as a key:
```json
```

### ResourceData.idx
Specifies int enum value of the resource.
```json
```

### ResourceData.resourceTerrainRequirements
Specifies resource terrain requirements to spawn on the tile.
```json
```

## TaskData
TaskData contains information about task type, task idx and improvement unlocked by completing a certain task.

### TaskData.type
Specifies enum value of the task, used as a key:
```json
```

### TaskData.idx
Specifies int enum value of the task.
```json
```

### TaskData.improvementUnlocks
Specifies improvement unlocked by completing the task.
```json
```

## DiplomacyData
DiplomacyData contains seven parameters which concern diplomacy logic, and is the same for all tribes.
Stored as json dictionary, with parameters names in strings as dictionary keys and values in float as dictionary values.
```json
"diplomacyData":{
  "embassyCost":5,
  "embassyIncome":2,
  "embasyGrowthTime":3,
  "embassyMaxLevel":3,
  "embassyTechPriceMultiplier":0.5,
  "embassyUpgradeCost":20,
  "dividendIncome":2
}
```

### DiplomacyData.embassyCost
Defines how much stars it costs to build an embassy:
```json
"embassyCost":5,
```
### DiplomacyData.embassyIncome
Defines embassy income for both tribes per embassy without a peace deal:
```json
"embassyCost":5,
```
### DiplomacyData.embasyGrowthTime
Was scrapped during diplomacy development, unused.
```json
"embasyGrowthTime":3,
```
### DiplomacyData.embassyMaxLevel
Was scrapped during diplomacy development, unused.
```json
"embassyMaxLevel":3,
```
### DiplomacyData.embassyTechPriceMultiplier
Was scrapped during diplomacy development, unused.
```json
"embassyTechPriceMultiplier":0.5,
```
### DiplomacyData.embassyUpgradeCost
Was scrapped during diplomacy development, unused.
```json
"embassyUpgradeCost":20,
```
### DiplomacyData.dividendIncome
Was scrapped during diplomacy development, unused.
```json
"dividendIncome":2
```

## SkinData
SkinData contains information about color and city syllables for a skin.
Lets take forgotten aquarion skin as example:
```json
"skinData": {
  "swamp" : {
    "color" : 6786096,
    "language": "bub,ly,sq,ee,to,ad,bo,swa,bu,oa,squ,am,goo,pho,am,oct"
  }
}
```
### SkinData.SkinType
Specifies type of the skin affected, used as key:
```json
"swamp" : {
```

### SkinData.color
Specifies skin's unique color.
```json
"color" : 6786096,
```

### SkinData.language
Specifies skin's unique city syllables.
```json
"language": "bub,ly,sq,ee,to,ad,bo,swa,bu,oa,squ,am,goo,pho,am,oct"
```