# AI 巡逻配置文件 (AIPatrolSettings.json)

**注意**：此文件位于 `mpmissions\dayzOffline.<地图名>\expansion\settings\` 文件夹中，是**地图特定**的配置。

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `26` | 配置文件版本号（不要修改，除非你知道后果）|
| `Enabled` | `1` | 是否启用此巡逻配置<br>• `0` = 禁用<br>• `1` = 启用 |
| **生成与消失** | | |
| `DespawnTime` | `600.0` | 消失时间（秒）<br>如果没有玩家在 DespawnRadius 范围内，巡逻队多久后消失<br>• `-1` = 使用 AISettings.json 中的值<br>默认：600 秒 = 10 分钟 |
| `RespawnTime` | `-1.0` | 重生时间（秒）<br>如果没有玩家在 MinDistRadius 范围内，巡逻队多久后可以重生<br>• `-1` = 使用 AISettings.json 中的值 |
| `MinDistRadius` | `400.0` | 最小生成距离（米）<br>距离玩家至少多远才能生成。如果玩家距离小于此值，巡逻队不会生成<br>• `-1` = 使用 AISettings.json 中的值 |
| `MaxDistRadius` | `1000.0` | 最大生成距离（米）<br>距离玩家最远多远才能生成。如果玩家距离大于此值，巡逻队不会生成<br>• `-1` = 使用 AISettings.json 中的值 |
| `DespawnRadius` | `1100.0` | 消失半径（米）<br>距离玩家多远会消失。如果玩家距离小于此值，巡逻队不会消失<br>• `-1` = 使用 AISettings.json 中的值 |
| **AI 能力** | | |
| `FormationScale` | `-1.0` | 队形缩放比例<br>• `-1` = 使用 AISettings.json 中的值 |
| `AccuracyMin` | `-1.0` | AI 最低精度（0.0-1.0）<br>• `-1` = 使用 AISettings.json 中的值 |
| `AccuracyMax` | `-1.0` | AI 最高精度（0.0-1.0）<br>• `-1` = 使用 AISettings.json 中的值 |
| `ThreatDistanceLimit` | `-1.0` | 威胁距离限制（米）<br>目标开始被视为潜在威胁的距离<br>• `-1` = 使用 AISettings.json 中的值 |
| `NoiseInvestigationDistanceLimit` | `-1.0` | 噪音调查距离限制（米）<br>AI 调查噪音的最大距离<br>• `-1` = 使用 AISettings.json 中的值 |
| `DamageMultiplier` | `-1.0` | 伤害倍率（0.1-2.0）<br>AI 造成的基础伤害乘以此值<br>• `-1` = 使用 AISettings.json 中的值 |
| `DamageReceivedMultiplier` | `-1.0` | 受伤倍率（0.1-2.0）<br>AI 受到的基础伤害乘以此值<br>• `-1` = 使用 AISettings.json 中的值 |
| **负载均衡** | | |
| `LoadBalancingCategories` | `{对象}` | 负载均衡分类<br>根据在线玩家数量动态调整巡逻队数量<br>具体配置见下方 JSON 示例 |
| **巡逻配置** | | |
| `Patrols` | `[数组]` | 巡逻队数组<br>定义 AI 巡逻队的配置（路径点、装备、行为等）<br>_（配置文件包含大量巡逻队定义，此处省略）_<br>详细配置请参考：[如何创建 AI 巡逻](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-How-to-create-AI-Patrols) |

---

## LoadBalancingCategories 配置示例（负载均衡）

```json
"LoadBalancingCategories": {
    "Global": [                              // 全局负载均衡分类
        {
            "MinPlayers": 0,                 // 最少玩家数
            "MaxPlayers": 10,                // 最多玩家数
            "MaxPatrols": 10                 // 此玩家数范围内的最大巡逻队数量
        },
        {
            "MinPlayers": 11,
            "MaxPlayers": 20,
            "MaxPatrols": 8
        },
        {
            "MinPlayers": 21,
            "MaxPlayers": 30,
            "MaxPatrols": 6
        },
        {
            "MinPlayers": 31,
            "MaxPlayers": 40,
            "MaxPatrols": 4
        },
        {
            "MinPlayers": 41,
            "MaxPlayers": 50,
            "MaxPatrols": 2
        },
        {
            "MinPlayers": 51,
            "MaxPlayers": 255,
            "MaxPatrols": 0                  // 51+玩家时禁用所有巡逻队
        }
    ],
    "Example": [                             // 可自定义的分类名称
        // 可以为不同巡逻队组创建不同的负载均衡规则
    ]
}
```

**说明**：
- 根据在线玩家数量动态调整巡逻队数量
- 玩家越多，巡逻队越少（减轻服务器负担）
- 可以创建多个分类（Global、Example等）为不同类型的巡逻队设置不同规则

---

## Patrols 配置结构说明

每个巡逻队配置包含（但不限于）以下字段：

```json
{
    "Enabled": 1,                           // 是否启用此巡逻队
    "Name": "Patrol_Name",                  // 巡逻队名称
    "Faction": "West",                      // 派系
    "Formation": "COLUMN",                  // 队形
    "FormationLooseness": 2.0,              // 队形松散度
    "Loadouts": ["BanditLoadout"],          // 装备加载列表
    "NumberOfAI": 4,                        // AI 数量
    "Behaviour": "HALT",                    // 行为模式
    "Speed": "WALK",                        // 移动速度
    "UnderThreatSpeed": "SPRINT",           // 受威胁时速度
    "CanBeLooted": 1,                       // 是否可搜刮
    "UnlimitedReload": 0,                   // 是否无限弹药
    "Waypoints": [                          // 路径点数组
        {
            "Position": [X, Y, Z],
            "Type": "CAMP"                  // 路径点类型
        }
    ],
    "WaypointBehavior": "ALTERNATE",        // 路径点行为
    "RespawnType": "WAYPOINT",              // 重生类型
    "PersistAtWaypoint": 0                  // 是否在路径点持久化
    // ... 更多配置项
}
```

**重要字段**：
- `WaypointBehavior`：`ALTERNATE`（交替）、`LOOP`（循环）、`ROAMING`（游荡）等
- `Behaviour`：`HALT`（停止）、`PATROL`（巡逻）、`GUARD`（警戒）等
- `Faction`：`West`、`East`、`Mercenaries` 等派系
- `Formation`：`COLUMN`、`WALL`、`FILE` 等队形

---

## ExcludedRoamingBuildings 示例

```json
"ExcludedRoamingBuildings": [
    "Land_Mil_Airfield_HQ",
    "Land_Mil_Barracks",
    "Land_City_Hospital"
    // ... AI 不会选择这些建筑作为游荡目的地
]
```

---

## NoGoAreas 配置示例（禁行区域）

```json
"NoGoAreas": [
    {
        "Name": "Trader Safe Zone",          // 区域名称
        "Position": [558.0, 0.0, 4558.0],    // 中心坐标 [X, Y, Z]
        "Radius": 300.0,                     // 半径（米）
        "Height": 130.0                      // 高度（米）
    }
]
```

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
        // ... 大量自动生成或手动配置的位置
    ],
    "ExcludedRoamingBuildings": [
        "Land_Mil_Airfield_HQ"
    ],
    "NoGoAreas": []
}
```

---

### 使用建议

1. **自动生成**：首次运行会自动填充游荡位置
2. **自定义位置**：添加自定义游荡位置（如军事基地、热门地点）
3. **禁用位置**：将不希望 AI 去的位置设为 `Enabled: 0`
4. **禁行区**：在交易区、安全区设置禁行区域防止 AI 进入

---

**参考资料**：[AI 位置设置](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-AI-Location-Settings)

