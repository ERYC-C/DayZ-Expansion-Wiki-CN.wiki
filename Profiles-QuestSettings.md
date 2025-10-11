# 任务系统配置文件 (QuestSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `10` | 配置文件版本号（不要修改，除非你知道后果）|
| `EnableQuests` | `1` | 是否启用任务系统<br>• `0` = 禁用<br>• `1` = 启用任务系统 |
| `EnableQuestLogTab` | `1` | 是否启用任务日志标签页<br>• `0` = 禁用<br>• `1` = 在手册中显示任务日志标签页<br>注意：需要加载 Expansion-Book 模组 |
| `CreateQuestNPCMarkers` | `1` | 是否创建任务 NPC 标记<br>• `0` = 不创建<br>• `1` = 在地图上标记任务 NPC 位置<br>注意：需要加载 Expansion-Navigation 模组<br>**当前不工作，可能会改变** |
| **任务通知文本** | | |
| `QuestAcceptedTitle` | `"Quest Accepted"` | 任务接受通知标题 |
| `QuestAcceptedText` | `"The quest %1 has been accepted!"` | 任务接受通知内容<br>%1 = 任务名称 |
| `QuestCompletedTitle` | `"Quest Completed"` | 任务完成通知标题 |
| `QuestCompletedText` | `"All objectives of the quest %1 have been completed"` | 任务完成通知内容<br>%1 = 任务名称 |
| `QuestFailedTitle` | `"Quest Failed"` | 任务失败通知标题 |
| `QuestFailedText` | `"The quest %1 failed!"` | 任务失败通知内容<br>%1 = 任务名称 |
| `QuestCanceledTitle` | `"Quest Canceled"` | 任务取消通知标题 |
| `QuestCanceledText` | `"The quest %1 has been canceled!"` | 任务取消通知内容<br>%1 = 任务名称 |
| `QuestTurnInTitle` | `"Quest Turn-In"` | 任务上交通知标题 |
| `QuestTurnInText` | `"The quest %1 has been completed!"` | 任务上交通知内容<br>%1 = 任务名称 |
| `QuestObjectiveCompletedTitle` | `"Objective Completed"` | 目标完成通知标题 |
| `QuestObjectiveCompletedText` | `"You have completed the objective %1 of the quest %2."` | 目标完成通知内容<br>%1 = 目标名称<br>%2 = 任务名称 |
| `QuestCooldownTitle` | `"Quest Cooldown"` | 任务冷却通知标题 |
| `QuestCooldownText` | `"This quest is still on cooldown! Come back in %1"` | 任务冷却通知内容<br>%1 = 剩余时间 |
| `QuestNotInGroupTitle` | `"Group Quest"` | 未组队通知标题 |
| `QuestNotInGroupText` | `"Group quests can only be accepted while in a group!"` | 未组队通知内容（组队任务需要组队才能接受）|
| `QuestNotGroupOwnerTitle` | `"Group Quest"` | 非队长通知标题 |
| `QuestNotGroupOwnerText` | `"Only a group owner can accept and turn-in a group quest!"` | 非队长通知内容（只有队长能接受和上交组队任务）|
| **成就通知文本** | | |
| `AchievementCompletedTitle` | `"Achievement \"%1\" completed!"` | 成就完成通知标题<br>%1 = 成就名称 |
| `AchievementCompletedText` | `"%1"` | 成就完成通知内容 |
| **任务重置时间** | | |
| `WeeklyResetDay` | `"Wednesday"` | 每周任务重置日期<br>星期几重置每周任务（英文星期名称）|
| `WeeklyResetHour` | `8` | 每周任务重置小时（0-23）|
| `WeeklyResetMinute` | `0` | 每周任务重置分钟（0-59）|
| `DailyResetHour` | `8` | 每日任务重置小时（0-23）|
| `DailyResetMinute` | `0` | 每日任务重置分钟（0-59）|
| `UseUTCTime` | `0` | 是否使用 UTC 时间<br>• `0` = 使用服务器本地时间<br>• `1` = 使用 UTC 时间<br>用于所有任务冷却和重置时间 |
| **任务系统设置** | | |
| `GroupQuestMode` | `0` | 组队任务模式<br>⚠️ **原wiki没有详细说明具体值的含义** |
| `UseQuestNPCIndicators` | `1` | 是否使用任务 NPC 指示器<br>• `0` = 不显示<br>• `1` = 显示任务 NPC 指示器 |
| `MaxActiveQuests` | `-1` | 最大同时进行的任务数量<br>• `-1` = 无限制 |

---

### 完整配置示例

```json
{
    "m_Version": 10,
    "EnableQuests": 1,
    "EnableQuestLogTab": 1,
    "CreateQuestNPCMarkers": 1,
    "QuestAcceptedTitle": "任务已接受",
    "QuestAcceptedText": "任务 %1 已接受！",
    "QuestCompletedTitle": "任务完成",
    "QuestCompletedText": "任务 %1 的所有目标已完成",
    "QuestFailedTitle": "任务失败",
    "QuestFailedText": "任务 %1 失败了！",
    "QuestCanceledTitle": "任务取消",
    "QuestCanceledText": "任务 %1 已取消！",
    "QuestTurnInTitle": "任务上交",
    "QuestTurnInText": "任务 %1 已完成！",
    "QuestObjectiveCompletedTitle": "目标完成",
    "QuestObjectiveCompletedText": "你完成了任务 %2 的目标 %1。",
    "QuestCooldownTitle": "任务冷却中",
    "QuestCooldownText": "此任务仍在冷却中！请在 %1 后回来",
    "QuestNotInGroupTitle": "组队任务",
    "QuestNotInGroupText": "组队任务只能在组队时接受！",
    "QuestNotGroupOwnerTitle": "组队任务",
    "QuestNotGroupOwnerText": "只有队长可以接受和上交组队任务！",
    "GroupQuestMode": 0,
    "AchievementCompletedTitle": "成就 \"%1\" 完成！",
    "AchievementCompletedText": "%1",
    "WeeklyResetDay": "Wednesday",
    "WeeklyResetMinute": 0,
    "WeeklyResetHour": 8,
    "DailyResetHour": 8,
    "DailyResetMinute": 0,
    "UseUTCTime": 0,
    "UseQuestNPCIndicators": 1,
    "MaxActiveQuests": -1
}
```

---

### 使用建议

1. **本地化**：将所有通知文本翻译成中文提升玩家体验
2. **重置时间**：根据服务器玩家活跃时段设置合适的重置时间
3. **时区设置**：选择 UTC 或本地时间，确保所有玩家体验一致
4. **任务数量**：`MaxActiveQuests` 可以限制玩家同时进行的任务数量，-1 表示无限制

---

**参考资料**：更多任务配置信息请查看 [Expansion 任务系统](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Expansion-Quests)

