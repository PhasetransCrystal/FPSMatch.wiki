# 事件参考

FPSMatch 主要通过 Forge EventBus 暴露扩展点。除特别说明外，事件发布在 Forge 总线。

## 注册事件

### `RegisterFPSMapEvent`

服务端启动时发布，用于注册地图类型。

```java
@SubscribeEvent
public static void onMapRegister(RegisterFPSMapEvent event) {
    event.registerGameType("my_mode", MyModeMap::new);
}
```

| 方法 | 说明 |
| --- | --- |
| `registerGameType(String typeName, Function3<ServerLevel, String, AreaData, BaseMap> map)` | 注册地图类型构造器 |

### `RegisterFPSMSaveDataEvent`

服务端启动时发布，用于注册可保存数据类型。

```java
@SubscribeEvent
public static void onDataRegister(RegisterFPSMSaveDataEvent event) {
    event.registerData(MyMap.class, "MyMaps",
            new SaveHolder.Builder<>(MyMap.CODEC)
                    .withLoadHandler(MyMap::load)
                    .withSaveHandler(MyMap::saveAll)
                    .build()
    );
}
```

### `RegisterFPSMCommandEvent`

命令注册时发布，用于扩展 `/fpsm` 命令树。

| 方法 | 说明 |
| --- | --- |
| `addChild(LiteralArgumentBuilder<CommandSourceStack> child)` | 添加根子命令 |
| `getContext()` | 获取命令构建上下文 |
| `getTree()` | 获取当前命令树 |
| `registerHelp(String commandPath, MutableComponent description)` | 注册帮助文本 |
| `registerHelp(String commandPath, String descriptionKey)` | 用语言键注册帮助文本 |
| `registerParameters(String commandPath, String... parameters)` | 注册帮助参数 |

### `RegisterListenerModuleEvent`

用于注册商店监听模块。

```java
@SubscribeEvent
public static void onListenerModuleRegister(RegisterListenerModuleEvent event) {
    event.register(myListenerModule);
}
```

## 地图生命周期事件

所有地图事件都继承 `FPSMapEvent`，可通过 `getMap()` 获取地图实例。

| 事件 | 是否可取消 | 发布时机 |
| --- | --- | --- |
| `FPSMapEvent.StartEvent` | 是 | `BaseMap.start()` |
| `FPSMapEvent.VictoryEvent` | 否 | `BaseMap.victory()` |
| `FPSMapEvent.ClearEvent` | 是 | `BaseMap.cleanupMap()` |
| `FPSMapEvent.ResetEvent` | 否 | `BaseMap.reset()` |
| `FPSMapEvent.ReloadEvent` | 是 | 地图重载 |
| `FPSMapEvent.LoadEvent` | 否 | 地图加载 |

### `VictoryEvent`

胜利事件会自动构建计分板快照和队伍汇总。

| 方法 | 说明 |
| --- | --- |
| `getScoreboard()` | 获取按分数、击杀、伤害排序的玩家快照 |
| `getPlayerScoreSnapshot(UUID player)` | 获取指定玩家快照 |
| `getTeamSummaries()` | 获取队伍汇总 |
| `getTeamSummary(String teamName)` | 获取指定队伍汇总 |

玩家快照字段：

| 字段 | 说明 |
| --- | --- |
| `player` | 玩家 UUID |
| `name` | 玩家显示名 |
| `team` | 队伍名 |
| `scores` | 分数 |
| `kills` | 击杀 |
| `deaths` | 死亡 |
| `assists` | 助攻 |
| `damage` | 伤害 |
| `headshotRate` | 爆头率 |

队伍汇总字段：

| 字段 | 说明 |
| --- | --- |
| `team` | 队伍名 |
| `roundScores` | 队伍回合分 |
| `playerCount` | 玩家数 |
| `totalPlayerScores` | 玩家总分 |
| `totalKills` | 总击杀 |
| `totalDeaths` | 总死亡 |
| `totalAssists` | 总助攻 |
| `totalDamage` | 总伤害 |
| `averageHeadshotRate` | 平均爆头率 |

## 玩家对局事件

玩家事件继承 `FPSMapEvent.PlayerEvent`，可通过 `getMap()` 获取地图，通过 `getPlayer()` 获取玩家。

| 事件 | 是否可取消 | 说明 |
| --- | --- | --- |
| `JoinEvent` | 是 | 玩家加入地图 |
| `LeaveEvent` | 是 | 玩家离开地图 |
| `HurtEvent` | 是 | 对局内玩家受伤 |
| `DeathEvent` | 是 | 对局内玩家死亡 |
| `KillEvent` | 否 | 对局内击杀完成 |
| `KillRecordEvent` | 是 | 击杀记录写入前 |
| `LoggedInEvent` | 否 | 对局玩家上线 |
| `LoggedOutEvent` | 是 | 对局玩家下线 |
| `PickupEvent` | 是 | 对局玩家拾取物品 |
| `TossEvent` | 是 | 对局玩家丢出物品 |
| `ChatEvent` | 是 | 对局玩家聊天 |

死亡相关事件由 FPSMatch 死亡管线统一调度。管线会取消原版死亡，在 tick 末尾统一结算，并尝试从 TaCZ 的枪械击杀事件补全爆头、穿墙、穿烟、开镜等信息。

## 队伍事件

### `FPSMTeamEvent.JoinEvent`

玩家加入队伍时发布，可取消。

| 方法 | 说明 |
| --- | --- |
| `getTeam()` | 获取队伍 |
| `getPlayer()` | 获取玩家 |

### `FPSMTeamEvent.LeaveEvent`

玩家离开队伍时发布，可取消。

| 方法 | 说明 |
| --- | --- |
| `getTeam()` | 获取队伍 |
| `getPlayer()` | 获取玩家 |

## 商店事件

### `FPSMShopEvent.DataInit`

玩家商店数据初始化前发布，可用于调整初始金钱或读取默认槽位。

| 方法 | 说明 |
| --- | --- |
| `getPlayer()` | 玩家 UUID |
| `getMoney()` | 当前初始金钱 |
| `setMoney(int money)` | 修改初始金钱 |
| `getDefaultShopData()` | 默认商店槽位 |

## KubeJS 事件桥

如果安装 KubeJS，FPSMatch 暴露 `FPSMatchEvents` 事件组。

| 事件 | 说明 |
| --- | --- |
| `mapStart` | 地图开始 |
| `mapVictory` | 地图胜利 |
| `mapClear` | 地图清理 |
| `mapReset` | 地图重置 |
| `playerJoin` | 玩家加入地图 |
| `playerLeave` | 玩家离开地图 |
| `playerHurt` | 玩家受伤 |
| `playerDeath` | 玩家死亡 |
| `playerKill` | 玩家击杀 |
| `playerLoggedIn` | 对局玩家上线 |
| `playerLoggedOut` | 对局玩家下线 |
| `teamJoin` | 玩家加入队伍 |
| `teamLeave` | 玩家离开队伍 |

## Bukkit 事件桥

在 Bukkit/Mohist 环境中，FPSMatch 会把部分 Forge 事件桥接到 Bukkit：

| Bukkit 事件 | 来源 |
| --- | --- |
| `BukkitPlayerKillOnMapEvent` | `FPSMapEvent.PlayerEvent.KillEvent` |
| `BukkitGameWinnerEvent` | `FPSMapEvent.VictoryEvent` |
