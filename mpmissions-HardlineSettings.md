# Hardline 配置文件 (HardlineSettings.json)

**注意**：此文件位于 `mpmissions\dayzOffline.<地图名>\expansion\settings\` 文件夹中，是**地图特定**的配置。

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `11` | 配置文件版本号（不要修改，除非你知道后果）|
| **物品稀有度声望要求** | | |
| `PoorItemRequirement` | `0` | 购买/出售"普通"稀有度物品所需的声望点数 |
| `CommonItemRequirement` | `0` | 购买/出售"常见"稀有度物品所需的声望点数 |
| `UncommonItemRequirement` | `1000` | 购买/出售"罕见"稀有度物品所需的声望点数 |
| `RareItemRequirement` | `2000` | 购买/出售"稀有"稀有度物品所需的声望点数 |
| `EpicItemRequirement` | `3000` | 购买/出售"史诗"稀有度物品所需的声望点数 |
| `LegendaryItemRequirement` | `4000` | 购买/出售"传说"稀有度物品所需的声望点数 |
| `MythicItemRequirement` | `5000` | 购买/出售"神话"稀有度物品所需的声望点数 |
| `ExoticItemRequirement` | `10000` | 购买/出售"异域"稀有度物品所需的声望点数 |
| **声望系统开关** | | |
| `ShowHardlineHUD` | `1` | 是否在主 HUD 显示 Hardline 声望点数指示器<br>• `0` = 不显示<br>• `1` = 显示 |
| `UseReputation` | `1` | 是否使用声望系统<br>• `0` = 禁用<br>• `1` = 启用声望系统（玩家通过消灭实体等行为获得声望点数）|
| `UseFactionReputation` | `0` | 是否使用派系声望系统<br>• `0` = 禁用<br>• `1` = 启用派系声望（玩家可为各个派系单独积累声望点数）|
| `EnableFactionPersistence` | `0` | 是否启用派系持久化<br>• `0` = 禁用<br>• `1` = 启用（玩家可以加入派系，并在服务器重启后保持派系身份）|
| **物品稀有度系统** | | |
| `EnableItemRarity` | `1` | 是否启用物品稀有度系统<br>• `0` = 禁用<br>• `1` = 启用（在提示、图标或某些菜单中显示物品稀有度）|
| `UseItemRarityOnInventoryIcons` | `1` | 是否在物品栏图标上显示稀有度颜色<br>• `0` = 禁用<br>• `1` = 启用（物品图标和槽位会根据稀有度着色）<br>注意：玩家可在游戏客户端设置中禁用此功能 |
| `UseItemRarityForMarketPurchase` | `1` | 市场购买是否需要声望<br>• `0` = 无声望要求<br>• `1` = 玩家需要对应稀有度要求的声望点数才能购买物品 |
| `UseItemRarityForMarketSell` | `1` | 市场出售是否需要声望<br>• `0` = 无声望要求<br>• `1` = 玩家需要对应稀有度要求的声望点数才能出售物品 |
| **声望限制** | | |
| `MaxReputation` | `0` | 玩家可达到的最大声望点数<br>• `0` = 无限制 |
| `ReputationLossOnDeath` | `100` | 玩家死亡时损失的声望点数<br>当被敌对玩家或其他实体击杀时损失 |
| `DefaultItemRarity` | `2` | 默认物品稀有度<br>所有未在 ItemRarity 数组中定义的物品使用此稀有度<br>• `2` = Common（常见）|
| `ItemRarityParentSearch` | `0` | 物品稀有度父类搜索<br>⚠️ **原wiki没有详细说明** |
| **实体声望配置** | | |
| `EntityReputation` | `{对象}` | 实体声望映射<br>定义消灭特定实体时增加/减少的声望值<br>可以是基类名或特定类名<br>具体配置见下方 JSON 示例 |
| **物品稀有度配置** | | |
| `ItemRarity` | `{对象}` | 物品稀有度映射<br>定义各物品的稀有度等级<br>需要是有效的物品基类名和稀有度值<br>_（包含 1385+ 个物品配置，此处省略，见下方说明）_|

---

## 物品稀有度等级 (ExpansionHardlineItemRarity)

```
1  = Poor       (普通)
2  = Common     (常见)
3  = Uncommon   (罕见)
4  = Rare       (稀有)
5  = Epic       (史诗)
6  = Legendary  (传说)
7  = Mythic     (神话)
8  = Exotic     (异域)
9  = Quest      (任务)
10 = Collectable (收藏品)
11 = Ingredient  (材料)
```

---

## EntityReputation 配置示例（实体声望）

```json
"EntityReputation": {
    "Animal_GallusGallusDomesticus": 1,    // 鸡 +1 声望
    "Animal_UrsusArctos": 50,              // 熊 +50 声望
    "Animal_UrsusMaritimus": 50,           // 北极熊 +50 声望
    "AnimalBase": 10,                      // 动物基类 +10 声望
    "ZombieBase": 10,                      // 僵尸基类 +10 声望
    "ZmbM_SoldierNormal_Base": 20,         // 士兵僵尸 +20 声望
    "ZmbM_NBC_Yellow": 20,                 // NBC 僵尸（黄） +20 声望
    "ZmbM_NBC_Grey": 20,                   // NBC 僵尸（灰） +20 声望
    "eAIBase": 100,                        // AI 基类 +100 声望
    "PlayerBase": 100                      // 玩家 +100 声望
}
```

**说明**：
- 键名：实体类名（可以是基类或特定类）
- 键值：击杀该实体时获得的声望点数
- 使用基类（如 `ZombieBase`）可以一次性设置所有僵尸的声望值

---

## ItemRarity 配置示例（物品稀有度）

```json
"ItemRarity": {
    "aviatorglasses": 3,           // 飞行员墨镜 = Uncommon（罕见）
    "sparkplug": 4,                // 火花塞 = Rare（稀有）
    "mag_cz550_10rnd": 5,          // CZ550 弹匣 = Epic（史诗）
    "platecarriervest": 5,         // 板甲背心 = Epic（史诗）
    "expansionrpg7": 6,            // RPG-7 = Legendary（传说）
    "expansionsatchel": 6,         // 炸药包 = Legendary（传说）
    "seachest": 6,                 // 海箱 = Legendary（传说）
    "chainmail_leggings": 8,       // 锁子甲护腿 = Exotic（异域）
    "expansionsupplysignal": 8     // 补给信号 = Exotic（异域）
    // ... 配置文件包含 1385+ 个物品稀有度设置
}
```

**说明**：
- 键名：物品类名（小写）
- 键值：稀有度等级（1-11）
- 配置文件包含大量预设的物品稀有度，可根据需要调整

---

### 完整配置示例（简化）

```json
{
    "m_Version": 11,
    "PoorItemRequirement": 0,
    "CommonItemRequirement": 0,
    "UncommonItemRequirement": 1000,
    "RareItemRequirement": 2000,
    "EpicItemRequirement": 3000,
    "LegendaryItemRequirement": 4000,
    "MythicItemRequirement": 5000,
    "ExoticItemRequirement": 10000,
    "ShowHardlineHUD": 1,
    "UseReputation": 1,
    "UseFactionReputation": 0,
    "EnableFactionPersistence": 0,
    "EnableItemRarity": 1,
    "UseItemRarityOnInventoryIcons": 1,
    "UseItemRarityForMarketPurchase": 1,
    "UseItemRarityForMarketSell": 1,
    "MaxReputation": 0,
    "ReputationLossOnDeath": 100,
    "DefaultItemRarity": 2,
    "ItemRarityParentSearch": 0,
    "EntityReputation": { /* ... */ },
    "ItemRarity": { /* 1385+ 个物品配置 */ }
}
```

---

### Hardline 系统工作原理

1. **声望获取**：玩家通过消灭实体（僵尸、动物、AI、玩家）获得声望点数
2. **声望损失**：死亡时损失固定声望点数
3. **物品解锁**：物品根据稀有度需要不同的声望点数才能购买/出售
4. **视觉反馈**：物品图标根据稀有度显示不同颜色

**渐进式解锁示例**：
- 新玩家（0 声望）：只能购买/出售 Poor 和 Common 物品
- 中级玩家（1000 声望）：解锁 Uncommon 物品
- 高级玩家（3000 声望）：解锁 Epic 物品
- 顶级玩家（10000 声望）：解锁 Exotic 物品

---

### 使用建议

1. **平衡性**：根据服务器难度调整声望要求
2. **声望损失**：设置合理的死亡损失防止玩家过快积累
3. **派系系统**：如果使用 AI 模组，启用派系声望和持久化
4. **市场集成**：根据需要启用市场购买/出售的声望要求

---

**参考资料**：
- [Expansion Hardline 系统](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/Expansion-Hardline)
- [物品稀有度枚举](https://github.com/salutesh/DayZ-Expansion-Scripts/blob/release/DayZExpansion/Hardline/Scripts/3_Game/DayZExpansion_Hardline/DayZExpansion_Hardline_Enums.c)

