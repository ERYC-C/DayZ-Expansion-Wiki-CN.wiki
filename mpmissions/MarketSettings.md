# 市场配置文件 (MarketSettings.json)

**注意**：此文件位于 `mpmissions\dayzOffline.<地图名>\expansion\settings\` 文件夹中，是**地图特定**的配置。

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `17` | 配置文件版本号（不要修改，除非你知道后果）|
| **市场系统开关** | | |
| `MarketSystemEnabled` | `1` | 是否启用市场系统<br>• `0` = 禁用市场系统<br>• `1` = 启用市场系统 |
| **ATM 系统** | | |
| `ATMSystemEnabled` | `1` | 是否启用 ATM 保险柜<br>• `0` = 禁用 ATM 保险柜<br>• `1` = 启用 ATM 保险柜 |
| `MaxDepositMoney` | `100000` | 玩家在 ATM 保险柜中存款的最大金额 |
| `DefaultDepositMoney` | `10000` | 玩家首次加入服务器时获得的默认存款 |
| `ATMPlayerTransferEnabled` | `1` | 是否启用 ATM 玩家转账<br>• `0` = 禁用玩家之间的转账<br>• `1` = 启用玩家之间的转账 |
| `ATMPartyLockerEnabled` | `1` | 是否启用 ATM 队伍账户<br>• `0` = 禁用队伍账户/存款<br>• `1` = 启用队伍账户/存款 |
| `MaxPartyDepositMoney` | `100000` | 队伍账户存款的最大金额 |
| `UseWholeMapForATMPlayerList` | `0` | ATM 玩家列表是否使用全地图<br>• `0` = 仅显示附近玩家<br>• `1` = 显示整个地图的所有玩家<br>⚠️ **原wiki没有详细说明** |
| **市场定价** | | |
| `SellPricePercent` | `75.0` | 全局出售价格百分比<br>控制所有市场物品的全局出售价格差异<br>默认：75% 的购买价格<br>注意：可在交易区或单个物品中单独覆盖此值 |
| **货币设置** | | |
| `CurrencyIcon` | `"DayZExpansion/Core/GUI/icons/misc/coinstack2_64x64.edds"` | 货币图标路径<br>市场菜单中使用的货币图标 |
| `Currencies` | `["expansionbanknotehryvnia"]` | 货币列表<br>可存储在 ATM 玩家银行账户中的货币类名数组 |
| **载具相关** | | |
| `VehicleKeys` | `["ExpansionCarKey"]` | 载具钥匙列表<br>⚠️ **原wiki没有详细说明** |
| `MaxVehicleDistanceToTrader` | `120.0` | 普通载具到商人的最大距离（米）<br>玩家拥有或驾驶过的普通尺寸载具（汽车/直升机/船）显示在载具商人处可出售的最大距离，也是载具生成区的最大距离 |
| `MaxLargeVehicleDistanceToTrader` | `744.0` | 大型载具到商人的最大距离（米）<br>大型载具（如航母）的最大距离 |
| `LargeVehicles` | `["expansionlhd"]` | 大型载具列表<br>应使用 MaxLargeVehicleDistanceToTrader 而不是 MaxVehicleDistanceToTrader 的载具类名数组 |
| `MaxSZVehicleParkingTime` | `1800.0` | 安全区载具停放时间（秒）<br>默认：1800 秒 = 30 分钟<br>⚠️ **原wiki没有详细说明** |
| `SZVehicleParkingTicketFine` | `0` | 安全区违规停车罚款<br>⚠️ **原wiki没有详细说明** |
| `SZVehicleParkingFineUseKey` | `1` | 违规停车罚款是否使用钥匙<br>⚠️ **原wiki没有详细说明** |
| **载具生成位置** | | |
| `LandSpawnPositions` | `[数组]` | 陆地载具生成位置数组<br>需要至少一个条目在载具商人 MaxVehicleDistanceToTrader 半径内<br>具体配置见下方 JSON 示例 |
| `AirSpawnPositions` | `[数组]` | 空中载具生成位置数组<br>需要至少一个条目在载具商人半径内<br>具体配置见下方 JSON 示例 |
| `WaterSpawnPositions` | `[数组]` | 水上载具生成位置数组<br>需要至少一个条目在载具商人半径内<br>具体配置见下方 JSON 示例 |
| `TrainSpawnPositions` | `[]` | 火车生成位置数组<br>⚠️ **原wiki没有详细说明** |
| **其他设置** | | |
| `NetworkCategories` | `[]` | 网络类别<br>仅供内部使用，自动生成，不要修改（修改后会被覆盖）|
| `NetworkBatchSize` | `100` | 网络批处理大小<br>⚠️ **原wiki没有详细说明** |
| `DisallowUnpersisted` | `0` | 是否禁止未持久化物品<br>⚠️ **原wiki没有详细说明** |
| `DisableClientSellTransactionDetails` | `0` | 是否禁用客户端出售交易详情<br>⚠️ **原wiki没有详细说明** |
| **市场菜单颜色** | | |
| `MarketMenuColors` | `{对象}` | 市场菜单颜色配置对象<br>自定义市场菜单的样式和颜色<br>格式：十六进制 RRGGBBAA 或 RGBA<br>_（包含 20+ 个颜色配置项，此处省略，见 JSON 配置）_|

---

## 载具生成位置配置示例

```json
"LandSpawnPositions": [
    {
        "Position": [11903.40, 140.0, 12455.10],  // 生成位置 [X, Y, Z]
        "Orientation": [24.0, 0.0, 0.0]           // 朝向 [Yaw, Pitch, Roll]
    },
    {
        "Position": [1145.0, 6.0, 2405.0],
        "Orientation": [0.0, 0.0, 0.0]
    }
]
```

```json
"AirSpawnPositions": [
    {
        "Position": [12178.90, 140.0, 12638.40],
        "Orientation": [-157.20, 0.0, 0.0]
    }
]
```

```json
"WaterSpawnPositions": [
    {
        "Position": [1759.0, 0.0, 1994.0],
        "Orientation": [0.0, 0.0, 0.0]
    }
]
```

**说明**：
- 生成位置必须在对应的载具商人的距离范围内
- 陆地载具使用 `LandSpawnPositions`
- 直升机等空中载具使用 `AirSpawnPositions`
- 船只使用 `WaterSpawnPositions`

---

### 完整配置示例（简化）

```json
{
    "m_Version": 17,
    "MarketSystemEnabled": 1,
    "NetworkCategories": [],
    "CurrencyIcon": "DayZExpansion/Core/GUI/icons/misc/coinstack2_64x64.edds",
    "ATMSystemEnabled": 1,
    "MaxDepositMoney": 100000,
    "DefaultDepositMoney": 10000,
    "ATMPlayerTransferEnabled": 1,
    "ATMPartyLockerEnabled": 1,
    "MaxPartyDepositMoney": 100000,
    "UseWholeMapForATMPlayerList": 0,
    "SellPricePercent": 75.0,
    "NetworkBatchSize": 100,
    "MaxVehicleDistanceToTrader": 120.0,
    "MaxLargeVehicleDistanceToTrader": 744.0,
    "LargeVehicles": ["expansionlhd"],
    "LandSpawnPositions": [ /* ... */ ],
    "AirSpawnPositions": [ /* ... */ ],
    "WaterSpawnPositions": [ /* ... */ ],
    "MarketMenuColors": { /* ... */ },
    "Currencies": ["expansionbanknotehryvnia"],
    "VehicleKeys": ["ExpansionCarKey"],
    "MaxSZVehicleParkingTime": 1800.0,
    "SZVehicleParkingTicketFine": 0,
    "SZVehicleParkingFineUseKey": 1,
    "TrainSpawnPositions": [],
    "DisallowUnpersisted": 0,
    "DisableClientSellTransactionDetails": 0
}
```

---

### 使用建议

1. **初始资金**：根据服务器经济调整 `DefaultDepositMoney`（5000-50000）
2. **出售价格**：`SellPricePercent` 设为 50-75% 保持经济平衡
3. **载具生成**：在每个载具商人附近设置足够的生成位置
4. **货币**：可以添加多种货币（金条、银条等）
5. **ATM 功能**：启用转账和队伍账户方便玩家交易

---

**参考资料**：
- [市场系统概述](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-The-Market-System)
- [通用市场设置](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-General-Market-Settings)
- [官方示例文件](https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/dayzoffline.example/expansion/settings/MarketSettings.json)

