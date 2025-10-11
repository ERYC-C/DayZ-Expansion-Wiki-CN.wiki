# 个人存储配置文件 (PersonalStorageSettings.json)

**注意**：此文件位于 `mpmissions\dayzOffline.<地图名>\expansion\settings\` 文件夹中，是**地图特定**的配置。

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `1` | 配置文件版本号（不要修改，除非你知道后果）|
| `Enabled` | `1` | 是否启用个人存储系统<br>• `0` = 禁用<br>• `1` = 启用个人存储 |
| `UsePersonalStorageCase` | `1` | 是否使用个人存储箱<br>• `0` = 不使用<br>• `1` = 使用个人存储箱物品<br>⚠️ **原wiki没有详细说明** |
| **存储限制** | | |
| `MaxItemsPerStorage` | `15` | 每个存储的最大物品数量 |
| **排除设置** | | |
| `ExcludedClassNames` | `[数组]` | 排除类名列表<br>不允许存入个人存储的物品类名<br>默认排除：玩家、货币 |
| **菜单分类** | | |
| `MenuCategories` | `[数组]` | 菜单分类数组<br>定义个人存储的物品分类结构<br>与 P2PMarketSettings 相同的分类结构<br>_（包含大量分类配置，具体见 JSON 配置文件）_|

---

## MenuCategories 说明

个人存储使用与 P2P 市场相同的分类结构，包括：

**主分类**：
- Ammo（弹药）
- Containers（容器）
- Consumables（消耗品）
- Equipment（装备）
- Explosives（爆炸物）
- Vehicles（载具）
- Weapons（武器）

每个分类可以包含子分类，并通过 `Included` 和 `Excluded` 数组控制包含哪些物品基类。

详细配置结构请参考 `P2PMarketSettings.md` 或查看 JSON 配置文件。

---

### 完整配置示例（简化）

```json
{
    "m_Version": 1,
    "Enabled": 1,
    "UsePersonalStorageCase": 1,
    "MaxItemsPerStorage": 15,
    "ExcludedClassNames": [
        "SurvivorBase",
        "ExpansionMoneyBase"
    ],
    "MenuCategories": [ /* ... */ ]
}
```

---

### 使用建议

1. **存储容量**：根据服务器设定调整 `MaxItemsPerStorage`（10-30）
2. **物品限制**：使用 `ExcludedClassNames` 排除不希望存储的物品
3. **分类定制**：修改 `MenuCategories` 自定义分类和子分类

---

**参考资料**：[Expansion 个人存储系统](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/Expansion-Personal-Storage)

