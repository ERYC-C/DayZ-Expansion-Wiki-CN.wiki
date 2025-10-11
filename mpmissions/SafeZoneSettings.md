# 安全区配置文件 (SafeZoneSettings.json)

**注意**：此文件位于 `mpmissions\dayzOffline.<地图名>\expansion\settings\` 文件夹中，是**地图特定**的配置。

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `11` | 配置文件版本号（不要修改，除非你知道后果）|
| `Enabled` | `1` | 是否启用安全区<br>• `0` = 禁用安全区<br>• `1` = 启用安全区（仍需配置区域）|
| **性能设置** | | |
| `FrameRateCheckSafeZoneInMs` | `0` | 安全区检查频率（毫秒）<br>检查玩家、僵尸和载具的间隔时间<br>• `0` = 每帧检查（最佳响应速度，推荐）<br>粒度为 25 毫秒 |
| `ActorsPerTick` | `5` | 每次检查的参与者数量<br>每个间隔检查多少个安全区参与者（玩家、僵尸和载具总和）|
| **载具保护** | | |
| `DisablePlayerCollision` | `0` | 是否禁用玩家碰撞<br>• `0` = 正常碰撞<br>• `1` = 禁用玩家之间的碰撞<br>⚠️ **原wiki没有详细说明** |
| `DisableVehicleDamageInSafeZone` | `1` | 安全区内载具是否无敌<br>• `0` = 载具在安全区内仍会受到伤害<br>• `1` = 载具在安全区内无法被损坏 |
| **物品清理系统** | | |
| `EnableForceSZCleanup` | `1` | 是否强制清理安全区内的物品<br>• `0` = 掉落到地面的物品不会自动移除<br>• `1` = 安全区内掉落的物品会被移除 |
| `ItemLifetimeInSafeZone` | `900.0` | 安全区内物品生命周期（秒）<br>掉落在安全区的物品将使用此生命周期代替默认值<br>默认：900 秒 = 15 分钟 |
| `EnableForceSZCleanupVehicles` | `0` | 是否强制清理安全区内的载具<br>• `0` = 载具不会从安全区移除<br>• `1` = 载具生命周期到期后会被删除 |
| `VehicleLifetimeInSafeZone` | `3600.0` | 安全区内载具生命周期（秒）<br>载具在安全区内停留多久会被移除<br>默认：3600 秒 = 1 小时 |
| `ForceSZCleanup_ExcludedItems` | `[]` | 清理排除物品列表<br>不受安全区清理系统影响的物品类名数组 |
| **安全区域配置** | | |
| `CircleZones` | `[数组]` | 圆形安全区数组<br>定义圆形安全区的中心和半径<br>具体配置见下方 JSON 示例 |
| `CylinderZones` | `[数组]` | 圆柱形安全区数组<br>定义圆柱形安全区的中心、半径和高度<br>具体配置见下方 JSON 示例 |
| `PolygonZones` | `[数组]` | 多边形安全区数组<br>定义多边形安全区的顶点坐标<br>具体配置见下方 JSON 示例 |

---

## CircleZones 配置示例（圆形安全区）

```json
"CircleZones": [
    {
        "Center": [3728.27, 403.0, 6003.60],  // 中心坐标 [X, Y, Z]
        "Radius": 500.0                       // 半径（米）
    },
    {
        "Center": [1143.14, 6.9, 2423.27],
        "Radius": 700.0
    }
]
```

---

## CylinderZones 配置示例（圆柱形安全区）

```json
"CylinderZones": [
    {
        "Center": [3728.27, 403.0, 6003.60],  // 中心坐标 [X, Y, Z]
        "Radius": 500.0,                      // 半径（米）
        "Height": 120.0                       // 高度（米）
    }
]
```

**说明**：圆柱形安全区有垂直高度限制，适合多层建筑或高度受限的区域。

---

## PolygonZones 配置示例（多边形安全区）

```json
"PolygonZones": [
    {
        "Positions": [                         // 多边形顶点坐标数组
            [12288.90, 142.40, 12804.40],     // 顶点 1 [X, Y, Z]
            [12068.40, 139.80, 12923.40],     // 顶点 2
            [11680.60, 141.10, 12650.60],     // 顶点 3
            [11805.30, 146.30, 12258.90],     // 顶点 4
            [12327.70, 140.0, 12453.80]       // 顶点 5
        ]
    }
]
```

**说明**：多边形安全区适合不规则形状的区域（如交易区、城镇等）。

---

### 完整配置示例（简化）

```json
{
    "m_Version": 11,
    "Enabled": 1,
    "FrameRateCheckSafeZoneInMs": 0,
    "CircleZones": [ /* ... */ ],
    "PolygonZones": [ /* ... */ ],
    "CylinderZones": [],
    "ActorsPerTick": 5,
    "DisablePlayerCollision": 0,
    "DisableVehicleDamageInSafeZone": 1,
    "EnableForceSZCleanup": 1,
    "ItemLifetimeInSafeZone": 900.0,
    "EnableForceSZCleanupVehicles": 0,
    "VehicleLifetimeInSafeZone": 3600.0,
    "ForceSZCleanup_ExcludedItems": []
}
```

---

### 使用建议

1. **安全区类型**：
   - **CircleZones**：简单圆形区域（交易点、聚集地）
   - **CylinderZones**：有高度限制的圆形区域（防止飞机飞越）
   - **PolygonZones**：复杂形状区域（城镇、大型交易区）

2. **清理设置**：
   - 启用物品清理保持安全区整洁
   - 设置合理的生命周期（15-30分钟）
   - 添加重要物品到排除列表

3. **性能优化**：
   - `FrameRateCheckSafeZoneInMs = 0` 提供最佳响应
   - 调整 `ActorsPerTick` 平衡性能和响应速度

---

**参考资料**：
- [官方示例文件](https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/dayzoffline.example/expansion/settings/SafeZoneSettings.json)
- [如何配置安全区](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/How-to-configure-the-Expansion-Safezone)

