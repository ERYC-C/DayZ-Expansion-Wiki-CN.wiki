# P2P 市场配置文件 (P2PMarketSettings.json)

**注意**：此文件位于 `mpmissions\dayzOffline.<地图名>\expansion\settings\` 文件夹中，是**地图特定**的配置。

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `3` | 配置文件版本号（不要修改，除非你知道后果）|
| `Enabled` | `1` | 是否启用 P2P 市场系统<br>• `0` = 禁用<br>• `1` = 启用 P2P 市场系统 |
| **挂单设置** | | |
| `MaxListingTime` | `691200` | 挂单最长时间（秒）<br>挂单物品在市场上保留多久，超时后如果所有者未回购则永久删除<br>默认：691200 秒 = 8 天 |
| `MaxListings` | `20` | 每个玩家的最大挂单数量<br>每个商人/市场的最大挂单数 |
| `ListingOwnerDiscountPercent` | `70` | 所有者回购折扣百分比<br>玩家可以低于挂单价格回购自己的物品<br>例如：价格 1000，折扣 70% → 回购价 300 |
| `ListingPricePercent` | `30` | 挂单手续费百分比<br>玩家挂单时需支付的手续费<br>例如：价格 1000，手续费 30% → 需支付 300 |
| **排除设置** | | |
| `ExcludedClassNames` | `[数组]` | 排除类名列表<br>不会在 P2P 市场中显示或可用的物品类名<br>默认排除：玩家、货币 |
| **菜单分类** | | |
| `MenuCategories` | `[数组]` | 菜单分类数组<br>定义 P2P 市场的物品分类结构<br>包含：弹药、容器、消耗品、装备、爆炸物、载具、武器等主分类和子分类<br>_（包含大量分类配置，具体见 JSON 配置文件）_|

---

## MenuCategories 配置结构

每个分类包含以下字段：

```json
{
    "DisplayName": "Ammo",                   // 显示名称
    "IconPath": "set:dayz_inventory image:bullets",  // 图标路径
    "Included": [                           // 包含的物品基类
        "Ammunition_Base",
        "Box_Base"
    ],
    "Excluded": [],                         // 排除的物品基类
    "SubCategories": [                      // 子分类（可选）
        {
            "DisplayName": "Ammo-Boxes",
            "IconPath": "set:dayz_inventory image:bullets",
            "Included": ["Box_Base"],
            "Excluded": []
        }
    ]
}
```

**默认分类包括**：
- **Ammo**（弹药）：子分类 - 弹药盒、子弹
- **Containers**（容器）
- **Consumables**（消耗品）：子分类 - 饮料、鱼、食物、肉、药品、蔬菜
- **Equipment**（装备）：子分类 - 臂章、背包、腰带、外套等13个子分类
- **Explosives**（爆炸物）
- **Vehicles**（载具）：子分类 - 汽车、直升机、船只
- **Weapons**（武器）：子分类 - 配件、突击步枪、手枪、步枪、霰弹枪、狙击步枪

---

### 完整配置示例（简化）

```json
{
    "m_Version": 3,
    "Enabled": 1,
    "MaxListingTime": 691200,
    "MaxListings": 20,
    "ListingOwnerDiscountPercent": 70,
    "ListingPricePercent": 30,
    "ExcludedClassNames": [
        "SurvivorBase",
        "ExpansionMoneyBase"
    ],
    "MenuCategories": [
        {
            "DisplayName": "Ammo",
            "IconPath": "set:dayz_inventory image:bullets",
            "Included": ["Ammunition_Base", "Box_Base"],
            "Excluded": [],
            "SubCategories": [ /* ... */ ]
        }
        // ... 更多分类
    ]
}
```

---

### P2P 市场工作原理

1. **玩家挂单**：玩家可以将物品挂到 P2P 市场供其他玩家购买
2. **手续费**：挂单时需支付一定百分比的手续费
3. **过期机制**：挂单超时后如果未被购买，物品会被删除
4. **回购优惠**：所有者可以用折扣价回购自己的挂单物品

---

### 使用建议

1. **手续费**：设置 20-40% 的手续费防止市场被垃圾物品填满
2. **回购折扣**：设置 50-70% 的折扣让玩家可以合理回购
3. **挂单时长**：设置 3-7 天的挂单时间（259200-604800 秒）
4. **排除物品**：排除不希望交易的特殊物品

---

**参考资料**：[Expansion P2P 市场系统](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/Expansion-P2P-Market-System)

