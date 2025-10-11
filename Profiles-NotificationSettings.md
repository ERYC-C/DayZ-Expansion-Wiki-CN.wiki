# 通知配置文件 (NotificationSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `5` | 配置文件版本号（不要修改，除非你知道后果）|
| `EnableNotification` | `1` | 是否启用通知系统<br>• `0` = 禁用所有通知<br>• `1` = 启用通知系统 |
| **玩家进出服务器通知** | | |
| `ShowPlayerJoinServer` | `1` | 是否显示玩家加入服务器<br>• `0` = 不显示<br>• `1` = 显示玩家加入消息 |
| `JoinMessageType` | `1` | 加入消息类型<br>⚠️ **原wiki没有详细说明** |
| `ShowPlayerLeftServer` | `1` | 是否显示玩家离开服务器<br>• `0` = 不显示<br>• `1` = 显示玩家离开消息 |
| `LeftMessageType` | `1` | 离开消息类型<br>⚠️ **原wiki没有详细说明** |
| **空投通知** | | |
| `ShowAirdropStarted` | `1` | 是否显示空投开始<br>• `0` = 不显示<br>• `1` = 显示空投任务开始 |
| `ShowAirdropClosingOn` | `1` | 是否显示空投接近<br>• `0` = 不显示<br>• `1` = 显示空投接近目标 |
| `ShowAirdropDropped` | `1` | 是否显示空投落地<br>• `0` = 不显示<br>• `1` = 显示空投已落地 |
| `ShowAirdropEnded` | `1` | 是否显示空投结束<br>• `0` = 不显示<br>• `1` = 显示空投任务结束 |
| `ShowPlayerAirdropStarted` | `1` | 是否显示玩家空投开始<br>• `0` = 不显示<br>• `1` = 显示玩家呼叫的空投开始 |
| `ShowPlayerAirdropClosingOn` | `1` | 是否显示玩家空投接近<br>• `0` = 不显示<br>• `1` = 显示玩家空投接近目标 |
| `ShowPlayerAirdropDropped` | `1` | 是否显示玩家空投落地<br>• `0` = 不显示<br>• `1` = 显示玩家空投已落地 |
| **领地通知** | | |
| `ShowTerritoryNotifications` | `1` | 是否显示领地通知<br>• `0` = 不显示<br>• `1` = 显示领地相关通知 |
| **击杀反馈（Killfeed）** | | |
| `EnableKillFeed` | `1` | 是否启用击杀反馈<br>• `0` = 禁用<br>• `1` = 启用击杀反馈系统 |
| `KillFeedMessageType` | `1` | 击杀反馈消息类型<br>⚠️ **原wiki没有详细说明** |
| `EnableKillFeedDiscordMsg` | `0` | 是否发送击杀反馈到 Discord<br>• `0` = 不发送<br>• `1` = 将击杀反馈发送到 Discord |
| **击杀反馈类型开关** | | |
| `KillFeedFall` | `1` | 显示坠落死亡 |
| `KillFeedCarHitDriver` | `1` | 显示车辆撞击（有驾驶员）|
| `KillFeedCarHitNoDriver` | `1` | 显示车辆撞击（无驾驶员）|
| `KillFeedCarCrash` | `1` | 显示车辆坠毁 |
| `KillFeedCarCrashCrew` | `1` | 显示车辆坠毁（乘员）|
| `KillFeedHeliHitDriver` | `1` | 显示直升机撞击（有驾驶员）|
| `KillFeedHeliHitNoDriver` | `1` | 显示直升机撞击（无驾驶员）|
| `KillFeedHeliCrash` | `1` | 显示直升机坠毁 |
| `KillFeedHeliCrashCrew` | `1` | 显示直升机坠毁（乘员）|
| `KillFeedBoatHitDriver` | `1` | 显示船只撞击（有驾驶员）|
| `KillFeedBoatHitNoDriver` | `1` | 显示船只撞击（无驾驶员）|
| `KillFeedBoatCrash` | `1` | 显示船只坠毁 |
| `KillFeedBoatCrashCrew` | `1` | 显示船只坠毁（乘员）|
| `KillFeedBarbedWire` | `1` | 显示铁丝网死亡 |
| `KillFeedFire` | `1` | 显示火焰死亡 |
| `KillFeedWeaponExplosion` | `1` | 显示武器爆炸死亡 |
| `KillFeedDehydration` | `1` | 显示脱水死亡 |
| `KillFeedStarvation` | `1` | 显示饥饿死亡 |
| `KillFeedBleeding` | `1` | 显示失血死亡 |
| `KillFeedStatusEffects` | `1` | 显示状态效果死亡 |
| `KillFeedSuicide` | `1` | 显示自杀 |
| `KillFeedWeapon` | `1` | 显示武器击杀 |
| `KillFeedMeleeWeapon` | `1` | 显示近战武器击杀 |
| `KillFeedBarehands` | `1` | 显示徒手击杀 |
| `KillFeedInfected` | `1` | 显示感染者击杀 |
| `KillFeedAnimal` | `1` | 显示动物击杀 |
| `KillFeedAI` | `1` | 显示 AI 击杀 |
| `KillFeedKilledUnknown` | `1` | 显示未知原因击杀 |
| `KillFeedDiedUnknown` | `1` | 显示未知原因死亡 |

---

### 完整配置示例（简化）

```json
{
    "m_Version": 5,
    "EnableNotification": 1,
    "ShowPlayerJoinServer": 1,
    "JoinMessageType": 1,
    "ShowPlayerLeftServer": 1,
    "LeftMessageType": 1,
    "ShowAirdropStarted": 1,
    "ShowAirdropClosingOn": 1,
    "ShowAirdropDropped": 1,
    "ShowAirdropEnded": 1,
    "ShowPlayerAirdropStarted": 1,
    "ShowPlayerAirdropClosingOn": 1,
    "ShowPlayerAirdropDropped": 1,
    "ShowTerritoryNotifications": 1,
    "EnableKillFeed": 1,
    "KillFeedMessageType": 1,
    "KillFeedFall": 1,
    "KillFeedWeapon": 1,
    // ... 更多击杀反馈类型
    "EnableKillFeedDiscordMsg": 0
}
```

---

### 配置建议

1. **RP 服务器**：可以禁用击杀反馈提高沉浸感
2. **PvP 服务器**：启用所有击杀反馈让玩家了解战况
3. **减少信息干扰**：禁用玩家进出消息（`ShowPlayerJoinServer` 和 `ShowPlayerLeftServer`）
4. **Discord 集成**：启用 `EnableKillFeedDiscordMsg` 可将击杀记录发送到 Discord

