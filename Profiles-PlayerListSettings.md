# 玩家列表配置文件 (PlayerListSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `0` | 配置文件版本号（不要修改，除非你知道后果）|
| **玩家列表功能** | | |
| `EnablePlayerList` | `1` | 是否启用玩家列表<br>• `0` = 禁用<br>• `1` = 允许玩家查看在线玩家列表 |
| `EnableTooltip` | `1` | 是否启用提示信息<br>• `0` = 禁用<br>• `1` = 允许玩家查看其他玩家的统计信息提示<br>（显示行走距离、击杀僵尸/玩家数和玩家手册标签页中可见的其他统计）|

---

### 完整配置示例

```json
{
    "m_Version": 0,
    "EnablePlayerList": 1,
    "EnableTooltip": 1
}
```

---

### 使用建议

1. **竞技服务器**：启用玩家列表方便查看在线人数和玩家
2. **RP 服务器**：可以禁用提示信息保持沉浸感
3. **隐私考虑**：如果玩家希望隐私，可以禁用玩家列表功能

---

**参考资料**：[官方示例文件](https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/Profile/Settings/PlayerListSettings.json)

