# 突袭配置文件 (RaidSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `5` | 配置文件版本号（不要修改，除非你知道后果）|
| **基地建筑突袭** | | |
| `BaseBuildingRaidMode` | `0` | 基地建筑突袭模式<br>• `-1` = Expansion 基地建筑元素无法被突袭<br>• `0` = 所有基地建筑元素都可被突袭<br>• `1` = 仅门/大门可被突袭<br>• `2` = 仅门/大门/窗户可被突袭 |
| **爆炸伤害设置** | | |
| `ExplosionTime` | `30.0` | 炸药包（ExpansionSatchel）爆炸时间（秒）|
| `ExplosiveDamageWhitelist` | `[数组]` | 爆炸伤害白名单<br>列出允许用于突袭的爆炸物类名<br>注意：是**爆炸本身**的类名，不是武器或炸药物品<br>例如：`"Expansion_C4_Explosion"` 而不是 C4 物品 |
| `EnableExplosiveWhitelist` | `0` | 是否启用爆炸白名单<br>• `0` = 游戏中所有爆炸物都能突袭基地，忽略白名单<br>• `1` = 只有白名单中的爆炸物能突袭基地 |
| `ExplosionDamageMultiplier` | `50.0` | 爆炸伤害倍率（对 Expansion 基地部件）<br>例如：默认值 50，手雷造成 50 伤害 × 50 = 2500 伤害<br>参考：原版手雷 50 伤害，Expansion 火箭 300，C4 600<br>注意：墙体 HP 为 30,000 |
| `ProjectileDamageMultiplier` | `1.0` | 子弹伤害倍率（对 Expansion 基地部件）<br>例如：默认值 2，子弹造成 65 伤害 × 2 = 130 伤害<br>设为 0 可禁用子弹伤害，0.5 为减半 |
| **保险箱突袭** | | |
| `CanRaidSafes` | `1` | 是否允许突袭保险箱<br>• `0` = 玩家无法摧毁 Expansion 保险箱<br>• `1` = 允许玩家突袭保险箱 |
| `SafeRaidUseSchedule` | `1` | 保险箱突袭是否使用时间表<br>• `0` = 任何时候都可突袭<br>• `1` = 仅在 Schedule 定义的时间段可突袭 |
| `SafeExplosionDamageMultiplier` | `17.0` | 保险箱爆炸伤害倍率<br>参考：保险箱 HP 为 20,000、15,000 和 10,000 |
| `SafeProjectileDamageMultiplier` | `1.0` | 保险箱子弹伤害倍率 |
| `SafeRaidTools` | `["ExpansionPropaneTorch"]` | 保险箱突袭工具列表<br>可用于突袭保险箱的工具类名 |
| `SafeRaidToolTimeSeconds` | `600` | 保险箱突袭工具所需时间（秒）|
| `SafeRaidToolCycles` | `5` | 保险箱突袭所需循环次数 |
| `SafeRaidToolDamagePercent` | `100.0` | 工具损坏百分比<br>100 = 完成所有循环后工具变为损坏状态 |
| **铁丝网突袭** | | |
| `CanRaidBarbedWire` | `1` | 是否允许突袭铁丝网<br>• `0` = 不允许<br>• `1` = 允许突袭铁丝网 |
| `BarbedWireRaidTools` | `["ExpansionBoltCutters"]` | 铁丝网突袭工具列表 |
| `BarbedWireRaidToolTimeSeconds` | `300` | 铁丝网突袭所需时间（秒）|
| `BarbedWireRaidToolCycles` | `5` | 铁丝网突袭所需循环次数 |
| `BarbedWireRaidToolDamagePercent` | `100.0` | 工具损坏百分比 |
| **门锁突袭** | | |
| `CanRaidLocksOnWalls` | `0` | 是否允许突袭墙上的锁<br>• `0` = 不能突袭帐篷上的密码锁<br>• `1` = 墙门和大门上的锁（原版和 Expansion）都可突袭<br>• `2` = 仅墙门上的锁可突袭<br>• `3` = 仅墙大门上的锁可突袭 |
| `CanRaidLocksOnFences` | `0` | 是否允许突袭栅栏上的锁<br>• `0` = 不能突袭<br>• `1` = 栅栏上的锁（原版和 Expansion）都可突袭 |
| `CanRaidLocksOnTents` | `0` | 是否允许突袭帐篷上的锁<br>• `0` = 不能突袭<br>• `1` = 帐篷上的锁（原版和 Expansion）都可突袭 |
| `LockRaidTools` | `[]` | 锁突袭工具列表 |
| `LockOnWallRaidToolTimeSeconds` | `900` | 墙门锁突袭所需时间（秒）|
| `LockOnFenceRaidToolTimeSeconds` | `900` | 栅栏锁突袭所需时间（秒）|
| `LockOnTentRaidToolTimeSeconds` | `600` | 帐篷锁突袭所需时间（秒）|
| `LockRaidToolCycles` | `5` | 锁突袭所需循环次数 |
| `LockRaidToolDamagePercent` | `100.0` | 工具损坏百分比 |
| **容器锁突袭** | | |
| `CanRaidLocksOnContainers` | `1` | 是否允许突袭容器上的锁<br>• `0` = 不允许<br>• `1` = 允许突袭容器锁 |
| `LockOnContainerRaidUseSchedule` | `1` | 容器锁突袭是否使用时间表<br>• `0` = 任何时候都可突袭<br>• `1` = 仅在 Schedule 定义的时间段可突袭 |
| `LockOnContainerRaidTools` | `["ExpansionPropaneTorch"]` | 容器锁突袭工具列表 |
| `LockOnContainerRaidToolTimeSeconds` | `600` | 容器锁突袭所需时间（秒）|
| `LockOnContainerRaidToolCycles` | `5` | 容器锁突袭所需循环次数 |
| `LockOnContainerRaidToolDamagePercent` | `100.0` | 工具损坏百分比 |
| **突袭时间表** | | |
| `Schedule` | `[数组]` | 突袭时间表数组<br>定义每周允许突袭的时间段<br>具体配置见下方 JSON 示例 |

---

## Schedule 配置示例（突袭时间表）

```json
"Schedule": [
    {
        "Weekday": "Sunday",         // 星期日
        "StartHour": 0,              // 开始小时（0-23）
        "StartMinute": 0,            // 开始分钟（0-59）
        "DurationMinutes": 1440      // 持续时间（分钟），1440=24小时（全天）
    },
    {
        "Weekday": "Monday",         // 星期一
        "StartHour": 18,             // 晚上6点开始
        "StartMinute": 0,
        "DurationMinutes": 180       // 持续3小时（6PM-9PM）
    },
    {
        "Weekday": "Saturday",       // 星期六
        "StartHour": 0,
        "StartMinute": 0,
        "DurationMinutes": 1440      // 全天可突袭
    }
]
```

**星期名称**（英文）：
- `Sunday`（星期日）
- `Monday`（星期一）
- `Tuesday`（星期二）
- `Wednesday`（星期三）
- `Thursday`（星期四）
- `Friday`（星期五）
- `Saturday`（星期六）

---

### 完整配置示例（简化）

```json
{
    "m_Version": 5,
    "BaseBuildingRaidMode": 0,
    "ExplosionTime": 30.0,
    "ExplosiveDamageWhitelist": [
        "Expansion_C4_Explosion",
        "Expansion_RPG_Explosion",
        "Expansion_LAW_Explosion",
        "M79",
        "RGD5Grenade",
        "M67Grenade"
    ],
    "EnableExplosiveWhitelist": 0,
    "ExplosionDamageMultiplier": 50.0,
    "ProjectileDamageMultiplier": 1.0,
    "CanRaidSafes": 1,
    "SafeRaidUseSchedule": 1,
    "SafeExplosionDamageMultiplier": 17.0,
    "SafeProjectileDamageMultiplier": 1.0,
    "SafeRaidTools": ["ExpansionPropaneTorch"],
    "SafeRaidToolTimeSeconds": 600,
    "SafeRaidToolCycles": 5,
    "SafeRaidToolDamagePercent": 100.0,
    "CanRaidBarbedWire": 1,
    "BarbedWireRaidTools": ["ExpansionBoltCutters"],
    "BarbedWireRaidToolTimeSeconds": 300,
    "BarbedWireRaidToolCycles": 5,
    "BarbedWireRaidToolDamagePercent": 100.0,
    "CanRaidLocksOnWalls": 0,
    "CanRaidLocksOnFences": 0,
    "CanRaidLocksOnTents": 0,
    "LockRaidTools": [],
    "LockOnWallRaidToolTimeSeconds": 900,
    "LockOnFenceRaidToolTimeSeconds": 900,
    "LockOnTentRaidToolTimeSeconds": 600,
    "LockRaidToolCycles": 5,
    "LockRaidToolDamagePercent": 100.0,
    "CanRaidLocksOnContainers": 1,
    "LockOnContainerRaidUseSchedule": 1,
    "LockOnContainerRaidTools": ["ExpansionPropaneTorch"],
    "LockOnContainerRaidToolTimeSeconds": 600,
    "LockOnContainerRaidToolCycles": 5,
    "LockOnContainerRaidToolDamagePercent": 100.0,
    "Schedule": [
        {
            "Weekday": "Sunday",
            "StartHour": 0,
            "StartMinute": 0,
            "DurationMinutes": 1440
        }
        // ... 更多时间表配置
    ]
}
```

---

### 重要说明

**爆炸白名单**：
- `ExplosiveDamageWhitelist` 中填写的是**爆炸类名**，不是武器或炸药物品类名
- 例如：使用 `"Expansion_RPG_Explosion"` 禁用 RPG 爆炸，而不是 RPG 物品类名

**伤害倍率计算**：
- **墙体 HP**：30,000
- **保险箱 HP**：20,000 / 15,000 / 10,000（不同型号）
- 伤害 = 基础伤害 × 倍率
- 设为 0 可完全禁用该类型伤害

**工具突袭**：
- 工具突袭需要时间 × 循环次数
- 工具损坏百分比 100 = 完成后工具损坏

---

### 使用建议

1. **PvP 服务器**：启用突袭并设置合理的时间表（如周末或晚上）
2. **PvE 服务器**：将 `BaseBuildingRaidMode` 设为 -1 禁用突袭
3. **平衡性**：调整伤害倍率平衡突袭难度
4. **限制爆炸物**：启用白名单限制可用的突袭方式

---

**参考资料**：[官方示例文件](https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/Profile/Settings/RaidSettings.json)

