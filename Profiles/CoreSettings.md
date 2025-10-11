# 核心配置文件 (CoreSettings.json)

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| **基础配置** | | |
| `m_Version` | `8` | 配置文件版本号（不要修改，除非你知道后果）|
| **性能与优化** | | |
| `ServerUpdateRateLimit` | `0` | 服务器更新速率限制<br>• `0` = 无限制<br>⚠️ **原wiki没有说明** |
| `FixCELifetime` | `0` | 修复 CE（Central Economy）生命周期<br>• `0` = 禁用<br>• `1` = 启用<br>⚠️ **原wiki没有说明** |
| `EnableInventoryCargoTidy` | `0` | 是否启用物品栏货物整理<br>• `0` = 禁用<br>• `1` = 启用自动整理功能<br>⚠️ **原wiki没有说明** |

---

### 完整配置示例

```json
{
    "m_Version": 8,
    "ServerUpdateRateLimit": 0,
    "FixCELifetime": 0,
    "EnableInventoryCargoTidy": 0
}
```

---

**注意**：此配置文件为核心设置，原官方wiki暂无详细文档。以上说明根据配置项名称推测，建议谨慎修改。

