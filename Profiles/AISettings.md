# AI 配置文件 (AISettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `16` | 配置文件版本号（不要修改，除非你知道后果）|
| **AI 战斗能力** | | |
| `AccuracyMin` | `0.35` | AI 最低射击精度（0.0-1.0）<br>此设置可在各个巡逻队中单独覆盖 |
| `AccuracyMax` | `0.95` | AI 最高射击精度（0.0-1.0）<br>此设置可在各个巡逻队中单独覆盖 |
| `ThreatDistanceLimit` | `1000.0` | AI 可将目标视为威胁的最大距离（米）<br>此设置可在各个巡逻队中单独覆盖 |
| `NoiseInvestigationDistanceLimit` | `500.0` | AI 调查噪音的最大距离（米）<br>此设置可在各个巡逻队中单独覆盖 |
| `DamageMultiplier` | `1.0` | AI 造成的伤害倍率<br>• `1.0` = 100% 正常伤害<br>此设置可在各个巡逻队中单独覆盖 |
| `DamageReceivedMultiplier` | `1.0` | AI 受到的伤害倍率<br>• `1.0` = 100% 正常伤害<br>此设置可在各个巡逻队中单独覆盖 |
| **AI 行为设置** | | |
| `Vaulting` | `1` | AI 是否可以翻越障碍<br>• `0` = 不能翻越<br>• `1` = 可以翻越障碍 |
| `SniperProneDistanceThreshold` | `0.0` | 使用栓动步枪时趴下的距离阈值（米）<br>如果目标距离小于此值，AI 不会趴下 |
| `Manners` | `0` | AI 是否会嘲讽或做表情<br>• `0` = 不会嘲讽或表情<br>• `1` = 击杀目标后会随机嘲讽或做表情 |
| `MemeLevel` | `1` | 让 AI 以搞笑方式行动<br>• `0` = 关闭<br>• 其他值 = 执行某些特殊行为 |
| `FormationScale` | `1.0` | 队形缩放比例 |
| `PreventClimb` | `[]` | 防止 AI 攀爬的物体类名数组<br>例如：`"Land_Mil_Airfield_HQ"`（此项已硬编码）|
| **招募系统** | | |
| `CanRecruitFriendly` | `1` | 是否可以招募友好 AI<br>• `0` = 不能招募友好 AI<br>• `1` = 玩家可招募友好 AI（基于派系关系）|
| `CanRecruitGuards` | `0` | 是否可以招募守卫<br>• `0` = 不能招募守卫<br>• `1` = 玩家可招募守卫 |
| `MaxRecruitableAI` | `1` | 最多可招募的 AI 数量 |
| **管理与日志** | | |
| `Admins` | `[]` | 管理员 Steam ID 列表<br>允许访问 AI 调试菜单<br>详见：[如何访问 AI 菜单](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-How-to-access-the-AI-Menu) |
| `LogAIHitBy` | `1` | 是否记录 AI 受击日志到管理日志 |
| `LogAIKilled` | `1` | 是否记录 AI 死亡日志到管理日志 |
| **派系系统** | | |
| `PlayerFactions` | `[]` | 派系名称列表<br>新玩家将随机分配到列表中的一个派系<br>详见：[如何为玩家分配派系](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-How-to-assign-a-player-to-a-faction) |
| **僵尸车辆攻击** | | |
| `EnableZombieVehicleAttackHandler` | `0` | 僵尸是否会攻击有玩家的车辆<br>• `0` = 不攻击<br>• `1` = 会攻击 |
| `EnableZombieVehicleAttackPhysics` | `0` | 僵尸攻击车辆时是否摇晃车辆<br>• `0` = 不摇晃<br>• `1` = 会摇晃车辆 |
| **夜视设置** | | |
| `LightingConfigMinNightVisibilityMeters` | `{对象}` | AI 夜间视距设置（米）<br>根据 CfgGameplay.json 中的 lightingConfig 值决定 AI 在夜间无手电/夜视的可见距离<br>具体配置见下方 JSON 示例 |

---

## LightingConfigMinNightVisibilityMeters 配置示例

```json
"LightingConfigMinNightVisibilityMeters": {
    "0": 100.0,    // lightingConfig = 0 时，AI 夜间可见距离 100 米
    "1": 10.0      // lightingConfig = 1 时，AI 夜间可见距离 10 米
}
```

**说明**：
- Chernarus 地图的默认配置如上
- 键名对应 `CfgGameplay.json` 中的 `lightingConfig` 值
- 数值表示 AI 在该光照配置下无手电/夜视仪时的最大可见距离（米）

---

### 完整配置示例

```json
{
    "m_Version": 16,
    "AccuracyMin": 0.35,
    "AccuracyMax": 0.95,
    "ThreatDistanceLimit": 1000.0,
    "NoiseInvestigationDistanceLimit": 500.0,
    "DamageMultiplier": 1.0,
    "DamageReceivedMultiplier": 1.0,
    "Admins": [],
    "Vaulting": 1,
    "SniperProneDistanceThreshold": 0.0,
    "Manners": 0,
    "MemeLevel": 1,
    "CanRecruitFriendly": 1,
    "CanRecruitGuards": 0,
    "MaxRecruitableAI": 1,
    "PreventClimb": [],
    "FormationScale": 1.0,
    "PlayerFactions": [],
    "LogAIHitBy": 1,
    "LogAIKilled": 1,
    "EnableZombieVehicleAttackHandler": 0,
    "EnableZombieVehicleAttackPhysics": 0,
    "LightingConfigMinNightVisibilityMeters": {
        "0": 100.0,
        "1": 10.0
    }
}
```

