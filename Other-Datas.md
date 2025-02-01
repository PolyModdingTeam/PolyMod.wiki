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

type, idx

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

type, idx, resourceTerrainRequirements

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