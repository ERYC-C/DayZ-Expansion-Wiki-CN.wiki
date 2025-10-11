# 社交媒体配置文件 (SocialMediaSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `2` | 配置文件版本号（不要修改，除非你知道后果）|
| **新闻源配置** | | |
| `NewsFeedTexts` | `[数组]` | 暂停菜单中的新闻源短标题列表<br>每条新闻包含标题和简短文本<br>具体配置见下方 JSON 示例 |
| `NewsFeedLinks` | `[数组]` | 社交链接列表<br>包含 Discord、Steam、Twitter、Facebook 等<br>具体配置见下方 JSON 示例 |

---

## NewsFeedTexts 配置示例（新闻源文本）

```json
"NewsFeedTexts": [
    {
        "m_Title": "服务器更新公告",          // 新闻标题
        "m_Text": "本周新增任务系统和新载具！" // 新闻简短描述
    },
    {
        "m_Title": "活动通知",
        "m_Text": "周末将举行PvP竞赛，丰厚奖励等你来拿！"
    }
]
```

---

## NewsFeedLinks 配置示例（社交链接）

```json
"NewsFeedLinks": [
    {
        "m_Label": "Discord",                                    // 显示名称
        "m_Icon": "set:expansion_iconset image:icon_discord",   // 图标路径
        "m_URL": "https://discord.gg/yourserver"                // 链接URL
    },
    {
        "m_Label": "Twitter",
        "m_Icon": "set:brand image:x_twitter",
        "m_URL": "https://twitter.com/yourserver"
    },
    {
        "m_Label": "Steam",
        "m_Icon": "set:expansion_iconset image:icon_steam",
        "m_URL": "https://steamcommunity.com/groups/yourgroup"
    }
]
```

**可用图标示例**：
- Discord: `"set:expansion_iconset image:icon_discord"`
- Twitter: `"set:brand image:x_twitter"`
- Steam: `"set:expansion_iconset image:icon_steam"`
- 或使用自定义 edds/paa 图标路径

---

### 完整配置示例

```json
{
    "m_Version": 2,
    "NewsFeedTexts": [
        {
            "m_Title": "欢迎来到服务器",
            "m_Text": "这是一个友好的PvE服务器"
        },
        {
            "m_Title": "重要公告",
            "m_Text": "请加入我们的Discord获取最新消息"
        }
    ],
    "NewsFeedLinks": [
        {
            "m_Label": "Discord",
            "m_Icon": "set:expansion_iconset image:icon_discord",
            "m_URL": "https://discord.gg/yourserver"
        },
        {
            "m_Label": "Twitter",
            "m_Icon": "set:brand image:x_twitter",
            "m_URL": "https://twitter.com/yourserver"
        }
    ]
}
```

---

### 使用建议

1. **定期更新**：定期更新新闻源文本保持玩家知情
2. **社交链接**：添加所有服务器相关的社交媒体链接
3. **图标选择**：使用合适的图标让链接更直观
4. **本地化**：将标题和文本翻译成中文提升玩家体验

---

**参考资料**：[官方示例文件](https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/Profile/Settings/SocialMediaSettings.json)

