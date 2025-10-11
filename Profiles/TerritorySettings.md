# 领地配置文件 (TerritorySettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `6` | 配置文件版本号（不要修改，除非你知道后果）|
| `EnableTerritories` | `1` | 是否启用领地系统<br>• `0` = 领地旗只有原版功能<br>• `1` = 启用 Expansion 领地系统 |
| **领地大小设置** | | |
| `TerritorySize` | `150.0` | 领地半径（米）|
| `TerritoryPerimeterSize` | `150.0` | 领地周边保护区半径（米）<br>防止其他领地建立在附近的缓冲区<br>如果设置为与 TerritorySize 相同或更大的值，可防止领地重叠<br>参考图示：https://i.imgur.com/gJX5Ula.png |
| **成员与限制** | | |
| `MaxMembersInTerritory` | `10` | 每个领地允许的最大成员数量<br>• `<= 0` = 无限制 |
| `MaxTerritoryPerPlayer` | `1` | 每个玩家允许拥有的最大领地数量<br>• `<= 0` = 无限制 |
| **邀请系统** | | |
| `UseWholeMapForInviteList` | `0` | 邀请列表是否使用全地图<br>• `0` = 玩家只能邀请附近的玩家到领地<br>• `1` = 玩家可以邀请地图另一端的任何人到领地 |
| `TerritoryInviteAcceptRadius` | `150.0` | 接受领地邀请的半径（米）<br>玩家可以接受领地邀请的距离 |
| `InviteCooldown` | `0` | 邀请冷却时间（秒）<br>防止邀请骚扰<br>⚠️ **原wiki没有详细说明** |
| **密码锁验证** | | |
| `AuthenticateCodeLockIfTerritoryMember` | `0` | 领地成员是否需要验证密码锁<br>• `0` = 领地成员仍需输入密码<br>• `1` = 领地成员自动验证密码锁（无需输入密码）|
| **组队集成** | | |
| `OnlyInviteGroupMember` | `0` | 是否只能邀请组队成员<br>• `0` = 可以邀请任何人<br>• `1` = 只能邀请组队成员加入领地<br>⚠️ **原wiki没有详细说明** |
| **密码锁限制** | | |
| `MaxCodeLocksOnBBPerTerritory` | `-1` | 每个领地在基地建筑上的最大密码锁数量<br>• `-1` = 无限制<br>⚠️ **原wiki没有详细说明** |
| `MaxCodeLocksOnItemsPerTerritory` | `-1` | 每个领地在物品上的最大密码锁数量<br>• `-1` = 无限制<br>⚠️ **原wiki没有详细说明** |

---

### 领地大小与周边区域说明

**TerritorySize**：领地的有效范围
- 领地成员在此范围内享有权限
- 基地建筑保护范围

**TerritoryPerimeterSize**：领地周边保护区
- 防止其他玩家在附近建立领地
- 建议设置为 >= TerritorySize 防止领地重叠
- 示例图：https://i.imgur.com/gJX5Ula.png

---

### 完整配置示例

```json
{
    "m_Version": 6,
    "EnableTerritories": 1,
    "UseWholeMapForInviteList": 0,
    "TerritorySize": 150.0,
    "TerritoryPerimeterSize": 150.0,
    "MaxMembersInTerritory": 10,
    "MaxTerritoryPerPlayer": 1,
    "TerritoryInviteAcceptRadius": 150.0,
    "AuthenticateCodeLockIfTerritoryMember": 0,
    "InviteCooldown": 0,
    "OnlyInviteGroupMember": 0,
    "MaxCodeLocksOnBBPerTerritory": -1,
    "MaxCodeLocksOnItemsPerTerritory": -1
}
```

---

### 使用建议

1. **领地大小**：根据地图和玩家数量调整 `TerritorySize`（100-200米较为合理）
2. **防止重叠**：`TerritoryPerimeterSize` 设为 TerritorySize 的 1.5-2 倍
3. **团队规模**：根据服务器类型调整 `MaxMembersInTerritory`（小型：5-10，大型：15-20）
4. **密码锁便利**：启用 `AuthenticateCodeLockIfTerritoryMember` 方便领地成员
5. **限制数量**：`MaxTerritoryPerPlayer` 设为 1-2 防止领地泛滥

---

**参考资料**：[官方示例文件](https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/Settings/TerritorySettings.json)

