# 名牌配置文件 (NameTagsSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `4` | 配置文件版本号（不要修改，除非你知道后果）|
| **玩家名牌设置** | | |
| `EnablePlayerTags` | `1` | 是否启用玩家名牌<br>• `0` = 禁用<br>• `1` = 启用（看向玩家时显示其名字）<br>如果想在任何地方都启用此功能，确保 OnlyInSafeZones 和 OnlyInTerritories 都设为 0 |
| `PlayerTagViewRange` | `5` | 名牌可见距离（米）<br>查看玩家名牌的最大距离 |
| `PlayerTagsIcon` | `"Persona"` | 名牌图标路径<br>可以使用自定义 edds 图标或其他 Expansion 图标 |
| `PlayerTagsColor` | `-1` | 图标颜色（ARGB 整数值）<br>使用 [ARGB 颜色计算器](https://argb-int-calculator.netlify.app/) 生成<br>• `-1` = 使用默认颜色<br>输入 RGBA 值，点击 "ARGB → int" 生成颜色代码 |
| `PlayerNameColor` | `-1` | 玩家名字颜色（ARGB 整数值）<br>使用 [ARGB 颜色计算器](https://argb-int-calculator.netlify.app/) 生成<br>• `-1` = 使用默认颜色 |
| **显示限制** | | |
| `OnlyInSafeZones` | `0` | 是否仅在安全区显示名牌<br>• `0` = 在任何地方显示<br>• `1` = 只在安全区内显示其他玩家的名牌 |
| `OnlyInTerritories` | `0` | 是否仅在领地内显示名牌<br>• `0` = 在任何地方显示<br>• `1` = 只在领地内显示其他玩家的名牌 |
| **额外显示选项** | | |
| `ShowPlayerItemInHands` | `0` | 是否显示玩家手持物品<br>• `0` = 不显示<br>• `1` = 在名牌上显示玩家手中的物品 |
| `ShowNPCTags` | `0` | 是否显示 NPC 名牌<br>• `0` = 不显示<br>• `1` = 显示 NPC 的名牌 |
| `ShowPlayerFaction` | `0` | 是否显示玩家派系<br>• `0` = 不显示<br>• `1` = 在名牌上显示玩家所属派系 |
| `UseRarityColorForItemInHands` | `0` | 是否为手持物品使用稀有度颜色<br>• `0` = 不使用<br>• `1` = 根据物品稀有度显示不同颜色 |

---

### 颜色设置说明

**ARGB 颜色格式**（与 BookSettings、ChatSettings 相同）：
- **R**（红）：0-255
- **G**（绿）：0-255
- **B**（蓝）：0-255
- **A**（透明度）：0=完全透明，255=完全不透明

**颜色生成工具**：
1. [ARGB 颜色计算器](https://argb-int-calculator.netlify.app/) - 输入 RGBA 值，点击 "ARGB → int" 生成整数代码
2. [RGBA 颜色生成器](https://htmlcolors.com/rgba-color) - 注意：该网站 A 值范围为 0-1，需转换为 0-255

**特殊值**：
- `-1` = 使用默认颜色

---

### 完整配置示例

```json
{
    "m_Version": 4,
    "EnablePlayerTags": 1,
    "PlayerTagViewRange": 5,
    "PlayerTagsIcon": "Persona",
    "PlayerTagsColor": -1,
    "PlayerNameColor": -1,
    "OnlyInSafeZones": 0,
    "OnlyInTerritories": 0,
    "ShowPlayerItemInHands": 0,
    "ShowNPCTags": 0,
    "ShowPlayerFaction": 0,
    "UseRarityColorForItemInHands": 0
}
```

---

### 使用场景

1. **PvP 服务器**：禁用名牌（`EnablePlayerTags = 0`）增加隐蔽性
2. **RP 服务器**：启用名牌并显示派系（`ShowPlayerFaction = 1`）增强角色扮演体验
3. **PvE/友好服务器**：启用名牌并在任何地方显示，方便玩家交流
4. **混合模式**：仅在安全区或领地显示名牌（`OnlyInSafeZones = 1` 或 `OnlyInTerritories = 1`）

---

**参考资料**：[官方示例文件](https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/Profile/Settings/NameTagsSettings.json)

