# 载具配置文件设置 (VehicleSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `21` | 配置文件版本号（不要修改，除非你知道后果）|
| `VehicleSync` | `0` | 未使用（忽略此项）|
| **车辆钥匙与锁定系统** | | |
| `VehicleRequireKeyToStart` | `1` | 启动引擎是否需要钥匙<br>• `0` = 不需要钥匙<br>• `1` = 需要钥匙在玩家或车辆物品栏中<br>• `2` = 需手持钥匙 |
| `VehicleRequireAllDoors` | `1` | 锁车是否需要所有车门<br>• `0` = 不需要<br>• `1` = 需要所有车门完好 |
| `VehicleLockedAllowInventoryAccess` | `0` | 车辆上锁时是否允许访问库存<br>• `0` = 不允许，必须解锁<br>• `1` = 上锁也能访问库存 |
| `VehicleLockedAllowInventoryAccessWithoutDoors` | `1` | 没有车门时是否允许访问库存<br>• `1` = 即使无门也可访问库存（即总是可访问）|
| **万能钥匙系统** | | |
| `MasterKeyPairingMode` | `2` | 万能钥匙模式<br>• `-1` = 无限使用<br>• `0` = 禁用万能钥匙系统<br>• `1` = 使用次数有限，用完变普通钥匙<br>• `2` = 可用电子维修包/磨钥器修复次数<br>• `3` = 只能用磨钥器修复 |
| `MasterKeyUses` | `2` | 万能钥匙可用于配对未绑定钥匙的次数 |
| **撬锁系统** | | |
| `CanPickLock` | `0` | 是否允许撬锁<br>• `0` = 禁用<br>• `1` = 允许撬锁 |
| `PickLockTools` | `["Lockpick"]` | 可用于撬锁的工具列表 |
| `PickLockChancePercent` | `40.0` | 撬锁成功概率（百分比）|
| `PickLockTimeSeconds` | `120` | 撬锁所需时间（秒）|
| `PickLockToolDamagePercent` | `10.0` | 撬锁完成后工具损坏百分比 |
| **更换车锁系统** | | |
| `CanChangeLock` | `0` | 是否允许更换车辆锁（重新配钥匙）<br>• `0` = 禁用<br>• `1` = 允许 |
| `ChangeLockTools` | `["Screwdriver"]` | 可用于更换锁的工具列表 |
| `ChangeLockTimeSeconds` | `120` | 更换锁所需时间（秒）|
| `ChangeLockToolDamagePercent` | `10.0` | 更换锁后工具损坏百分比 |
| **直升机相关设置** | | |
| `EnableWindAerodynamics` | `0` | 直升机风模拟<br>• `0` = 关闭<br>• `1` = 启用风力影响 |
| `EnableTailRotorDamage` | `1` | 尾桨是否可损坏<br>• `0` = 不能损坏<br>• `1` = 可损坏，坏后几乎无法飞行 |
| `EnableHelicopterExplosions` | `1` | 直升机能否爆炸 |
| **车辆伤害与碰撞** | | |
| `Towing` | `1` | 拖车功能<br>• `0` = 禁用<br>• `1` = 允许车辆拖车辆，直升机拖任意载具 |
| `DisableVehicleDamage` | `0` | 车辆是否无敌<br>• `0` = 正常受伤害<br>• `1` = 无敌（碰撞 + 防弹）|
| `VehicleCrewDamageMultiplier` | `1.0` | 撞击时乘员伤害倍率 |
| `VehicleSpeedDamageMultiplier` | `1.0` | 车速导致的车体伤害倍率 |
| `VehicleRoadKillDamageMultiplier` | `1.0` | 碾压行人伤害倍率 |
| `CollisionDamageIfEngineOff` | `0` | 引擎关闭时是否受碰撞伤害 |
| `CollisionDamageMinSpeedKmh` | `30.0` | 碰撞生效的最低速度 (km/h) |
| `DesyncInvulnerabilityTimeoutSeconds` | `3.0` | 反同步问题的短暂无敌时间（秒）|
| **其他车辆功能** | | |
| `PlacePlayerOnGroundOnReconnectInVehicle` | `2` | 玩家断线/服务器重启后是否放到地面<br>• `0` = 不放<br>• `1` = 总是放地面<br>• `2` = 仅服务器重启时放地面 |
| `RevvingOverMaxRPMRuinsEngineInstantly` | `0` | 超红线转速是否立即损坏引擎（原版=1）|
| `VehicleDropsRuinedDoors` | `1` | 车门损坏是否掉落到地面 |
| `ExplodingVehicleDropsAttachments` | `1` | 车辆爆炸是否掉落附件 |
| `DamagedEngineStartupChancePercent` | `100.0` | 引擎受损时启动概率（百分比）|
| `FuelConsumptionPercent` | `100.0` | 燃油消耗倍率（百分比）|
| `ShowVehicleOwners` | `0` | 是否显示车辆所有者 |
| **车辆覆盖系统** | | |
| `EnableVehicleCovers` | `1` | 是否允许用迷彩网覆盖车辆（隐藏物理，提高性能）|
| `AllowCoveringDEVehicles` | `0` | 是否允许覆盖 CE 刷新的车辆（需先将其从 events.xml 移除）|
| `CanCoverWithCargo` | `1` | 覆盖车辆时是否允许车辆内有物品 |
| `UseVirtualStorageForCoverCargo` | `0` | 覆盖时移除物品并保存到虚拟存储（提高性能）|
| `VehicleAutoCoverTimeSeconds` | `0.0` | 无驾驶员/未启动多久后自动覆盖（秒，0=禁用）|
| `VehicleAutoCoverRequireCamonet` | `0` | 自动覆盖是否必须安装迷彩网 |
| `EnableAutoCoveringDEVehicles` | `0` | 是否自动覆盖 CE 刷新的车辆 |
| **CFTools 地图图标设置** | | |
| `CFToolsHeliCoverIconName` | `"helicopter"` | CFTools 地图图标：直升机 |
| `CFToolsBoatCoverIconName` | `"ship"` | CFTools 地图图标：船 |
| `CFToolsCarCoverIconName` | `"car"` | CFTools 地图图标：汽车 |

## 车辆锁复杂度配置

`VehiclesConfig` 数组用于自定义各车辆的锁复杂度，影响撬锁成功率。值越高，撬锁越难。

| 车辆类名 | 锁复杂度 | 备注 |
|---------|---------|------|
| `ExpansionUAZCargoRoofless` | `1.0` | 敞篷 UAZ |
| `ExpansionUAZ` | `1.0` | UAZ 吉普车 |
| `ExpansionBus` | `1.5` | 巴士 |
| `ExpansionVodnik` | `2.0` | 装甲车 |
| `ExpansionUtilityBoat` | `1.25` | 工具船 |
| `ExpansionZodiacBoat` | `0.5` | 橡皮艇 |
| `ExpansionLHD` | `100.0` | 极高，几乎无法撬锁 |
| `ExpansionMerlin` | `4.0` | 梅林直升机 |
| `ExpansionMh6` | `3.0` | MH-6 直升机 |
| `ExpansionUh1h` | `2.5` | UH-1H 直升机 |

---

### 完整配置示例

```json
{
    "m_Version": 21,
    "VehicleSync": 0,
    "VehicleRequireKeyToStart": 1,
    "VehicleRequireAllDoors": 1,
    "VehicleLockedAllowInventoryAccess": 0,
    "VehicleLockedAllowInventoryAccessWithoutDoors": 1,
    "MasterKeyPairingMode": 2,
    "MasterKeyUses": 2,
    "CanPickLock": 0,
    "PickLockTools": [
        "Lockpick"
    ],
    "PickLockChancePercent": 40.0,
    "PickLockTimeSeconds": 120,
    "PickLockToolDamagePercent": 10.0,
    "EnableWindAerodynamics": 0,
    "EnableTailRotorDamage": 1,
    "Towing": 1,
    "EnableHelicopterExplosions": 1,
    "DisableVehicleDamage": 0,
    "VehicleCrewDamageMultiplier": 1.0,
    "VehicleSpeedDamageMultiplier": 1.0,
    "VehicleRoadKillDamageMultiplier": 1.0,
    "CollisionDamageIfEngineOff": 0,
    "CollisionDamageMinSpeedKmh": 30.0,
    "CanChangeLock": 0,
    "ChangeLockTools": [
        "Screwdriver"
    ],
    "ChangeLockTimeSeconds": 120,
    "ChangeLockToolDamagePercent": 10.0,
    "PlacePlayerOnGroundOnReconnectInVehicle": 2,
    "RevvingOverMaxRPMRuinsEngineInstantly": 0,
    "VehicleDropsRuinedDoors": 1,
    "ExplodingVehicleDropsAttachments": 1,
    "DesyncInvulnerabilityTimeoutSeconds": 3.0,
    "DamagedEngineStartupChancePercent": 100.0,
    "FuelConsumptionPercent": 100.0,
    "EnableVehicleCovers": 1,
    "AllowCoveringDEVehicles": 0,
    "CanCoverWithCargo": 1,
    "UseVirtualStorageForCoverCargo": 0,
    "VehicleAutoCoverTimeSeconds": 0.0,
    "VehicleAutoCoverRequireCamonet": 0,
    "EnableAutoCoveringDEVehicles": 0,
    "CFToolsHeliCoverIconName": "helicopter",
    "CFToolsBoatCoverIconName": "ship",
    "CFToolsCarCoverIconName": "car",
    "ShowVehicleOwners": 0,
    "VehiclesConfig": [
        {
            "ClassName": "ExpansionUAZCargoRoofless",
            "LockComplexity": 1.0
        },
        {
            "ClassName": "ExpansionUAZ",
            "LockComplexity": 1.0
        },
        {
            "ClassName": "ExpansionBus",
            "LockComplexity": 1.5
        },
        {
            "ClassName": "ExpansionVodnik",
            "LockComplexity": 2.0
        },
        {
            "ClassName": "ExpansionUtilityBoat",
            "LockComplexity": 1.25
        },
        {
            "ClassName": "ExpansionZodiacBoat",
            "LockComplexity": 0.5
        },
        {
            "ClassName": "ExpansionLHD",
            "LockComplexity": 100.0
        },
        {
            "ClassName": "ExpansionMerlin",
            "LockComplexity": 4.0
        },
        {
            "ClassName": "ExpansionMh6",
            "LockComplexity": 3.0
        },
        {
            "ClassName": "ExpansionUh1h",
            "LockComplexity": 2.5
        }
    ]
}
```

