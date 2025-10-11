# 地图配置文件 (MapSettings.json)

**注意**：此文件位于 `mpmissions\dayzOffline.<地图名>\expansion\settings\` 文件夹中，是**地图特定**的配置。

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `5` | 配置文件版本号（不要修改，除非你知道后果）|
| **地图系统开关** | | |
| `EnableMap` | `1` | 是否启用 Expansion 地图<br>• `0` = 使用原版地图 UI（白色地图）<br>• `1` = 使用 Expansion 地图 UI（彩色地图）|
| `UseMapOnMapItem` | `1` | 地图物品是否使用 Expansion 地图<br>• `0` = 使用地图物品"打开地图"操作时使用原版地图 UI<br>• `1` = 使用 Expansion 地图 UI |
| **玩家位置显示** | | |
| `ShowPlayerPosition` | `1` | 是否显示玩家位置<br>• `0` = 玩家在地图上没有位置标记<br>• `1` = 在地图上显示玩家的精确位置（"你在这里"标记）<br>• `2` = 仅当玩家拥有指南针时显示位置标记 |
| `ShowMapStats` | `1` | 是否显示地图统计信息<br>• `0` = 玩家无法知道标记的 XYZ 位置<br>• `1` = 玩家可通过标记列表或鼠标悬停时按住 SHIFT 查看标记的 XYZ 坐标 |
| **标记创建要求** | | |
| `NeedPenItemForCreateMarker` | `0` | 创建标记是否需要笔<br>• `0` = 不需要笔<br>• `1` = 玩家需要在物品栏中有笔才能创建标记 |
| `NeedGPSItemForCreateMarker` | `0` | 创建标记是否需要 GPS<br>• `0` = 不需要 GPS<br>• `1` = 玩家需要在物品栏中有 GPS 才能创建标记 |
| **标记功能** | | |
| `CanCreateMarker` | `1` | 是否允许创建标记<br>• `0` = 玩家无法创建任何标记<br>• `1` = 允许玩家在地图上创建标记 |
| `CanCreate3DMarker` | `1` | 是否允许创建 3D 标记（需要 CanCreateMarker = 1）<br>• `0` = 玩家无法创建 3D 标记<br>• `1` = 允许玩家创建 3D 标记 |
| `ShowDistanceOnPersonalMarkers` | `1` | 个人标记是否显示距离<br>• `0` = 个人标记不显示距离<br>• `1` = 在每个个人 3D 标记下显示距离 |
| **地图打开方式** | | |
| `CanOpenMapWithKeyBinding` | `1` | 是否可以用快捷键打开地图<br>• `0` = 玩家必须打开实体地图物品才能看地图<br>• `1` = 玩家可以用快捷键打开地图（而不是与实体地图交互）|
| `NeedGPSItemForKeyBinding` | `1` | 快捷键是否需要 GPS 物品<br>• `0` = 不需要 GPS 物品即可打开地图（M键）或 GPS UI（按住N，点击N切换模式）<br>• `1` = 需要实体 GPS 物品 |
| `NeedMapItemForKeyBinding` | `0` | 快捷键是否需要地图物品<br>• `0` = 不需要地图物品即可打开地图（M键）<br>• `1` = 需要实体地图物品 |
| **服务器标记** | | |
| `EnableServerMarkers` | `1` | 是否启用服务器标记<br>• `0` = 所有服务器标记禁用且在地图上不可见<br>• `1` = 启用并显示服务器标记 |
| `ShowNameOnServerMarkers` | `1` | 服务器标记是否显示名称<br>• `0` = 不显示名称<br>• `1` = 显示配置的名称 |
| `ShowDistanceOnServerMarkers` | `1` | 服务器标记是否显示距离<br>• `0` = 不显示距离<br>• `1` = 在服务器标记下显示距离 |
| `ServerMarkers` | `[数组]` | 服务器标记数组<br>定义在地图上显示的固定标记（如交易区、景点等）<br>具体配置见下方 JSON 示例<br>详细教程：[配置地图标记](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/How-to-configure-the-Expansion-Map-Markers) |
| **HUD 罗盘** | | |
| `EnableHUDCompass` | `1` | 是否启用 HUD 罗盘<br>• `0` = 禁用 HUD 罗盘<br>• `1` = 玩家屏幕顶部显示 HUD 罗盘 |
| `NeedCompassItemForHUDCompass` | `1` | HUD 罗盘是否需要指南针物品<br>• `0` = 不需要指南针物品<br>• `1` = 玩家需要在物品栏中有指南针才能看到 HUD 罗盘 |
| `NeedGPSItemForHUDCompass` | `1` | HUD 罗盘是否需要 GPS 物品<br>• `0` = 不需要 GPS 物品<br>• `1` = 玩家需要在物品栏中有 GPS 才能看到 HUD 罗盘 |
| `CompassColor` | `-1` | 罗盘颜色（ARGB 整数值）<br>• `-1` = 使用默认颜色 |
| `CompassBadgesColor` | `-1946157056` | 罗盘徽章颜色（ARGB 整数值）|
| **其他地图功能** | | |
| `CreateDeathMarker` | `1` | 是否创建死亡标记<br>• `0` = 不创建<br>• `1` = 玩家死亡时在死亡位置创建地图标记 |
| `PlayerLocationNotifier` | `1` | 是否显示位置通知器<br>• `0` = 不显示位置和时间通知<br>• `1` = 显示 DayZ Mod 风格的通知，显示城镇名称、时间和日期 |
| **HUD GPS** | | |
| `EnableHUDGPS` | `1` | 是否启用 HUD GPS<br>• `0` = 玩家只能用M键打开地图<br>• `1` = 玩家可按住N启用 GPS HUD，点击N切换模式，也可用M键打开地图 |

---

## ServerMarkers 配置示例（服务器标记）

```json
"ServerMarkers": [
    {
        "m_UID": "ServerMarker_Trader_Krasno",              // 标记唯一ID
        "m_Visibility": 6,                                  // 可见性（待确认具体值含义）
        "m_Is3D": 1,                                        // 是否为3D标记
        "m_Text": "Traders - Krasnostav Airstrip",          // 标记文本
        "m_IconName": "Trader",                             // 图标名称
        "m_Color": -13710223,                               // 图标颜色（ARGB整数）
        "m_Position": [11882.0, 143.0, 12466.0],           // 坐标 [X, Y, Z]
        "m_Locked": 0,                                      // 是否锁定
        "m_Persist": 1                                      // 是否持久化
    },
    {
        "m_UID": "ServerMarker_Boats_Kamenka",
        "m_Visibility": 6,
        "m_Is3D": 1,
        "m_Text": "Boats - Kamenka",
        "m_IconName": "Boat",
        "m_Color": -13710223,
        "m_Position": [1756.0, 4.0, 2027.0],
        "m_Locked": 0,
        "m_Persist": 1
    }
]
```

**常用图标名称**：
- `Trader` - 商人
- `Boat` - 船只
- `Helicopter` - 直升机
- `Car` - 汽车
- `Flag` - 旗帜
- 更多图标请参考：[默认图标名称列表](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-List-of-default-icon-names)

---

### 完整配置示例（简化）

```json
{
    "m_Version": 5,
    "EnableMap": 1,
    "UseMapOnMapItem": 1,
    "ShowPlayerPosition": 1,
    "ShowMapStats": 1,
    "NeedPenItemForCreateMarker": 0,
    "NeedGPSItemForCreateMarker": 0,
    "CanCreateMarker": 1,
    "CanCreate3DMarker": 1,
    "CanOpenMapWithKeyBinding": 1,
    "ShowDistanceOnPersonalMarkers": 1,
    "EnableHUDGPS": 1,
    "NeedGPSItemForKeyBinding": 1,
    "NeedMapItemForKeyBinding": 0,
    "EnableServerMarkers": 1,
    "ShowNameOnServerMarkers": 1,
    "ShowDistanceOnServerMarkers": 1,
    "ServerMarkers": [ /* ... */ ],
    "EnableHUDCompass": 1,
    "NeedCompassItemForHUDCompass": 1,
    "NeedGPSItemForHUDCompass": 1,
    "CompassColor": -1,
    "CreateDeathMarker": 1,
    "PlayerLocationNotifier": 1,
    "CompassBadgesColor": -1946157056
}
```

---

### 使用建议

1. **真实模式**：
   - 启用物品要求（`NeedGPSItemForKeyBinding`, `NeedMapItemForKeyBinding`）
   - 禁用玩家位置显示或设为需要指南针（`ShowPlayerPosition = 2`）

2. **休闲模式**：
   - 禁用所有物品要求
   - 启用所有 HUD 功能

3. **服务器标记**：
   - 标记交易区、活动点、重要地点
   - 使用合适的图标和颜色

---

**参考资料**：
- [官方示例文件](https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/dayzoffline.example/expansion/settings/MapSettings.json)
- [如何配置地图标记](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/How-to-configure-the-Expansion-Map-Markers)

