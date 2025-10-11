# 出生配置文件 (SpawnSettings.json)

**注意**：此文件位于 `mpmissions\dayzOffline.<地图名>\expansion\settings\` 文件夹中，是**地图特定**的配置。

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `7` | 配置文件版本号（不要修改，除非你知道后果）|
| `EnableSpawnSelection` | `1` | 是否启用出生点选择<br>• `0` = 禁用（使用原版出生系统）<br>• `1` = 启用出生点选择菜单 |
| `SpawnOnTerritory` | `0` | 是否在领地出生<br>• `0` = 禁用<br>• `1` = 玩家可以选择在自己的领地出生 |
| **出生位置配置** | | |
| `SpawnLocations` | `[数组]` | 出生地点数组<br>定义可选的出生地点和坐标<br>具体配置见下方 JSON 示例 |
| **初始装备** | | |
| `StartingClothing` | `{对象}` | 初始服装配置对象<br>定义玩家出生时的服装<br>具体配置见下方 JSON 示例 |
| `StartingGear` | `{对象}` | 初始装备配置对象<br>定义玩家出生时的物品<br>具体配置见下方 JSON 示例 |
| **装备加载系统** | | |
| `UseLoadouts` | `0` | 是否使用装备加载<br>• `0` = 不使用装备加载系统<br>• `1` = 使用装备加载系统（从 Loadouts 文件夹加载）|
| `MaleLoadouts` | `[数组]` | 男性装备加载列表<br>定义男性角色可用的装备加载和概率 |
| `FemaleLoadouts` | `[数组]` | 女性装备加载列表<br>定义女性角色可用的装备加载和概率 |
| **出生数值** | | |
| `SpawnHealthValue` | `100.0` | 出生时的健康值<br>• `100.0` = 满血出生 |
| `SpawnEnergyValue` | `500.0` | 出生时的能量值（饱食度）|
| `SpawnWaterValue` | `500.0` | 出生时的水分值（口渴度）|
| **重生冷却** | | |
| `EnableRespawnCooldowns` | `1` | 是否启用重生冷却<br>• `0` = 禁用冷却<br>• `1` = 启用重生冷却时间 |
| `RespawnCooldown` | `120` | 重生冷却时间（秒）<br>玩家死亡后需等待多久才能重生<br>默认：120 秒 = 2 分钟 |
| `TerritoryRespawnCooldown` | `240` | 领地重生冷却时间（秒）<br>在领地出生的冷却时间<br>默认：240 秒 = 4 分钟 |
| **多重出生惩罚** | | |
| `PunishMultispawn` | `1` | 是否惩罚多重出生<br>• `0` = 不惩罚<br>• `1` = 惩罚短时间内多次重生的玩家 |
| `PunishCooldown` | `120` | 惩罚冷却时间（秒）<br>额外的惩罚性冷却时间 |
| `PunishTimeframe` | `300` | 惩罚时间框架（秒）<br>在此时间内多次重生会受到惩罚<br>默认：300 秒 = 5 分钟 |
| **其他设置** | | |
| `CreateDeathMarker` | `1` | 是否创建死亡标记<br>• `0` = 不创建<br>• `1` = 玩家死亡时在地图上创建标记 |
| `BackgroundImagePath` | `"DayZExpansion/SpawnSelection/GUI/textures/wood_background.edds"` | 出生选择菜单背景图片路径 |

---

## SpawnLocations 配置示例（出生地点）

```json
"SpawnLocations": [
    {
        "Name": "Svetloyarsk",              // 地点名称
        "Positions": [                      // 出生坐标数组
            [14273.20, 2.40, 13053.30],    // 坐标 [X, Y, Z] - 第一个坐标用于地图预览
            [14407.30, 2.0, 13253.0],      // 可选出生点 1
            [14142.40, 3.30, 13290.20]     // 可选出生点 2
            // 如果只有一个坐标，玩家总是在该位置出生
            // Y值设为0时，游戏会自动寻找地形高度
        ],
        "UseCooldown": 1                    // 是否使用冷却（待确认）
    },
    {
        "Name": "Berezino",
        "Positions": [
            [12915.70, 3.40, 9278.20],
            [13057.20, 2.30, 9584.48]
        ],
        "UseCooldown": 1
    }
]
```

**坐标说明**：
- **X**：北-南方向
- **Y**：高度（海拔）。设为 0 时自动寻找地形高度（注意：可能忽略石头、树木、建筑）
- **Z**：东-西方向

---

## StartingClothing 配置示例（初始服装）

```json
"StartingClothing": {
    "EnableCustomClothing": 1,          // 是否启用自定义服装
    "SetRandomHealth": 1,               // 是否设置随机耐久度
    "Headgear": [],                     // 头部装备类名数组（随机选择）
    "Glasses": [],                      // 眼镜
    "Masks": [],                        // 面具
    "Tops": [                           // 上装（随机选择一件）
        "TShirt_Green",
        "TShirt_Blue",
        "TShirt_Black"
    ],
    "Vests": [],                        // 背心
    "Gloves": [],                       // 手套
    "Pants": [                          // 裤子（随机选择一条）
        "CanvasPants_Beige",
        "CanvasPants_Blue"
    ],
    "Belts": [],                        // 腰带
    "Shoes": [                          // 鞋子（随机选择一双）
        "AthleticShoes_Blue",
        "AthleticShoes_Grey"
    ],
    "Armbands": [],                     // 臂章
    "Backpacks": [                      // 背包（随机选择一个）
        "TaloonBag_Blue",
        "TaloonBag_Green"
    ]
}
```

---

## StartingGear 配置示例（初始装备）

```json
"StartingGear": {
    "EnableStartingGear": 1,            // 是否启用初始装备
    "ApplyEnergySources": 1,            // 是否应用能量源（电池等）
    "SetRandomHealth": 1,               // 是否设置随机耐久度
    "UpperGear": [                      // 上装容器内的物品
        {
            "ClassName": "Rag",
            "Quantity": 4,
            "Attachments": []
        },
        {
            "ClassName": "Apple",
            "Quantity": -1,             // -1 = 使用默认数量
            "Attachments": []
        }
    ],
    "PantsGear": [],                    // 裤子容器内的物品
    "BackpackGear": [],                 // 背包内的物品
    "VestGear": [],                     // 背心内的物品
    "PrimaryWeapon": {},                // 主武器
    "SecondaryWeapon": {}               // 副武器
}
```

---

## Loadouts 配置示例（装备加载）

```json
"MaleLoadouts": [
    {
        "Loadout": "PlayerSurvivorLoadout",  // 装备加载文件名
        "Chance": 1.0                        // 选择概率（0.0-1.0）
    }
],
"FemaleLoadouts": [
    {
        "Loadout": "PlayerSurvivorLoadout",
        "Chance": 1.0
    }
]
```

---

### 完整配置示例（简化）

```json
{
    "m_Version": 7,
    "SpawnLocations": [ /* ... */ ],
    "StartingClothing": { /* ... */ },
    "EnableSpawnSelection": 1,
    "SpawnOnTerritory": 0,
    "StartingGear": { /* ... */ },
    "UseLoadouts": 0,
    "MaleLoadouts": [ /* ... */ ],
    "FemaleLoadouts": [ /* ... */ ],
    "SpawnHealthValue": 100.0,
    "SpawnEnergyValue": 500.0,
    "SpawnWaterValue": 500.0,
    "EnableRespawnCooldowns": 1,
    "RespawnCooldown": 120,
    "TerritoryRespawnCooldown": 240,
    "PunishMultispawn": 1,
    "PunishCooldown": 120,
    "PunishTimeframe": 300,
    "CreateDeathMarker": 1,
    "BackgroundImagePath": "DayZExpansion/SpawnSelection/GUI/textures/wood_background.edds"
}
```

---

### 使用建议

1. **出生点**：为主要城镇添加多个出生位置
2. **防止刷新**：启用 `PunishMultispawn` 防止玩家快速自杀重生
3. **重生冷却**：设置合理的冷却时间（60-300秒）
4. **初始装备**：
   - 轻度：基础服装 + 少量食物/水
   - 中度：完整服装 + 基础工具
   - 困难：最少装备，增加挑战

---

**参考资料**：
- [设置出生选择](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Setting-up-Spawn-Selection)
- [设置出生装备](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Setting-up-Spawn-Gear)

