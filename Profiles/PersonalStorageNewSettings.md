# 个人存储配置文件 (PersonalStorageNewSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `4` | 配置文件版本号（不要修改，除非你知道后果）|
| **显示设置** | | |
| `UseCategoryMenu` | `0` | 是否使用分类菜单<br>• `0` = 不使用分类菜单<br>• `1` = 使用分类菜单显示存储物品<br>⚠️ **原wiki没有详细说明** |
| **物品限制** | | |
| `ExcludedItems` | `[]` | 排除物品数组<br>列出不允许存入个人存储的物品类名<br>⚠️ **原wiki没有详细说明** |
| **存储等级配置** | | |
| `StorageLevels` | `{对象}` | 存储等级配置对象<br>包含 1-10 级存储，每级有不同的要求和限制<br>具体配置见下方 JSON 示例 |

---

## StorageLevels 配置示例（存储等级）

```json
"StorageLevels": {
    "1": {                                   // 等级 1
        "ReputationRequirement": -1,         // 声望要求 (-1=无要求)
        "QuestID": 0,                        // 任务ID要求 (0=无要求)
        "ExcludedSlots": [                   // 排除的装备槽位
            "Vest",                          // 背心
            "Body",                          // 身体
            "Hips",                          // 腰部
            "Legs",                          // 腿部
            "Back"                           // 背包
        ],
        "AllowAttachmentCargo": 0            // 是否允许存储附件货物 (0=不允许)
    },
    "2": {
        "ReputationRequirement": -1,
        "QuestID": 0,
        "ExcludedSlots": ["Vest", "Body", "Hips", "Legs", "Back"],
        "AllowAttachmentCargo": 0
    },
    // ... 等级 3-5 配置类似
    "6": {
        "ReputationRequirement": -1,
        "QuestID": 0,
        "ExcludedSlots": [],                 // 无排除槽位（可存储装备）
        "AllowAttachmentCargo": 0
    },
    // ... 等级 7-9 配置类似
    "10": {
        "ReputationRequirement": -1,
        "QuestID": 0,
        "ExcludedSlots": [],
        "AllowAttachmentCargo": 1            // 允许存储附件货物
    }
}
```

---

### 存储等级说明

**等级系统**：
- 个人存储分为 10 个等级
- 每个等级可以设置不同的存储限制和要求
- 等级 1-5：默认排除装备槽位（背心、身体装备、背包等）
- 等级 6-10：允许存储所有物品

**配置项说明**：
- `ReputationRequirement`：解锁此等级所需的声望值（-1 = 无要求）
- `QuestID`：解锁此等级所需的任务ID（0 = 无要求）
- `ExcludedSlots`：不允许存储的装备槽位类名
- `AllowAttachmentCargo`：是否允许存储带有附件/货物的物品

**可用槽位类名**：
- `Vest` - 背心
- `Body` - 身体装备
- `Hips` - 腰部装备
- `Legs` - 腿部装备
- `Back` - 背包
- `Headgear` - 头部装备
- `Gloves` - 手套
- `Feet` - 鞋子
- `Eyewear` - 眼镜
- `Mask` - 面具

---

### 完整配置示例（简化）

```json
{
    "m_Version": 4,
    "UseCategoryMenu": 0,
    "ExcludedItems": [],
    "StorageLevels": {
        "1": {
            "ReputationRequirement": -1,
            "QuestID": 0,
            "ExcludedSlots": ["Vest", "Body", "Hips", "Legs", "Back"],
            "AllowAttachmentCargo": 0
        },
        "10": {
            "ReputationRequirement": -1,
            "QuestID": 0,
            "ExcludedSlots": [],
            "AllowAttachmentCargo": 1
        }
    }
}
```

---

### 使用建议

1. **渐进式解锁**：设置声望或任务要求让玩家逐步解锁更高等级的存储
2. **平衡性**：低等级限制装备存储，防止玩家囤积过多装备
3. **高级玩家奖励**：10级存储允许存储所有物品作为长期玩家的奖励

