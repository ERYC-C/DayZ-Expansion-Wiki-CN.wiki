# 通用配置文件 (GeneralSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `16` | 配置文件版本号（不要修改，除非你知道后果）|
| **游戏机制** | | |
| `DisableShootToUnlock` | `0` | 是否禁用射击解锁<br>• `0` = 玩家可以射击锁门来强行解锁<br>• `1` = 玩家无法射击解锁，需要撬锁工具 |
| **墓碑系统** | | |
| `EnableGravecross` | `0` | 是否启用墓碑<br>• `0` = 禁用墓碑（死亡玩家的物品留在尸体上）<br>• `1` = 启用墓碑（玩家死亡时生成墓碑，物品放入墓碑中）<br>通常用于防止尸体在服务器重启间消失 |
| `EnableAIGravecross` | `0` | 是否为 AI 启用墓碑<br>• `0` = AI 死亡不生成墓碑<br>• `1` = AI 死亡时生成墓碑 |
| `GravecrossDeleteBody` | `1` | 是否删除尸体（需要 EnableGravecross = 1）<br>• `0` = 保留尸体（如果想让玩家剥皮尸体）<br>• `1` = 删除尸体（只保留墓碑，避免裸体尸体）|
| `GravecrossTimeThreshold` | `1200.0` | 墓碑类型阈值（秒，需要 EnableGravecross = 1）<br>玩家在单次会话中需要游玩多长时间才能获得普通墓碑（Expansion_Gravecross）而不是低生命周期墓碑（Expansion_Gravecross_LowLifetime）|
| `GravecrossSpawnTimeDelay` | `180.0` | 墓碑生成延迟（秒）<br>⚠️ **原wiki没有详细说明** |
| **自定义地图** | | |
| `Mapping` | `{对象}` | 自定义地图配置对象<br>包含 UseCustomMappingModule、Mapping 数组、BuildingInteriors、Interiors 数组、BuildingIvys 等配置<br>具体配置见下方 JSON 示例<br>**警告**：自定义地图对服务器和玩家性能有较大影响<br>**注意**：不适用于 NatureOverhaul 模组 |
| **照明系统** | | |
| `EnableLamps` | `3` | 街灯系统<br>• `0` = 禁用（街灯关闭）<br>• `1` = 启用（根据 LampAmount_OneInX 和 LampSelectionMode 启用街灯）<br>• `3` = ⚠️ **原wiki没有说明此值** |
| `LampAmount_OneInX` | `3` | 街灯数量比例<br>例如：默认值 3 表示每 3 个街灯中有 1 个亮灯（地图上 33% 的街灯）<br>**不建议**设为 1（所有街灯），可能导致灯光重叠闪烁 |
| `LampSelectionMode` | `"FARTHEST_RANDOM"` | 街灯分布模式<br>• `RANDOM` = 完全随机（可能导致灯光重叠和闪烁）<br>• `FARTHEST` = 使用优化的最远点采样均匀分布灯光（每次启动可能生成相同位置）<br>• `FARTHEST_RANDOM` = 类似 FARTHEST，但随机分布 |
| `EnableGenerators` | `0` | 发电机系统（**当前不可用**）<br>• `0` = 不在城镇生成发电机<br>• `1` = 在城镇生成发电机用于 EnableLamps = 1<br>注意：可以手动作为事件生成发电机 |
| `EnableLighthouses` | `1` | 灯塔系统<br>• `0` = 灯塔不发光<br>• `1` = 开启地图上所有灯塔的灯光 |
| **HUD 界面设置** | | |
| `EnableHUDNightvisionOverlay` | `1` | 夜视仪覆盖效果<br>• `0` = 使用原版夜视仪覆盖（绿色屏幕）<br>• `1` = 使用沉浸式夜视仪覆盖 |
| `DisableMagicCrosshair` | `0` | 是否禁用"魔法准星"<br>• `0` = 启用准星<br>• `1` = 禁用准星（更真实）|
| `EnableAutoRun` | `1` | 是否启用自动奔跑<br>• `0` = 禁用<br>• `1` = 启用自动奔跑功能 |
| `UseDeathScreen` | `1` | 是否使用死亡屏幕<br>• `0` = 使用原版死亡屏幕<br>• `1` = 使用 Expansion 死亡屏幕 |
| `UseDeathScreenStatistics` | `1` | 是否在死亡屏幕显示统计信息<br>• `0` = 不显示<br>• `1` = 显示死亡统计 |
| **主菜单设置** | | |
| `UseExpansionMainMenuLogo` | `1` | 是否使用 Expansion 主菜单 Logo<br>• `0` = 使用原版 Logo<br>• `1` = 使用 Expansion Logo |
| `UseExpansionMainMenuIcons` | `1` | 是否使用 Expansion 主菜单图标<br>• `0` = 使用原版图标<br>• `1` = 使用 Expansion 图标 |
| `UseExpansionMainMenuIntroScene` | `1` | 是否使用 Expansion 主菜单介绍场景<br>• `0` = 使用原版场景<br>• `1` = 使用 Expansion 场景 |
| `UseNewsFeedInGameMenu` | `1` | 是否在游戏菜单显示新闻源<br>• `0` = 不显示<br>• `1` = 显示新闻源 |
| `InGameMenuLogoPath` | `"set:expansion_iconset image:logo_expansion_white"` | 游戏内菜单 Logo 路径 |
| **HUD 颜色设置** | | |
| `UseHUDColors` | `0` | 是否使用自定义 HUD 颜色<br>• `0` = 使用默认颜色<br>• `1` = 使用 HUDColors 中定义的自定义颜色 |
| `HUDColors` | `{对象}` | HUD 颜色配置对象<br>包含各种 UI 元素的颜色（十六进制 RGBA 格式）<br>具体配置见下方 JSON 示例 |
| **其他功能** | | |
| `EnableEarPlugs` | `1` | 是否启用耳塞功能<br>• `0` = 禁用<br>• `1` = 启用耳塞（降低环境音量）|

---

## Mapping 配置示例（自定义地图）

```json
"Mapping": {
    "UseCustomMappingModule": 0,    // 0=禁用 1=启用自定义地图（路障、森林、新建筑等）
    "Mapping": [                    // 自定义地图位置列表
        "BerezhkiCave",
        "Berezino",
        "Chernogorsk_Enhancement1",
        // ... 更多地图位置类名
    ],
    "BuildingInteriors": 0,         // 0=不填充内饰 1=详细内饰（对性能影响很大）
    "Interiors": [                  // 允许生成自定义内饰的建筑类名列表
        "Land_Barn_Brick2",
        "Land_City_Hospital",
        // ... 更多建筑类名
    ],
    "BuildingIvys": 0              // 0=不添加常春藤 1=添加自定义常春藤（仅 ChernarusPlus）
}
```

**说明**：
- **UseCustomMappingModule**：启用后会添加路障、森林、新建筑和更详细的道路。目前仅 ChernarusPlus 有自定义地图
- **Mapping 数组**：列出所有自定义地图位置。移除某行即可禁用该位置
- **BuildingInteriors**：填充建筑内部细节，对性能影响很大
- **Interiors 数组**：定义哪些建筑类名可以生成自定义内饰
- **ObjectsToDelete**（未在默认配置中）：可以指定要删除的特定地图物体的位置和名称

**注意**：
- 不适用于 NatureOverhaul 模组
- 自定义地图对服务器和玩家性能有较大影响

---

## HUDColors 配置示例（HUD 颜色）

```json
"HUDColors": {
    "StaminaBarColor": "FFFFFFFF",          // 耐力条颜色（正常）
    "StaminaBarColorHalf": "FFFFFFFF",      // 耐力条颜色（一半）
    "StaminaBarColorLow": "FFFFFFFF",       // 耐力条颜色（低）
    "NotifierDividerColor": "DCDCDCFF",     // 通知分隔线颜色
    "TemperatureBurningColor": "DC0000FF",  // 温度颜色（燃烧/过热）
    "TemperatureHotColor": "DCDC00FF",      // 温度颜色（热）
    "TemperatureIdealColor": "DCDCDCFF",    // 温度颜色（理想）
    "TemperatureColdColor": "00CED1FF",     // 温度颜色（冷）
    "TemperatureFreezingColor": "1E90DCFF", // 温度颜色（冰冻）
    "NotifiersIdealColor": "DCDCDCFF",      // 通知颜色（理想状态）
    "NotifiersHalfColor": "DCDC00FF",       // 通知颜色（一半）
    "NotifiersLowColor": "DC0000FF",        // 通知颜色（低）
    "ReputationBaseColor": "DCDCDCFF",      // 声望颜色（基础）
    "ReputationMedColor": "DCDC00FF",       // 声望颜色（中等）
    "ReputationHighColor": "DC0000FF"       // 声望颜色（高）
}
```

**颜色格式**：十六进制 RGBA（RRGGBBAA），与 ChatSettings 相同
- RR = 红色（00-FF）
- GG = 绿色（00-FF）
- BB = 蓝色（00-FF）
- AA = 透明度（00=完全透明，FF=完全不透明）

---

### 完整配置示例（简化）

```json
{
    "m_Version": 16,
    "DisableShootToUnlock": 0,
    "EnableGravecross": 0,
    "EnableAIGravecross": 0,
    "GravecrossDeleteBody": 1,
    "GravecrossTimeThreshold": 1200.0,
    "GravecrossSpawnTimeDelay": 180.0,
    "Mapping": {
        "UseCustomMappingModule": 0,
        "Mapping": [ /* ... */ ],
        "BuildingInteriors": 0,
        "Interiors": [ /* ... */ ],
        "BuildingIvys": 0
    },
    "EnableLamps": 3,
    "LampAmount_OneInX": 3,
    "LampSelectionMode": "FARTHEST_RANDOM",
    "EnableGenerators": 0,
    "EnableLighthouses": 1,
    "EnableHUDNightvisionOverlay": 1,
    "DisableMagicCrosshair": 0,
    "EnableAutoRun": 1,
    "UseDeathScreen": 1,
    "UseDeathScreenStatistics": 1,
    "UseExpansionMainMenuLogo": 1,
    "UseExpansionMainMenuIcons": 1,
    "UseExpansionMainMenuIntroScene": 1,
    "UseNewsFeedInGameMenu": 1,
    "UseHUDColors": 0,
    "HUDColors": { /* ... */ },
    "EnableEarPlugs": 1,
    "InGameMenuLogoPath": "set:expansion_iconset image:logo_expansion_white"
}
```

---

### 性能优化建议

1. **自定义地图**：如果遇到性能问题，禁用 `UseCustomMappingModule` 和 `BuildingInteriors`
2. **街灯系统**：`LampAmount_OneInX` 设置为 3-5 可以在视觉效果和性能间取得平衡
3. **墓碑系统**：长期服务器建议启用墓碑防止物品丢失

