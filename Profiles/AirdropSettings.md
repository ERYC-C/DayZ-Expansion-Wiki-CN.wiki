# 空投配置文件 (AirdropSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `8` | 配置文件版本号（不要修改，除非你知道后果）|
| **地图标记设置** | | |
| `ServerMarkerOnDropLocation` | `1` | 是否在空投落点创建地图标记<br>• `0` = 不创建标记<br>• `1` = 在空投落点创建地图标记 |
| `Server3DMarkerOnDropLocation` | `1` | 是否显示3D标记（需要 ServerMarkerOnDropLocation = 1）<br>• `0` = 不显示3D标记<br>• `1` = 同时显示3D标记 |
| `ShowAirdropTypeOnMarker` | `1` | 标记名称是否显示空投类型（需要 ServerMarkerOnDropLocation = 1）<br>• `0` = 不显示空投类型<br>• `1` = 显示类型（如：Military、Medical、Basebuilding）|
| `HideCargoWhileParachuteIsDeployed` | `1` | 降落伞展开时是否隐藏货箱<br>• `0` = 不隐藏<br>• `1` = 隐藏货箱（直到降落伞收起）|
| **飞行参数** | | |
| `HeightIsRelativeToGroundLevel` | `1` | 飞行高度是否相对于地面<br>• `0` = 绝对高度（不适应地形起伏）<br>• `1` = 相对高度（根据地形调整飞行高度）|
| `Height` | `450.0` | 飞机飞行高度（米）|
| `DropZoneHeight` | `450.0` | 投放区域高度（米）|
| `FollowTerrainFraction` | `0.5` | 地形跟随精度（0.0 到 1.0）<br>仅在 HeightIsRelativeToGroundLevel = 1 时生效 |
| `Speed` | `35.0` | 飞机速度（米/秒）<br>注意：不影响货箱下落速度 |
| `DropZoneSpeed` | `35.0` | 投放区域速度（米/秒）|
| `Radius` | `1.0` | 飞机投放货箱的半径范围（米）|
| **空投货箱设置** | | |
| `InfectedSpawnRadius` | `50.0` | 感染者生成半径（米）<br>货箱落地后，感染者在此半径内生成 |
| `InfectedSpawnInterval` | `250` | 感染者生成间隔（毫秒）<br>用于错开生成时间 |
| `ItemCount` | `50` | 货箱物品数量（全局默认值）<br>• 正数（如 50）= 固定 50 个物品<br>• 负数（如 -50）= 随机 1 到 50 个物品<br>注意：单个货箱可覆盖此设置 |
| `AirdropPlaneClassName` | `""` | 空投飞机类名<br>留空使用默认飞机 |
| `DropZoneProximityDistance` | `1500.0` | 投放区域接近距离（米）|
| `ExplodeAirVehiclesOnCollision` | `0` | 飞机碰撞是否爆炸<br>• `0` = 不爆炸<br>• `1` = 碰撞爆炸 |
| **货箱配置数组 (Containers)** | | |
| `Containers` | `[数组]` | 定义了不同类型的空投货箱、战利品和生成的敌对实体。每个货箱对象包含 Container、FallSpeed、Usage、Weight、Infected、Loot、ItemCount、InfectedCount、SpawnInfectedForPlayerCalledDrops 等配置项。具体配置见下方 JSON 示例 |

---

## Containers 配置示例

```json
"Containers": [
    {
        "Container": "ExpansionAirdropContainer",          // 货箱类名
        "FallSpeed": 4.5,                                 // 下落速度（米/秒）
        "Usage": 0,                                       // 0=任务+玩家 1=仅任务 2=仅玩家
        "Weight": 5.0,                                    // 生成权重
        "Infected": [                                     // 敌对实体数组
            "ZmbM_HermitSkinny_Beige",
            "ZmbM_HermitSkinny_Black"
            // ... 更多僵尸类名
        ],
        "Loot": [                                         // 战利品数组
            {
                "Name": "FirstAidKit",                    // 物品类名
                "Attachments": ["BandageDressing"],       // 附件数组
                "Chance": 0.38,                           // 生成概率 (0.0-1.0)
                "QuantityPercent": -1,                    // 数量百分比 (-1=默认100%)
                "Max": -1,                                // 最大生成次数 (-1=无限制)
                "Variants": [                             // 变体数组
                    {
                        "Name": "FirstAidKit",
                        "Attachments": ["BandageDressing", "SalineBagIV"],
                        "Chance": 0.13
                    }
                ]
            }
            // ... 更多战利品配置
        ],
        "ItemCount": -1,                                  // 物品数量 (-1=使用全局设置)
        "InfectedCount": 10,                              // 敌对实体数量
        "SpawnInfectedForPlayerCalledDrops": 1           // 玩家呼叫是否生成敌对实体
    }
    // ... 更多货箱配置
]
```

### 可用的货箱皮肤类名

```
ExpansionAirdropContainer                      // 默认
ExpansionAirdropContainer_Grey                 // 灰色
ExpansionAirdropContainer_Blue                 // 蓝色
ExpansionAirdropContainer_Olive                // 橄榄绿
ExpansionAirdropContainer_Medical              // 医疗
ExpansionAirdropContainer_Military             // 军事
ExpansionAirdropContainer_Military_GreenCamo   // 军事-绿色迷彩
ExpansionAirdropContainer_Military_MarineCamo  // 军事-海军陆战队迷彩
ExpansionAirdropContainer_Military_OliveCamo   // 军事-橄榄迷彩
ExpansionAirdropContainer_Military_OliveCamo2  // 军事-橄榄迷彩2
ExpansionAirdropContainer_Military_WinterCamo  // 军事-冬季迷彩
ExpansionAirdropContainer_Basebuilding         // 基地建设
```

---

### 注意事项

- 确保最后一个配置对象的 `}` 后面没有逗号 `,`
- `ItemCount` 正数=固定数量，负数=随机数量（1到绝对值），-1=使用全局设置
- `Infected` 数组可包含僵尸、动物类名，或使用 DayZ-Expansion-AI 的格式：`"eAI_SurvivorM_Mirek|faction:Mercenaries,loadout:BanditLoadout"`
- 完整的配置示例请参考：[官方示例文件](https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/tree/master/Profile/Settings/AirdropSettings.json)

---

### 完整配置示例（简化）

```json
{
    "m_Version": 8,
    "ServerMarkerOnDropLocation": 1,
    "Server3DMarkerOnDropLocation": 1,
    "ShowAirdropTypeOnMarker": 1,
    "HideCargoWhileParachuteIsDeployed": 1,
    "HeightIsRelativeToGroundLevel": 1,
    "Height": 450.0,
    "DropZoneHeight": 450.0,
    "FollowTerrainFraction": 0.5,
    "Speed": 35.0,
    "DropZoneSpeed": 35.0,
    "Radius": 1.0,
    "InfectedSpawnRadius": 50.0,
    "InfectedSpawnInterval": 250,
    "ItemCount": 50,
    "AirdropPlaneClassName": "",
    "DropZoneProximityDistance": 1500.0,
    "ExplodeAirVehiclesOnCollision": 0,
    "Containers": [
        {
            "Container": "ExpansionAirdropContainer",
            "FallSpeed": 4.5,
            "Usage": 0,
            "Weight": 5.0,
            "Infected": [
                "ZmbM_HermitSkinny_Beige"
                // ... 更多僵尸类名
            ],
            "Loot": [
                {
                    "Name": "FirstAidKit",
                    "Attachments": [],
                    "Chance": 0.5,
                    "QuantityPercent": -1,
                    "Max": -1,
                    "Variants": []
                }
                // ... 更多战利品配置
            ],
            "ItemCount": -1,
            "InfectedCount": 10,
            "SpawnInfectedForPlayerCalledDrops": 1
        }
        // ... 更多货箱配置
    ]
}
```
