# 手册配置文件 (BookSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `5` | 配置文件版本号（不要修改，除非你知道后果）|
| **标签页开关** | | |
| `EnableStatusTab` | `1` | 是否启用状态标签页<br>• `0` = 不显示此页<br>• `1` = 显示状态标签页（包含角色信息，如健康、饥饿/口渴值等）|
| `EnablePartyTab` | `1` | 是否启用队伍标签页<br>• `0` = 不显示此页<br>• `1` = 显示队伍标签页（允许玩家创建和管理队伍，邀请其他玩家）<br>可在 PartySettings.json 中调整队伍设置 |
| `EnableServerInfoTab` | `1` | 是否启用服务器信息标签页<br>• `0` = 不显示此页<br>• `1` = 显示服务器信息页（可提供服务器描述、Discord/论坛等链接按钮）|
| `EnableServerRulesTab` | `1` | 是否启用服务器规则标签页<br>• `0` = 不显示此页<br>• `1` = 显示服务器规则页（用于展示服务器规则）|
| `EnableTerritoryTab` | `1` | 是否启用领地标签页<br>• `0` = 不显示此页<br>• `1` = 显示领地标签页（允许玩家管理领地并邀请其他玩家）<br>可在 TerritorySettings.json 中调整领地设置 |
| `EnableCraftingRecipesTab` | `1` | 是否启用合成配方标签页<br>• `0` = 不显示此页<br>• `1` = 显示合成配方页 |
| **手册功能设置** | | |
| `EnableBookMenu` | `1` | 是否启用手册菜单<br>• `0` = 禁用手册<br>• `1` = 玩家可按 B 键打开手册 |
| `CreateBookmarks` | `0` | 是否在各个类别（页面）顶部显示书签<br>• `0` = 不显示书签<br>• `1` = 显示书签以快速切换类别 |
| `ShowHaBStats` | `1` | 是否显示 Heroes and Bandits 模组统计信息<br>• `0` = 不显示相关统计<br>• `1` = 显示 Heroes and Bandits 相关统计<br>注意：需要加载 Heroes and Bandits 模组 |
| `ShowPlayerFaction` | `0` | 是否显示玩家派系信息 |
| **服务器设置显示** | | |
| `DisplayServerSettingsInServerInfoTab` | `1` | 是否在服务器信息页显示服务器设置<br>• `0` = 不在服务器信息页显示设置<br>• `1` = 在服务器信息页右侧显示服务器设置 |
| **复杂配置数组** | | |
| `RuleCategories` | `[数组]` | 规则分类数组。包含所有规则类别，每个类别包含 CategoryName 和 Rules 数组。具体配置见下方 JSON 示例 |
| `SettingCategories` | `[数组]` | 设置分类数组。包含所有设置类别，每个类别包含 CategoryName 和 Settings 数组。具体配置见下方 JSON 示例 |
| `Links` | `[数组]` | 社交链接数组。包含 Name、URL、IconName、IconColor。具体配置见下方 JSON 示例 |
| `Descriptions` | `[数组]` | 描述分类数组。包含服务器描述段落。具体配置见下方 JSON 示例 |
| `CraftingCategories` | `[数组]` | 合成分类数组。包含可合成物品的分类。具体配置见下方 JSON 示例 |

---

## RuleCategories 配置示例（服务器规则）

```json
"RuleCategories": [
    {
        "CategoryName": "General",              // 规则类别名称
        "Rules": [                              // 规则数组
            {
                "RuleParagraph": "1.1.",        // 规则编号
                "RuleText": "Insults, discrimination, extremist and racist statements or texts are taboo."  // 规则文本
            },
            {
                "RuleParagraph": "1.2.",
                "RuleText": "We reserve the right to exclude people from the server..."
            }
        ]
    },
    {
        "CategoryName": "Memes",
        "Rules": [
            {
                "RuleParagraph": "A)",
                "RuleText": "No step on snek"
            }
        ]
    }
]
```

---

## SettingCategories 配置示例（服务器设置展示）

```json
"SettingCategories": [
    {
        "CategoryName": "Base-Building Settings",  // 设置类别名称
        "Settings": [                              // 设置数组
            {
                "SettingTitle": "Expansion.Settings.BaseBuilding.CanCraftVanillaBasebuilding",  // 设置路径
                "SettingText": "",                                                               // 自定义描述（可留空）
                "SettingValue": ""                                                               // 自定义值显示（如 "已启用"、"已禁用"）
            },
            {
                "SettingTitle": "Expansion.Settings.BaseBuilding.CanCraftExpansionBasebuilding",
                "SettingText": "",
                "SettingValue": ""
            }
        ]
    },
    {
        "CategoryName": "Raid Settings",
        "Settings": [
            {
                "SettingTitle": "Expansion.Settings.Raid.CanRaidSafes",
                "SettingText": "",
                "SettingValue": ""
            }
        ]
    }
]
```

**设置路径格式**：`"Expansion.Settings.类别.设置名称"`  
例如：`"Expansion.Settings.BaseBuilding.CanCraftVanillaBasebuilding"`

---

## Links 配置示例（社交链接）

```json
"Links": [
    {
        "Name": "Homepage",          // 链接显示名称
        "URL": "https://www.google.com/",    // 链接URL
        "IconName": "Homepage",      // 图标名称
        "IconColor": -14473430       // 图标颜色（ARGB整数值）
    },
    {
        "Name": "Discord",
        "URL": "https://discord.gg/yourserver",
        "IconName": "Discord",
        "IconColor": -9270822
    }
]
```

**可用图标名称**：`Homepage`、`Forums`、`Discord`、`Patreon`、`Steam`、`Reddit`、`GitHub`、`YouTube`、`Twitter`

**图标颜色生成**：
- 使用 [ARGB 颜色计算器](https://argb-int-calculator.netlify.app/) 生成颜色代码
- 输入 RGBA 值，点击 "ARGB → int" 生成整数值
- R（红）、G（绿）、B（蓝）、A（透明度：0=透明，255=不透明）
- 也可使用 [RGBA 颜色生成器](https://htmlcolors.com/rgba-color)（注意：该网站 A 值范围为 0-1，需转换为 0-255）

---

## Descriptions 配置示例（服务器描述）

```json
"Descriptions": [
    {
        "CategoryName": "General Info",    // 描述类别名称
        "Descriptions": [                  // 描述段落数组
            {
                "DescriptionText": "Welcome to our server! This is the first paragraph."  // 段落文本
            },
            {
                "DescriptionText": "This is the second paragraph with more details..."
            }
        ]
    },
    {
        "CategoryName": "Mod Info",
        "Descriptions": [
            {
                "DescriptionText": "We are running the following mods: Expansion, CF..."
            }
        ]
    }
]
```

---

## CraftingCategories 配置示例（合成配方分类）

```json
"CraftingCategories": [
    {
        "CategoryName": "Accessories",     // 合成类别名称
        "Results": [                       // 可合成物品类名数组
            "armband_",
            "armband_white",
            "eyepatch_improvised"
        ]
    },
    {
        "CategoryName": "Fishing",
        "Results": [
            "bait",
            "bonebait",
            "bonehook",
            "improvisedfishingrod"
        ]
    },
    {
        "CategoryName": "Base-Building",
        "Results": [
            "expansionbarbedwirekit",
            "fencekit",
            "expansionfloorkit"
            // ... 更多物品类名
        ]
    }
]
```

**说明**：`Results` 数组中填写游戏物品类名（classname），手册会自动显示这些物品的合成配方。

---

### 完整配置示例（简化）

```json
{
    "m_Version": 5,
    "EnableStatusTab": 1,
    "EnablePartyTab": 1,
    "EnableServerInfoTab": 1,
    "EnableServerRulesTab": 1,
    "EnableTerritoryTab": 1,
    "EnableBookMenu": 1,
    "CreateBookmarks": 0,
    "ShowHaBStats": 1,
    "ShowPlayerFaction": 0,
    "RuleCategories": [
        {
            "CategoryName": "General",
            "Rules": [
                {
                    "RuleParagraph": "1.1.",
                    "RuleText": "Be respectful to all players."
                }
            ]
        }
    ],
    "DisplayServerSettingsInServerInfoTab": 1,
    "SettingCategories": [ /* ... */ ],
    "Links": [ /* ... */ ],
    "Descriptions": [ /* ... */ ],
    "CraftingCategories": [ /* ... */ ],
    "EnableCraftingRecipesTab": 1
}
```

---

### 参考资料

完整配置文件示例：[官方示例文件](https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/Profile/Settings/BookSettings.json)

