# 通知调度器配置文件 (NotificationSchedulerSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `2` | 配置文件版本号（不要修改，除非你知道后果）|
| `Enabled` | `0` | 是否启用通知调度器<br>• `0` = 禁用<br>• `1` = 启用定时通知功能 |
| **时间设置** | | |
| `UTC` | `0` | 是否使用 UTC 时间<br>• `0` = 使用本地时间<br>• `1` = 使用 UTC 时间 |
| `UseMissionTime` | `0` | 是否使用任务时间<br>• `0` = 使用真实时间<br>• `1` = 使用游戏内任务时间<br>⚠️ **原wiki没有详细说明** |
| **通知列表** | | |
| `Notifications` | `[数组]` | 定时通知数组<br>每个通知包含 Hour、Minute、Second、Title、Text、Icon、Color<br>具体配置见下方 JSON 示例 |

---

## Notifications 配置示例（定时通知）

```json
"Notifications": [
    {
        "Hour": 22,                              // 小时（0-23）
        "Minute": 0,                             // 分钟（0-59）
        "Second": 0,                             // 秒（0-59）
        "Title": "服务器重启通知",               // 通知标题
        "Text": "服务器将在1小时后重启",          // 通知内容
        "Icon": "Info",                          // 图标名称
        "Color": ""                              // 颜色（留空使用默认）
    },
    {
        "Hour": 23,
        "Minute": 30,
        "Second": 0,
        "Title": "重启倒计时",
        "Text": "服务器将在30分钟后重启，请做好准备",
        "Icon": "Warning",
        "Color": "FFFF00FF"                      // 黄色警告
    }
]
```

---

### 完整配置示例

```json
{
    "m_Version": 2,
    "Enabled": 1,
    "UTC": 0,
    "UseMissionTime": 0,
    "Notifications": [
        {
            "Hour": 12,
            "Minute": 0,
            "Second": 0,
            "Title": "午间公告",
            "Text": "欢迎来到服务器！",
            "Icon": "Info",
            "Color": ""
        }
    ]
}
```

---

### 使用建议

1. **服务器重启提醒**：在重启前设置多个通知（提前1小时、30分钟、10分钟）
2. **活动公告**：定时宣布服务器活动、规则提醒等
3. **时区设置**：根据服务器位置选择 UTC 或本地时间

