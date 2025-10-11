# 任务配置文件 (MissionSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `2` | 配置文件版本号（不要修改，除非你知道后果）|
| `Enabled` | `1` | 是否启用任务系统<br>• `0` = 禁用所有任务<br>• `1` = 启用任务（目前仅空投任务可用，未来计划更多）|
| **任务时间设置** | | |
| `InitialMissionStartDelay` | `300000` | 初始任务启动延迟（毫秒）<br>服务器重启后，等待多长时间开始首个任务<br>默认：300000 毫秒 = 5 分钟 |
| `TimeBetweenMissions` | `3600000` | 任务间隔时间（毫秒）<br>两个任务之间的时间间隔<br>默认：3600000 毫秒 = 60 分钟 = 1 小时 |
| **任务数量设置** | | |
| `MinMissions` | `0` | 最少同时进行的任务数量<br>此数值不应大于 MaxMissions |
| `MaxMissions` | `1` | 最多同时进行的任务数量 |
| **玩家要求** | | |
| `MinPlayersToStartMissions` | `0` | 启动任务所需的最少玩家数量<br>• `0` = 无玩家要求，即使空服务器也会启动任务 |

---

### 时间单位转换

配置文件中的时间以**毫秒（milliseconds）**为单位：

| 时间 | 毫秒值 |
|------|--------|
| 1 秒 | 1,000 |
| 1 分钟 | 60,000 |
| 5 分钟 | 300,000 |
| 10 分钟 | 600,000 |
| 30 分钟 | 1,800,000 |
| 1 小时 | 3,600,000 |
| 2 小时 | 7,200,000 |

---

### 完整配置示例

```json
{
    "m_Version": 2,
    "Enabled": 1,
    "InitialMissionStartDelay": 300000,    // 5 分钟
    "TimeBetweenMissions": 3600000,        // 1 小时
    "MinMissions": 0,
    "MaxMissions": 1,
    "MinPlayersToStartMissions": 0
}
```

---

### 配置建议

1. **新服务器**：可以设置较短的 `InitialMissionStartDelay`（如 60000 = 1分钟）让玩家快速体验任务
2. **高人气服务器**：可以增加 `MaxMissions` 和缩短 `TimeBetweenMissions` 提供更多活动
3. **低人气服务器**：保持 `MinPlayersToStartMissions = 0` 确保任务始终运行
4. **任务类型**：目前主要是空投任务，相关配置在 `AirdropSettings.json` 中

---

**参考资料**：[官方示例文件](https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/tree/master/Profile/Settings/MissionSettings.json)

