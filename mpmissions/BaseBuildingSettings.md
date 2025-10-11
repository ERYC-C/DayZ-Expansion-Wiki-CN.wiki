# 基地建设配置文件 (BaseBuildingSettings.json)

**注意**：与大多数其他设置不同，此文件位于 `mpmission\dayzOffline.<地图名>\expansion\settings` 文件夹中，是**地图特定**的配置。

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `5` | 配置文件版本号（不要修改，除非你知道后果）|
| **建造权限** | | |
| `CanBuildAnywhere` | `1` | 是否可以在任何地方建造<br>• `0` = 部署物体和建造原版栅栏/瞭望塔遵循原版限制<br>• `1` = 可以在任何地方部署和建造，无原版限制 |
| `AllowBuildingWithoutATerritory` | `1` | 是否允许在领地外建造<br>• `0` = 强制在领地内建造/部署（可设置白名单物品例外）<br>• `1` = 不限制，可在领地外建造/部署 |
| `DeployableOutsideATerritory` | `[数组]` | 领地外可部署物品列表<br>仅在 AllowBuildingWithoutATerritory = 0 时生效<br>列出允许在领地外部署的物品类名（如篝火、陷阱等）|
| `DeployableInsideAEnemyTerritory` | `[数组]` | 敌对领地内可部署物品列表<br>用于突袭目的，建议只允许突袭设备或陷阱<br>例如：炸药包、地雷、陷阱等 |
| **制作权限** | | |
| `CanCraftVanillaBasebuilding` | `0` | 是否可以制作原版基地建设<br>• `0` = 玩家无法制作栅栏和瞭望塔套件<br>• `1` = 玩家可以制作栅栏和瞭望塔套件 |
| `CanCraftExpansionBasebuilding` | `1` | 是否可以制作 Expansion 基地建设<br>• `0` = 玩家无法制作所有 Expansion 套件（墙、地板、斜坡、楼梯）<br>• `1` = 玩家可以制作所有 Expansion 套件 |
| **拆除设置** | | |
| `DestroyFlagOnDismantle` | `1` | 拆除旗杆是否摧毁旗帜<br>• `0` = 拆除旗杆后可取回套件<br>• `1` = 拆除后不会取回旗帜套件 |
| `DismantleOutsideTerritory` | `0` | 领地外拆除权限<br>• `0` = 无法在自己领地外拆除任何东西<br>• `1` = 可以拆除任何东西，除非在别人的领地内 |
| `DismantleInsideTerritory` | `0` | 他人领地内拆除权限<br>• `0` = 无法在不属于自己的领地内拆除任何东西<br>• `1` = 可以在任何人的领地内拆除 |
| `DismantleAnywhere` | `0` | 拆除位置限制<br>• `0` = 需要在物体的软边（内侧）才能拆除<br>• `1` = 可从任何位置拆除<br>注意：在别人的领地内仍无法拆除 |
| `DismantleFlagMode` | `1` | 旗杆拆除模式<br>• `-1` = 只有领地成员可以徒手拆除<br>• `0` = 任何人都可以徒手拆除<br>• `1` = 任何人都可以拆除，但只能使用特定工具 |
| **密码锁设置** | | |
| `CodeLockLength` | `4` | 密码锁长度<br>密码可以设置的位数<br>例如：设为 6 则只允许 6 位密码 |
| `DoDamageWhenEnterWrongCodeLock` | `1` | 输错密码是否受伤<br>• `0` = 输错密码不受伤<br>• `1` = 输错密码会受到伤害 |
| `DamageWhenEnterWrongCodeLock` | `10.0` | 输错密码受到的伤害值<br>• `0` = 无伤害<br>• `100` = 直接击杀玩家 |
| `RememberCode` | `1` | 是否记住密码<br>• `0` = 不记住<br>• `1` = 记住已输入过的正确密码<br>⚠️ **原wiki没有详细说明** |
| `CodelockAttachMode` | `1` | 密码锁安装模式<br>• `0` = 仅 Expansion 基地建筑<br>• `1` = Expansion 基地建筑 + 栅栏<br>• `2` = Expansion 基地建筑 + 栅栏 + 帐篷<br>• `3` = Expansion 基地建筑 + 帐篷 |
| **领地旗帜设置** | | |
| `CanCraftTerritoryFlagKit` | `1` | 是否可以制作领地旗帜套件<br>• `0` = 无法制作领地旗帜<br>• `1` = 可以制作领地旗帜（3 木棍 + 1 绳子）|
| `SimpleTerritory` | `1` | 简易领地模式<br>• `0` = 玩家需要像原版一样建造旗杆<br>• `1` = 旗杆部署后自动建造完成 |
| `AutomaticFlagOnCreation` | `1` | 创建时自动添加旗帜<br>• `0` = 玩家需要手动添加旗帜<br>• `1` = 旗帜自动添加到旗杆上 |
| `GetTerritoryFlagKitAfterBuild` | `0` | 建造后取回旗帜套件<br>• `0` = 建造领地旗后不会取回套件<br>• `1` = 建造第一阶段后可取回套件 |
| `FlagMenuMode` | `1` | 旗帜菜单模式<br>• `0` = 玩家无法创建领地<br>• `1` = 玩家可以创建领地保护基地 |
| **建造区域设置** | | |
| `BuildZoneRequiredCustomMessage` | `""` | 非建造区提示消息<br>当玩家尝试在非建造区建造时显示的自定义消息 |
| `Zones` | `[数组]` | 建造区域数组<br>定义禁止建造或仅允许建造的区域<br>具体配置见下方 JSON 示例 |
| `ZonesAreNoBuildZones` | `1` | 区域是否为禁建区<br>• `0` = 区域为建造区（玩家只能在配置的区域内建造）<br>• `1` = 区域为禁建区（玩家不能在配置的区域内建造）|
| **虚拟存储** | | |
| `EnableVirtualStorage` | `0` | 是否启用虚拟存储<br>• `0` = 禁用<br>• `1` = 启用虚拟存储系统<br>⚠️ **原wiki没有详细说明** |
| `VirtualStorageExcludedContainers` | `["ExpansionAirdropContainerBase"]` | 虚拟存储排除容器列表<br>不使用虚拟存储的容器类名<br>⚠️ **原wiki没有详细说明** |
| **物品访问设置** | | |
| `PreventItemAccessThroughObstructingItems` | `1` | 是否防止通过遮挡物访问物品<br>• `0` = 允许<br>• `1` = 防止通过遮挡物访问物品<br>⚠️ **原wiki没有详细说明** |

---

## Zones 配置示例（建造区域）

```json
"Zones": [
    {
        "Name": "Krasnostav Trader Camp",     // 区域名称
        "Center": [11882.0, 143.0, 12466.0],  // 区域中心坐标 [X, Y, Z]
        "Radius": 1000.0,                     // 区域半径（米）
        "Items": [                            // 物品列表
            "Fireplace",                      // 白名单/黑名单物品
            "LandMineTrap",
            "ExplosivesBase"
            // ... 更多物品类名
        ],
        "IsWhitelist": 1,                     // 是否为白名单模式
                                              // 1=白名单（仅这些物品可部署）
                                              // 0=黑名单（这些物品不可部署）
        "CustomMessage": ""                   // 自定义提示消息
    },
    {
        "Name": "Green Mountain Trader Camp",
        "Center": [3728.27, 403.0, 6003.60],
        "Radius": 1000.0,
        "Items": [],                          // 空列表=所有物品
        "IsWhitelist": 1,
        "CustomMessage": ""
    }
]
```

**Zones 说明**：
- 如果 `ZonesAreNoBuildZones = 1`：Zones 定义的是**禁建区**
- 如果 `ZonesAreNoBuildZones = 0`：Zones 定义的是**建造区**（玩家只能在这些区域建造）
- `IsWhitelist = 1`：Items 列表是白名单（只有这些物品可部署）
- `IsWhitelist = 0`：Items 列表是黑名单（这些物品不可部署）
- `Items = []`：空列表表示所有物品

---

### 完整配置示例（简化）

```json
{
    "m_Version": 5,
    "CanBuildAnywhere": 1,
    "AllowBuildingWithoutATerritory": 1,
    "DeployableOutsideATerritory": [
        "ExpansionSatchel",
        "Fireplace",
        "TerritoryFlagKit"
        // ... 更多物品
    ],
    "DeployableInsideAEnemyTerritory": [
        "ExpansionSatchel",
        "LandMineTrap",
        "BearTrap"
        // ... 更多突袭物品
    ],
    "CanCraftVanillaBasebuilding": 0,
    "CanCraftExpansionBasebuilding": 1,
    "DestroyFlagOnDismantle": 1,
    "DismantleOutsideTerritory": 0,
    "DismantleInsideTerritory": 0,
    "DismantleAnywhere": 0,
    "CodelockActionsAnywhere": 0,
    "CodeLockLength": 4,
    "DoDamageWhenEnterWrongCodeLock": 1,
    "DamageWhenEnterWrongCodeLock": 10.0,
    "RememberCode": 1,
    "CanCraftTerritoryFlagKit": 1,
    "SimpleTerritory": 1,
    "AutomaticFlagOnCreation": 1,
    "GetTerritoryFlagKitAfterBuild": 0,
    "BuildZoneRequiredCustomMessage": "",
    "Zones": [ /* ... */ ],
    "ZonesAreNoBuildZones": 1,
    "CodelockAttachMode": 1,
    "DismantleFlagMode": 1,
    "FlagMenuMode": 1,
    "PreventItemAccessThroughObstructingItems": 1,
    "EnableVirtualStorage": 0,
    "VirtualStorageExcludedContainers": ["ExpansionAirdropContainerBase"]
}
```

---

### 使用建议

1. **PvP 服务器**：
   - 禁用 `CanBuildAnywhere` 增加建造难度
   - 启用 `DoDamageWhenEnterWrongCodeLock` 惩罚密码破解
   - 配置 Zones 保护交易区域

2. **PvE 服务器**：
   - 启用 `CanBuildAnywhere` 和 `AllowBuildingWithoutATerritory` 方便建造
   - 启用 `SimpleTerritory` 和 `AutomaticFlagOnCreation` 简化领地创建

3. **安全建议**：
   - 在交易区、安全区周围设置禁建区
   - 合理设置 `CodeLockLength`（4-6位）平衡安全与便利

---

**参考资料**：更多基地建设信息请查看 [基地建设指南](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/Basebuilding-Guide)

