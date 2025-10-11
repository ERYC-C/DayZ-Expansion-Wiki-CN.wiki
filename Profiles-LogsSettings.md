# 日志配置文件 (LogsSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `8` | 配置文件版本号（不要修改，除非你知道后果）|
| **区域日志** | | |
| `Safezone` | `1` | 安全区日志<br>• `0` = 禁用<br>• `1` = 记录进入/离开安全区 |
| **载具日志** | | |
| `VehicleCarKey` | `1` | 车钥匙日志<br>• `0` = 禁用<br>• `1` = 记录配对、解锁、锁定载具的操作 |
| `VehicleTowing` | `1` | 拖车日志<br>• `0` = 禁用<br>• `1` = 记录拖车操作 |
| `VehicleLockPicking` | `1` | 撬锁日志<br>• `0` = 禁用<br>• `1` = 记录撬锁尝试 |
| `VehicleDestroyed` | `1` | 载具摧毁日志<br>• `0` = 禁用<br>• `1` = 记录载具被摧毁 |
| `VehicleAttachments` | `1` | 载具附件日志<br>• `0` = 禁用<br>• `1` = 记录载具附件操作<br>⚠️ **原wiki没有详细说明** |
| `VehicleEnter` | `1` | 进入载具日志<br>• `0` = 禁用<br>• `1` = 记录玩家进入载具 |
| `VehicleLeave` | `1` | 离开载具日志<br>• `0` = 禁用<br>• `1` = 记录玩家离开载具 |
| `VehicleDeleted` | `1` | 载具删除日志<br>• `0` = 禁用<br>• `1` = 记录载具被删除 |
| `VehicleEngine` | `1` | 载具引擎日志<br>• `0` = 禁用<br>• `1` = 记录引擎启动/关闭<br>⚠️ **原wiki没有详细说明** |
| `VehicleCover` | `1` | 载具覆盖日志<br>• `0` = 禁用<br>• `1` = 记录载具覆盖操作<br>⚠️ **原wiki没有详细说明** |
| **基地建设日志** | | |
| `BaseBuildingRaiding` | `1` | 基地突袭日志<br>• `0` = 禁用<br>• `1` = 记录基地建筑元素或保险箱被破坏 |
| `CodeLockRaiding` | `1` | 密码锁突袭日志<br>• `0` = 禁用<br>• `1` = 记录密码锁被破坏 |
| **领地与队伍日志** | | |
| `Territory` | `1` | 领地日志<br>• `0` = 禁用<br>• `1` = 记录创建领地、邀请成员等操作 |
| `Party` | `1` | 队伍日志<br>• `0` = 禁用<br>• `1` = 记录创建队伍、邀请成员等操作 |
| **游戏事件日志** | | |
| `Killfeed` | `1` | 击杀日志<br>• `0` = 禁用<br>• `1` = 记录玩家死亡 |
| `SpawnSelection` | `1` | 出生点日志<br>• `0` = 禁用<br>• `1` = 记录玩家出生时的操作 |
| `MissionAirdrop` | `1` | 任务空投日志<br>• `0` = 禁用<br>• `1` = 记录空投事件 |
| **聊天与管理日志** | | |
| `Chat` | `1` | 聊天日志<br>• `0` = 禁用<br>• `1` = 记录所有聊天消息 |
| `AdminTools` | `1` | 管理工具日志<br>• `0` = 禁用<br>• `1` = 记录管理员使用特殊 Expansion 工具的操作（管理员车钥匙、管理员锤子等）|
| **经济系统日志** | | |
| `Market` | `1` | 市场日志<br>• `0` = 禁用<br>• `1` = 记录玩家与市场的交易 |
| `ATM` | `1` | ATM 日志<br>• `0` = 禁用<br>• `1` = 记录玩家与 ATM 的交易 |
| `Garage` | `1` | 车库日志<br>• `0` = 禁用<br>• `1` = 记录车库操作<br>⚠️ **原wiki没有详细说明** |
| **AI 日志** | | |
| `AIGeneral` | `1` | AI 通用日志<br>• `0` = 禁用<br>• `1` = 记录 AI 通用操作<br>⚠️ **原wiki没有详细说明** |
| `AIPatrol` | `1` | AI 巡逻日志<br>• `0` = 禁用<br>• `1` = 记录 AI 巡逻操作<br>⚠️ **原wiki没有详细说明** |
| `AIObjectPatrol` | `1` | AI 物体巡逻日志<br>• `0` = 禁用<br>• `1` = 记录 AI 物体巡逻<br>⚠️ **原wiki没有详细说明** |
| **系统日志** | | |
| `ExplosionDamageSystem` | `1` | 爆炸伤害系统日志<br>• `0` = 禁用<br>• `1` = 记录爆炸伤害系统事件<br>⚠️ **原wiki没有详细说明** |
| `Hardline` | `1` | Hardline 日志<br>• `0` = 禁用<br>• `1` = 记录 Hardline 系统事件<br>⚠️ **原wiki没有详细说明** |
| `EntityStorage` | `1` | 实体存储日志<br>• `0` = 禁用<br>• `1` = 记录实体存储操作<br>⚠️ **原wiki没有详细说明** |
| `Quests` | `1` | 任务日志<br>• `0` = 禁用<br>• `1` = 记录任务相关操作<br>⚠️ **原wiki没有详细说明** |
| **日志输出选项** | | |
| `LogToScripts` | `0` | 是否输出到脚本日志<br>• `0` = 禁用<br>• `1` = 将日志输出到脚本日志<br>⚠️ **原wiki没有详细说明** |
| `LogToADM` | `0` | 是否输出到 ADM 日志<br>• `0` = 禁用<br>• `1` = 将日志输出到 ADM 日志<br>⚠️ **原wiki没有详细说明** |

---

### 完整配置示例

```json
{
    "m_Version": 8,
    "Safezone": 1,
    "AdminTools": 1,
    "ExplosionDamageSystem": 1,
    "VehicleCarKey": 1,
    "VehicleTowing": 1,
    "VehicleLockPicking": 1,
    "VehicleDestroyed": 1,
    "VehicleAttachments": 1,
    "VehicleEnter": 1,
    "VehicleLeave": 1,
    "VehicleDeleted": 1,
    "VehicleEngine": 1,
    "BaseBuildingRaiding": 1,
    "CodeLockRaiding": 1,
    "Territory": 1,
    "Killfeed": 1,
    "SpawnSelection": 1,
    "Party": 1,
    "MissionAirdrop": 1,
    "Chat": 1,
    "Market": 1,
    "ATM": 1,
    "AIGeneral": 1,
    "AIPatrol": 1,
    "AIObjectPatrol": 1,
    "LogToScripts": 0,
    "LogToADM": 0,
    "Hardline": 1,
    "Garage": 1,
    "VehicleCover": 1,
    "EntityStorage": 1,
    "Quests": 1
}
```

---

### 使用建议

1. **性能考虑**：启用所有日志可能会产生大量日志文件。如果服务器性能受影响，可以禁用不必要的日志
2. **管理员工具**：建议始终启用 `AdminTools`、`BaseBuildingRaiding`、`Killfeed` 以便追踪重要事件
3. **聊天日志**：`Chat` 日志对于服务器管理和争议解决很有用
4. **调试**：在测试或调试时可以临时启用更多日志选项

---

**参考资料**：[官方示例文件](https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/Settings/LogsSettings.json)

