# 聊天配置文件 (ChatSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `4` | 配置文件版本号（不要修改，除非你知道后果）|
| **聊天频道开关** | | |
| `EnableGlobalChat` | `1` | 是否启用全局聊天<br>• `0` = 禁用全局聊天（蓝色聊天）<br>• `1` = 启用全局聊天（玩家可从地图任何位置与所有人聊天）|
| `EnablePartyChat` | `1` | 是否启用队伍聊天<br>• `0` = 禁用队伍聊天（绿色聊天）<br>• `1` = 启用队伍聊天（队伍成员可在地图任何位置互相聊天）<br>**注意**：需要 DayZ-Expansion-Groups 或 Bundle 模组 |
| `EnableTransportChat` | `1` | 是否启用载具聊天<br>• `0` = 禁用载具聊天（黄色聊天）<br>• `1` = 启用载具聊天（同一载具内的玩家可互相聊天）|
| `EnableExpansionChat` | `1` | 是否启用 Expansion 聊天系统 |
| **聊天颜色配置** | | |
| `ChatColors` | `{对象}` | 各聊天频道的颜色配置（十六进制颜色码）<br>具体配置见下方 JSON 示例 |
| **过滤系统** | | |
| `BlacklistedWords` | `[]` | 聊天屏蔽词数组<br>包含需要过滤的敏感词或禁用词 |

---

## ChatColors 配置示例（聊天颜色）

```json
"ChatColors": {
    "SystemChatColor": "EB45EBFF",       // 系统消息颜色（服务器发送的消息，所有人可见）
    "AdminChatColor": "FF392BFF",        // 管理员消息颜色（管理员发送的消息，所有人可见）
    "GlobalChatColor": "58C3FFFF",       // 全局聊天颜色（服务器范围的全局消息）
    "DirectChatColor": "FFFFFFFF",       // 直接聊天颜色（本地聊天，DayZ 默认频道）
    "TransportChatColor": "FFCE09FF",    // 载具聊天颜色（同一载具内的玩家聊天）
    "PartyChatColor": "0AFA7AFF",        // 队伍聊天颜色（队伍成员聊天，需要 Expansion Party）
    "TransmitterChatColor": "F9FF49FF",  // 发射器聊天颜色（在城镇使用 PE 时，区域内玩家可见）
    "StatusMessageColor": "4B77BEFF",    // 状态消息颜色
    "ActionMessageColor": "F7CA18FF",    // 行动消息颜色
    "FriendlyMessageColor": "2ECC71FF",  // 友好消息颜色
    "ImportantMessageColor": "F22613FF", // 重要消息颜色
    "DefaultMessageColor": "FFFFFFFF"    // 默认消息颜色
}
```

**颜色格式说明**：
- 使用十六进制颜色码（Hex Color），格式：`RRGGBBAA`
- RR = 红色（00-FF）
- GG = 绿色（00-FF）
- BB = 蓝色（00-FF）
- AA = 透明度（00=完全透明，FF=完全不透明）
- **不要**包含 `#` 符号

**颜色生成工具**：
- [Color Hex](https://www.color-hex.com/) - 选择颜色后去掉 `#` 符号，添加 `FF` 作为透明度

**聊天频道说明**：
- **SystemChatColor**：服务器发送的系统消息
- **AdminChatColor**：管理员发送的消息
- **GlobalChatColor**：全局聊天消息（蓝色聊天）
- **DirectChatColor**：本地聊天（DayZ 原版聊天）
- **TransportChatColor**：载具内聊天（黄色聊天）
- **PartyChatColor**：队伍聊天（绿色聊天，需要 Expansion Groups）
- **TransmitterChatColor**：使用发射器时的区域聊天

---

## BlacklistedWords 配置示例（屏蔽词列表）

```json
"BlacklistedWords": [
    "badword1",
    "badword2",
    "badword3"
]
```

**说明**：包含在此列表中的词语将在聊天中被过滤或屏蔽。

---

### 完整配置示例

```json
{
    "m_Version": 4,
    "EnableGlobalChat": 1,
    "EnablePartyChat": 1,
    "EnableTransportChat": 1,
    "EnableExpansionChat": 1,
    "ChatColors": {
        "SystemChatColor": "EB45EBFF",
        "AdminChatColor": "FF392BFF",
        "GlobalChatColor": "58C3FFFF",
        "DirectChatColor": "FFFFFFFF",
        "TransportChatColor": "FFCE09FF",
        "PartyChatColor": "0AFA7AFF",
        "TransmitterChatColor": "F9FF49FF",
        "StatusMessageColor": "4B77BEFF",
        "ActionMessageColor": "F7CA18FF",
        "FriendlyMessageColor": "2ECC71FF",
        "ImportantMessageColor": "F22613FF",
        "DefaultMessageColor": "FFFFFFFF"
    },
    "BlacklistedWords": []
}
```

