# 队伍配置文件 (PartySettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `8` | 配置文件版本号（不要修改，除非你知道后果）|
| `EnableParties` | `1` | 是否启用队伍系统<br>• `0` = 禁用<br>• `1` = 启用队伍功能 |
| **队伍设置** | | |
| `MaxMembersInParty` | `10` | 队伍最大成员数量 |
| `UseWholeMapForInviteList` | `0` | 邀请列表是否使用全地图<br>• `0` = 仅显示附近玩家<br>• `1` = 显示整个地图上的所有玩家 |
| `InviteCooldown` | `0` | 邀请冷却时间（秒）<br>防止邀请骚扰 |
| **3D 标记设置** | | |
| `ShowPartyMember3DMarkers` | `1` | 是否显示队友 3D 标记<br>• `0` = 不显示<br>• `1` = 在游戏世界中显示队友位置标记 |
| `ShowDistanceUnderPartyMembersMarkers` | `1` | 是否在队友标记下显示距离<br>• `0` = 不显示距离<br>• `1` = 显示与队友的距离 |
| `ShowNameOnPartyMembersMarkers` | `1` | 是否在队友标记上显示名字<br>• `0` = 不显示名字<br>• `1` = 显示队友名字 |
| **快速标记设置** | | |
| `EnableQuickMarker` | `1` | 是否启用快速标记<br>• `0` = 禁用<br>• `1` = 启用快速标记功能（玩家可快速标记位置）|
| `ShowDistanceUnderQuickMarkers` | `1` | 是否在快速标记下显示距离<br>• `0` = 不显示<br>• `1` = 显示到标记的距离 |
| `ShowNameOnQuickMarkers` | `1` | 是否在快速标记上显示名字<br>• `0` = 不显示<br>• `1` = 显示标记创建者名字 |
| `CanCreatePartyMarkers` | `1` | 是否允许创建队伍标记<br>• `0` = 不允许<br>• `1` = 队伍成员可创建地图标记 |
| **HUD 显示设置** | | |
| `ShowPartyMemberHUD` | `1` | 是否显示队友 HUD<br>• `0` = 不显示<br>• `1` = 在 HUD 上显示队友信息 |
| `ShowHUDMemberBlood` | `1` | 是否在 HUD 显示队友血量<br>• `0` = 不显示<br>• `1` = 显示队友血量 |
| `ShowHUDMemberStates` | `1` | 是否在 HUD 显示队友状态<br>• `0` = 不显示<br>• `1` = 显示队友状态（饥饿、口渴等）|
| `ShowHUDMemberStance` | `1` | 是否在 HUD 显示队友姿态<br>• `0` = 不显示<br>• `1` = 显示队友姿态（站立、蹲伏等）|
| `ShowHUDMemberDistance` | `1` | 是否在 HUD 显示队友距离<br>• `0` = 不显示<br>• `1` = 显示与队友的距离 |
| **地图标记设置** | | |
| `ShowPartyMemberMapMarkers` | `1` | 是否在地图上显示队友标记<br>• `0` = 不显示<br>• `1` = 在地图上显示队友位置 |
| **队伍标签** | | |
| `DisplayPartyTag` | `1` | 是否显示队伍标签<br>• `0` = 不显示<br>• `1` = 显示队伍标签<br>⚠️ **原wiki没有详细说明** |
| `ForcePartyToHaveTags` | `0` | 是否强制队伍显示名牌<br>• `0` = 不强制<br>• `1` = 强制队伍成员显示名牌<br>⚠️ **原wiki没有详细说明** |

---

### 完整配置示例

```json
{
    "m_Version": 8,
    "EnableParties": 1,
    "MaxMembersInParty": 10,
    "UseWholeMapForInviteList": 0,
    "ShowPartyMember3DMarkers": 1,
    "ShowDistanceUnderPartyMembersMarkers": 1,
    "ShowNameOnPartyMembersMarkers": 1,
    "EnableQuickMarker": 1,
    "ShowDistanceUnderQuickMarkers": 1,
    "ShowNameOnQuickMarkers": 1,
    "CanCreatePartyMarkers": 1,
    "ShowPartyMemberHUD": 1,
    "ShowHUDMemberBlood": 1,
    "ShowHUDMemberStates": 1,
    "ShowHUDMemberStance": 1,
    "ShowPartyMemberMapMarkers": 1,
    "ShowHUDMemberDistance": 1,
    "ForcePartyToHaveTags": 0,
    "InviteCooldown": 0,
    "DisplayPartyTag": 1
}
```

---

### 使用建议

1. **PvP 服务器**：考虑禁用某些队友标记功能以增加难度和真实感
2. **PvE/合作服务器**：启用所有队友显示功能方便团队协作
3. **大型队伍**：增加 `MaxMembersInParty` 支持更多玩家组队
4. **防骚扰**：设置 `InviteCooldown` 防止恶意邀请骚扰
5. **沉浸式体验**：禁用 HUD 血量和状态显示，保留基本标记

---

**注意**：队伍系统需要 DayZ-Expansion-Groups 或 Bundle 模组。

