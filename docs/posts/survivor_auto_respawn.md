---
category:
  - plugin
  - sourcemod
tag:
  - base
archive: true
---

# 幸存者自动复活 (Survivor Auto Respawn)

## 1. 概述

`survivor_auto_respawn.smx`本插件用于在合作模式（如《求生之路2》）中实现幸存者的自动复活机制。当玩家死亡后，经过一定时间会自动复活，并可根据配置获得指定的武器和装备。插件支持电脑幸存者（Bot）和闲置幸存者（Idle）的自动复活，并可限制复活次数、调整复活时间，以及自定义复活时的装备方案。

## 2. 控制台命令

本插件未注册任何用户或管理员命令，所有功能通过控制台变量（ConVars）进行配置。

## 3. 控制台变量 (ConVars)

| 变量名 | 默认值 | 取值范围 | 说明 |
|--------|--------|----------|------|
| `sar_give_type` | `0` | `0` / `1` / `2` | 复活时给玩家装备的方式：<br> `0` = 不给装备<br> `1` = 根据每个槽位（slot0~4）的设置给予指定武器<br> `2` = 根据当前所有生还者的平均装备质量给予主副武器（仅限主副武器槽） |
| `sar_remove_drop` | `1` | `0` / `1` | 玩家死亡后是否移除掉落的武器。建议启用，避免场景堆积过多武器。`0` = 禁用，`1` = 启用。 |
| `sar_respawn_slot0` | `131071` | 位掩码 | **主武器槽**：指定复活时给予的主武器类型。值为位掩码，常见组合：<br> `0` = 不给<br> `131071` = 所有武器<br> `7` = 微冲类<br> `1560` = 霰弹类<br> `30720` = 狙击类<br> `31` = Tier1 武器<br> `32736` = Tier2 武器<br> `98304` = Tier0 武器 |
| `sar_respawn_slot1` | `131071` | 位掩码 | **副武器槽**：指定复活时给予的副武器类型。值为位掩码，若选中了近战武器且该武器在当前地图未解锁，则自动随机给予一把已解锁的近战武器。 |
| `sar_respawn_slot2` | `0` | `0` / `7` | **投掷物槽**：指定复活时给予的投掷物类型。`0` = 不给，`7` = 所有投掷物（燃烧瓶、土制炸弹、胆汁瓶）。 |
| `sar_respawn_slot3` | `0` | `0` / `15` | **槽位3**：用途未明确（可能为医疗包或药丸等），`0` = 不给，`15` = 所有。 |
| `sar_respawn_slot4` | `0` | `0` / `3` | **槽位4**：用途未明确（可能为肾上腺素或除颤器等），`0` = 不给，`3` = 所有。 |
| `sar_respawn_survivor_bot` | `1` | `0` / `1` | 是否启用电脑幸存者（Bot）的自动复活。`0` = 禁用，`1` = 启用。 |
| `sar_respawn_survivor_daze` | `5` | 整数（秒） | 复活后玩家进入“眩晕”状态的时间（秒），期间无法操作。设置为 `0` 则无眩晕直接行动。 |
| `sar_respawn_survivor_idle` | `1` | `0` / `1` | 是否启用闲置幸存者的自动复活。`0` = 禁用，`1` = 启用。 |
| `sar_respawn_survivor_limit` | `2` | 整数 | 每位玩家在每个回合（地图）内可自动复活的次数上限。 |
| `sar_respawn_survivor_time` | `40` | 整数（秒） | 玩家死亡后到自动复活的默认等待时间。 |
| `sar_respawn_survivor_time_add` | `2` | 整数（秒） | 玩家每次死亡后，复活时间增加的秒数（累加）。 |
| `sar_respawn_survivor_time_max` | `44` | 整数（秒） | 自动复活的最大等待时间。实际等待时间不会超过此值。 |

**修改方法**：  
- 插件会自动在 `cfg/sourcemod/` 目录下生成配置文件 `survivor_auto_respawn.cfg`。  
- 您可以直接编辑该文件，修改后无需重启服务器，执行 `sm plugins reload survivor_auto_respawn` 或等待地图切换即可生效。  
- 也可通过控制台使用 `sm_cvar` 命令实时调整，例如：`sm_cvar sar_respawn_survivor_time 30`。

## 4. 用例

**示例 1**：启用自动复活，每位玩家最多复活 3 次，等待时间 20 秒，每次死亡增加 5 秒  

```sourcepawn
> sm_cvar sar_respawn_survivor_limit 3
> sm_cvar sar_respawn_survivor_time 20
> sm_cvar sar_respawn_survivor_time_add 5
[SM] 复活限制已设置为3次，基础等待20秒，每次死亡增加5秒。
```

**示例 2**：复活时给予所有主副武器，并禁止投掷物  

```sourcepawn
> sm_cvar sar_give_type 1
> sm_cvar sar_respawn_slot0 131071
> sm_cvar sar_respawn_slot1 131071
> sm_cvar sar_respawn_slot2 0
[SM] 复活时将给予全部主副武器，不给予投掷物。
```

**示例 3**：关闭 Bot 自动复活，只复活人类玩家  

```sourcepawn
> sm_cvar sar_respawn_survivor_bot 0
[SM] 电脑幸存者将不再自动复活。
```

## 5. 配置文件说明

插件首次加载时，会在 `cfg/sourcemod/survivor_auto_respawn.cfg` 自动生成配置文件，内容即为上述 ConVars 的默认值。  
您可以根据服务器需求修改该文件。修改后，插件会在下次地图加载或手动重载时应用新配置。

## 6. 参考来源

todo...

<!-- > `SourceMod 官方文档. ConVars[EB/OL]. (2024)[2026-03-31]. https://wiki.alliedmods.net/ConVars_(SourceMod_Scripting).` -->