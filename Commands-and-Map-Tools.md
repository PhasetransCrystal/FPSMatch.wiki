# 命令与地图制作

FPSMatch 的主命令是 `/fpsm`，默认需要权限等级 2。

## 帮助命令

```text
/fpsm help
/fpsm help toggle <hash>
```

`/fpsm help` 会显示 FPSMatch 已注册命令树。能力命令和外部扩展命令如果接入了 `FPSMHelpManager`，也会显示在帮助树中。

## 创建地图

```text
/fpsm map create <gameType> <mapName> <from> <to>
```

| 参数 | 说明 |
| --- | --- |
| `gameType` | 已通过 `RegisterFPSMapEvent` 注册的地图类型 |
| `mapName` | 地图实例名称，同一类型下不可重复 |
| `from` | 地图区域第一个角点 |
| `to` | 地图区域第二个角点 |

示例：

```text
/fpsm map create cs dust2 ~ ~ ~ ~100 ~30 ~100
```

## 调试地图

```text
/fpsm map modify <gameType> <mapName> debug <action>
```

| action | 行为 |
| --- | --- |
| `start` | 调用 `BaseMap.start()` |
| `reset` | 调用 `BaseMap.reset()` |
| `new_round` | 调用 `BaseMap.startNewRound()` |
| `cleanup` | 调用 `BaseMap.cleanupMap()` |
| `switch` | 切换地图调试模式 |

示例：

```text
/fpsm map modify cs dust2 debug start
```

## 玩家加入/离开地图

```text
/fpsm map modify <gameType> <mapName> team join [targets]
/fpsm map modify <gameType> <mapName> team leave [targets]
```

如果不传 `targets`，默认操作命令执行者。

示例：

```text
/fpsm map modify cs dust2 team join @a
/fpsm map modify cs dust2 team leave @s
```

## 队伍玩家操作

```text
/fpsm map modify <gameType> <mapName> team teams <teamName> players <targets> <action>
```

`teamName` 来自地图中的队伍名称，例如 `ct`、`t`、`red`、`blue`。

旁观队伍路径：

```text
/fpsm map modify <gameType> <mapName> team teams spectator players <targets> <action>
```

## 地图配置项

```text
/fpsm map modify <gameType> <mapName> settings list
/fpsm map modify <gameType> <mapName> settings get <setting>
/fpsm map modify <gameType> <mapName> settings set <setting> <value>
/fpsm map modify <gameType> <mapName> settings save
/fpsm map modify <gameType> <mapName> settings load
```

配置项来自 `BaseMap.addSetting(...)`。内置配置包括：

| 配置 | 默认值 | 说明 |
| --- | --- | --- |
| `minAssistDamageRatio` | `0.25` | 助攻判定所需伤害比例 |
| `allowJoinInProgress` | `true` | 是否允许对局中途加入 |

子类可以继续添加配置，例如 BlockOffensive 的 `CSMap` 添加了 `autoStart`、`allowFriendlyFire`、`magazineMode`、队伍人数限制和击杀经济配置。

## 地图能力命令

```text
/fpsm map modify <gameType> <mapName> capability <capabilityCommand>
```

只有注册了命令工厂的 `MapCapability` 会出现在这里。

## 队伍能力命令

```text
/fpsm map modify <gameType> <mapName> team teams <teamName> capability <capabilityCommand>
```

只有注册了命令工厂的 `TeamCapability` 会出现在这里。

## 地图制作流程建议

1. 用 `/fpsm map create` 创建地图区域。
2. 用地图工具或能力命令配置队伍出生点。
3. 用 `settings set` 调整地图参数。
4. 用 `debug start` 测试启动流程。
5. 用 `debug new_round` 测试回合流程。
6. 用 `debug cleanup` 检查清理逻辑。
7. 用 `settings save` 保存配置。
8. 重启服务端确认 `RegisterFPSMSaveDataEvent` 注册的数据可被读取。
