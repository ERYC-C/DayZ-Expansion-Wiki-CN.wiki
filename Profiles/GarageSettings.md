# 车库配置文件 (GarageSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `6` | 配置文件版本号（不要修改，除非你知道后果）|
| `Enabled` | `1` | 是否启用车库系统及其模块<br>• `0` = 禁用<br>• `1` = 启用 |
| `AllowStoringDEVehicles` | `0` | 是否允许存储由动态 CE 事件生成的载具<br>• `0` = 不允许<br>• `1` = 允许（需先将 events.xml 中的 nominal 和 min 设为 0，否则存储的载具可能重生）|
| **车库模式** | | |
| `GarageMode` | `0` | 车库访问模式<br>• `0` = 领地模式（玩家需要是领地成员/所有者才能在车库点存取载具）<br>• `1` = 个人模式（玩家可在车库接入点无需任何要求存取载具）|
| `GarageStoreMode` | `0` | 存储模式<br>• `0` = 个人模式（只有玩家自己能存储他们的载具）<br>• `1` = 共享模式（所有领地成员都能存储载具，前提是载具所有者是成员）<br>• `2` = 专制模式（只有领地所有者和管理员能存储领地成员的载具）|
| `GarageRetrieveMode` | `0` | 取回模式<br>• `0` = 个人模式（只有玩家自己能取回他们的载具）<br>• `1` = 共享模式（所有领地成员都能取回领地成员存储的载具）<br>• `2` = 专制模式（只有领地所有者和管理员能取回领地成员存储的载具）|
| **存储限制** | | |
| `MaxStorableVehicles` | `2` | 玩家或领地可在虚拟车库存储的最大载具数量<br>具体取决于所选的车库模式 |
| `VehicleSearchRadius` | `20.0` | 车库接入点检测世界载具的最大距离（米）<br>超出此范围的载具不会显示在菜单中 |
| `MaxDistanceFromStoredPosition` | `150.0` | 载具从存储位置的最大距离（米）<br>⚠️ **原wiki没有详细说明** |
| **存储选项** | | |
| `CanStoreWithCargo` | `1` | 是否允许携带货物存储载具<br>• `0` = 不允许<br>• `1` = 允许载具连同其货物物品一起存储<br>注意：载具附件始终默认存储 |
| `UseVirtualStorageForCargo` | `0` | 是否为货物使用虚拟存储<br>• `0` = 禁用（货物转移到世界中的隐藏占位符，`count_in_cargo="1"` 仍生效）<br>• `1` = 启用（货物与载具一起存储在实体存储中）|
| `NeedKeyToStore` | `1` | 是否需要钥匙才能存储载具<br>• `0` = 不需要钥匙<br>• `1` = 需要绑定车钥匙才能存储到车库 |
| **接入点配置** | | |
| `EntityWhitelist` | `["ExpansionParkingMeter"]` | 可用作车库接入点的实体类名列表<br>在此数组中定义的所有实体上都会显示车库操作 |
| **组队功能** | | |
| `EnableGroupFeatures` | `1` | 是否启用组队功能<br>• `0` = 禁用<br>• `1` = 启用（需要加载 Expansion Groups 模组）|
| `GroupStoreMode` | `2` | 组队成员存取权限<br>• `0` = 组队成员只能存储其他组队成员的载具<br>• `1` = 组队成员只能取回其他组队成员的载具<br>• `2` = 组队成员可以存储和取回其他组队成员的载具 |
| **市场功能** | | |
| `EnableMarketFeatures` | `1` | 是否启用市场功能<br>• `0` = 禁用<br>• `1` = 启用（需要加载 Expansion Market 模组）|
| `StorePricePercent` | `5.0` | 存储价格百分比<br>控制存储载具的价格百分比值<br>基础价格始终是市场设置中载具的最高购买价<br>注意：StaticStorePrice 需设为 0 |
| `StaticStorePrice` | `0` | 固定存储价格<br>控制存储载具的固定价格<br>注意：StorePricePercent 需设为 0 |
| **停车计时器升级（Tier）** | | |
| `MaxStorableTier1` | `2` | Tier 1 最大存储数量<br>领地内部署 Expansion Parking Meter 并升级到 Tier 1 时，领地成员可存储的载具数量 |
| `MaxStorableTier2` | `4` | Tier 2 最大存储数量 |
| `MaxStorableTier3` | `6` | Tier 3 最大存储数量 |
| `MaxRangeTier1` | `20.0` | Tier 1 最大检测范围（米）|
| `MaxRangeTier2` | `30.0` | Tier 2 最大检测范围（米）|
| `MaxRangeTier3` | `40.0` | Tier 3 最大检测范围（米）|
| **其他设置** | | |
| `ParkingMeterEnableFlavor` | `1` | 是否启用停车计时器的装饰性变化<br>• `0` = 禁用<br>• `1` = 启用一些不影响游戏玩法的装饰性变化（彩蛋）|

---

### 停车计时器升级系统说明

如果使用领地系统，以下设置可用于控制虚拟车库的升级值：

- 当 `Expansion Parking Meter`（扩展停车计时器）部署在领地内时，可以升级停车计时器
- 根据升级等级，停车计时器接入点的存储容量和/或检测范围会增加
- **Tier 1-3** 表示三个升级等级，每个等级可配置不同的存储数量和检测范围

---

### 完整配置示例

```json
{
    "m_Version": 6,
    "Enabled": 1,
    "AllowStoringDEVehicles": 0,
    "GarageMode": 0,
    "GarageStoreMode": 0,
    "GarageRetrieveMode": 0,
    "MaxStorableVehicles": 2,
    "VehicleSearchRadius": 20.0,
    "MaxDistanceFromStoredPosition": 150.0,
    "CanStoreWithCargo": 1,
    "UseVirtualStorageForCargo": 0,
    "NeedKeyToStore": 1,
    "EntityWhitelist": [
        "ExpansionParkingMeter"
    ],
    "EnableGroupFeatures": 1,
    "GroupStoreMode": 2,
    "EnableMarketFeatures": 1,
    "StorePricePercent": 5.0,
    "StaticStorePrice": 0,
    "MaxStorableTier1": 2,
    "MaxStorableTier2": 4,
    "MaxStorableTier3": 6,
    "MaxRangeTier1": 20.0,
    "MaxRangeTier2": 30.0,
    "MaxRangeTier3": 40.0,
    "ParkingMeterEnableFlavor": 1
}
```

---

### 使用建议

1. **存储 CE 载具**：如果启用 `AllowStoringDEVehicles`，务必修改 `events.xml` 防止载具重生
2. **价格设置**：`StorePricePercent` 和 `StaticStorePrice` 只能使用其中一个（另一个设为 0）
3. **模式选择**：
   - 个人模式适合单人游戏或小型服务器
   - 领地模式适合有组织的团队游戏
   - 专制模式给予领地所有者更多控制权

