# AI 位置配置文件 (AILocationSettings.json)

**注意**：此文件位于 `mpmissions\dayzOffline.<地图名>\expansion\settings\` 文件夹中，是**地图特定**的配置。

此文件控制 AI 如何在世界中导航和游荡。

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `1` | 配置文件版本号（不要修改，除非你知道后果）|
| **游荡位置** | | |
| `RoamingLocations` | `[数组]` | 游荡 AI 可用位置列表<br>用于 AIPatrolSettings.json 中设置为 `"WaypointBehavior": "ROAMING"` 的 AI<br>自动从 `CfgWorlds <地图名> Names` 中的位置填充<br>对于没有命名位置的地图，服务器加载后 10 秒会自动生成随机位置列表<br>具体配置见下方 JSON 示例 |
| **排除建筑** | | |
| `ExcludedRoamingBuildings` | `[数组]` | 排除的游荡建筑列表<br>游荡 AI 不应选择为目的地的建筑类名或部分类名（从字符串开头比较）<br>**强烈建议**保留默认值，只添加额外的建筑<br>注意：AI 仍可能去那里搜刮物资 |
| **禁行区域** | | |
| `NoGoAreas` | `[数组]` | AI 应避开的区域列表<br>谨慎使用，会影响寻路效率<br>具体配置见下方 JSON 示例 |

---

## RoamingLocations 配置示例（游荡位置）

```json
"RoamingLocations": [
    {
        "Name": "Settlement_Capital (Petropavlovsk-Sakhalinsky)",  // 位置名称
        "Position": [4749.0, 0.0, 10695.0],                       // 坐标 [X, Y, Z]
        "Radius": 1000.0,                                         // 半径（米）
        "Type": "Capital",                                        // 位置类型
        "Enabled": 1                                              // 是否启用
                                                                  // 1/true = AI可选择此位置游荡
                                                                  // 0/false = 忽略此位置
    },
    {
        "Name": "Svetloyarsk",
        "Position": [14273.20, 2.40, 13053.30],
        "Radius": 500.0,
        "Type": "Village",
        "Enabled": 1
    }
]
```

**字段说明**：
- `Name`：位置名称（可自定义，用于区分位置）
- `Position`：位置坐标 [X, Y, Z]
- `Radius`：游荡半径（米）
- `Type`：位置类型（从 CfgWorlds 预填充，添加自定义位置时可留空）
- `Enabled`：是否启用此位置作为 AI 游荡目的地

---

## NoGoAreas 配置示例（禁行区域）

```json
"NoGoAreas": [
    {
        "Name": "Hashima Exclusion Zone",    // 区域名称
        "Position": [558.0, 0.0, 4558.0],    // 中心坐标 [X, Y, Z]
        "Radius": 300.0,                     // 半径（米）
        "Height": 130.0                      // 高度（米）
    },
    {
        "Name": "Trader Safe Zone",
        "Position": [11882.0, 143.0, 12466.0],
        "Radius": 500.0,
        "Height": 100.0
    }
]
```

**说明**：
- 定义 AI 应避开的圆柱形区域
- 谨慎使用，会影响寻路性能
- 适合用于保护交易区、安全区等

---

## ExcludedRoamingBuildings 示例

```json
"ExcludedRoamingBuildings": [
    "Land_Mil_Airfield_HQ",
    "Land_Mil_Barracks",
    "Land_City_Hospital"
    // ... AI 不会选择这些建筑作为目的地
]
```

**说明**：
- 可以是完整类名或部分类名
- 从字符串开头匹配
- AI 仍可能去这些建筑搜刮物资

---

### 完整配置示例（简化）

```json
{
    "m_Version": 1,
    "RoamingLocations": [
        {
            "Name": "Berezino",
            "Position": [12915.70, 3.40, 9278.20],
            "Radius": 500.0,
            "Type": "Village",
            "Enabled": 1
        }
        // ... 配置文件包含大量位置（自动生成或手动配置）
    ],
    "ExcludedRoamingBuildings": [
        "Land_Mil_Airfield_HQ"
        // ... 排除的建筑类名
    ],
    "NoGoAreas": []
}
```

---

### 使用建议

1. **自动生成**：首次运行时会自动生成位置列表
2. **自定义位置**：可以添加自定义游荡位置（军事基地、景点等）
3. **禁用位置**：将不希望 AI 去的位置设为 `Enabled: 0`
4. **禁行区**：在安全区、交易区设置禁行区域

---

**参考资料**：[AI 位置设置](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-AI-Location-Settings)

