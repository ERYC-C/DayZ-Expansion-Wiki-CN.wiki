# Damage系统配置文件 (DamageSystemSettings.json)

为了更一致、更可靠地对物品造成explosionDamage，可以启用 Expansion Damage系统，它将与原版Damage系统一起使用。

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `1` | 配置文件版本号（不要修改，除非你知道后果）|
| **Damage系统开关** | | |
| `Enabled` | `1` | 是否启用 Expansion Damage系统<br>• `0` = 禁用<br>• `1` = 启用<br>注意：如果使用 Expansion Basebuilding，默认启用 |
| `CheckForBlockingObjects` | `1` | 是否检查阻挡物体<br>• `0` = 不检查（仅根据explosion源与目标的距离计算Damage，忽略中间物体）<br>• `1` = 检查建筑或大型物品是否阻挡了explosion源到目标的路径（默认启用） |
| **explosion目标配置** | | |
| `ExplosionTargets` | `[数组]` | 应使用 Expansion explosionDamage系统的配置或脚本类名列表<br>默认：`["ExpansionBaseBuilding", "ExpansionSafeBase"]`<br>**注意**：这些不是explosion物，而是应该接受Damage的物品！ |
| `ExplosiveProjectiles` | `{对象}` | explosion性弹药映射<br>将explosion性抛射物类名映射到其对应的explosion弹药<br>某些原版抛射物（如 M79 榴蛋）需要此配置<br>具体配置见下方 JSON 示例 |

---

## ExplosiveProjectiles 配置示例（explosion弹药映射）

```json
"ExplosiveProjectiles": {
    "Bullet_40mm_Explosive": "Explosion_40mm_Ammo"   // 40mm explosion弹 -> explosion弹药
    // 可添加更多explosion弹药映射
}
```

**说明**：
- 键名：explosion性抛射物类名
- 键值：对应的explosion弹药类名
- 例如：M79 榴蛋发射器使用的 40mm explosion弹

---

### 完整配置示例

```json
{
    "m_Version": 1,
    "Enabled": 1,
    "CheckForBlockingObjects": 1,
    "ExplosionTargets": [
        "ExpansionBaseBuilding",
        "ExpansionSafeBase"
    ],
    "ExplosiveProjectiles": {
        "Bullet_40mm_Explosive": "Explosion_40mm_Ammo"
    }
}
```

---

### 工作原理

- **Expansion Damage系统**与原版Damage系统并存，提供更精确的explosionDamage计算
- **ExplosionTargets** 定义了哪些物体会使用新的Damage系统（通常是基地建筑和保险箱）
- **CheckForBlockingObjects** 启用时，如果explosion源和目标之间有建筑物阻挡，会减少或阻止Damage
- **ExplosiveProjectiles** 确保特定的explosion物正确触发Damage系统

