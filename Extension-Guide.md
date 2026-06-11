# 扩展指南

本文按常见扩展目标说明如何接入 FPSMatch。

## 新增玩法地图

自定义玩法地图的主入口是 `BaseMap`。

### 必须实现

| 方法 | 作用 |
| --- | --- |
| `getGameType()` | 返回地图类型 ID，必须和注册事件中的类型一致 |
| `victoryGoal()` | 每 tick 检查胜利条件 |

### 常用覆盖点

| 方法 | 作用 |
| --- | --- |
| `tick()` | 地图每 tick 逻辑 |
| `syncToClient()` | 同步 HUD、计分板、地图状态等客户端数据 |
| `start()` | 启动对局 |
| `startNewRound()` | 回合制玩法的新回合入口 |
| `handleDeath(DeathContext context)` | 处理玩家死亡和击杀数据 |
| `cleanupMap()` | 清理投掷物、掉落物、临时方块或实体 |
| `reset()` | 重置地图状态 |
| `resolveDeathItem(ServerPlayer attacker, DamageSource source)` | 自定义死亡武器解析 |

### 注册类型

```java
@SubscribeEvent
public static void onMapRegister(RegisterFPSMapEvent event) {
    event.registerGameType("my_mode", MyModeMap::new);
}
```

`RegisterFPSMapEvent` 在服务端启动时发布。注册后的类型可被 `/fpsm map create` 使用。

## 新增地图能力

地图能力适合承载可以复用的地图级功能，例如结束后传送、爆破模式状态、地图级投票、区域规则等。

实现一个 `MapCapability` 子类，然后注册到 `FPSMCapabilityManager`。

```java
public class MyMapCapability extends MapCapability {
    public MyMapCapability(BaseMap map) {
        super(map);
    }

    public static void register() {
        FPSMCapabilityManager.register(
                FPSMCapabilityManager.CapabilityType.MAP,
                MyMapCapability.class,
                MyMapCapability::new
        );
    }
}
```

如果能力需要默认挂载到每个地图，可让 factory 的 `isOriginal()` 返回 `true`。

## 新增队伍能力

队伍能力适合承载队伍级功能，例如出生点、商店、暂停、开局装备、经济补偿、换边限制等。

```java
public class MyTeamCapability extends TeamCapability {
    public MyTeamCapability(BaseTeam team) {
        super(team);
    }

    public static void register() {
        FPSMCapabilityManager.register(
                FPSMCapabilityManager.CapabilityType.TEAM,
                MyTeamCapability.class,
                MyTeamCapability::new
        );
    }
}
```

把能力挂到队伍数据：

```java
this.addTeam(TeamData.of("red", 5, List.of(MyTeamCapability.class)));
```

## 能力生命周期

| 方法 | 调用时机 |
| --- | --- |
| `init()` | 能力加入 holder 时 |
| `tick()` | holder 每 tick 更新时 |
| `reset()` | holder 重置时 |
| `destroy()` | 能力移除或销毁时 |
| `isImmutable()` | 返回 `true` 可阻止从 CapabilityMap 移除 |

## 能力同步

实现 `FPSMCapability.CapabilitySynchronizable` 可同步整个能力：

| 方法 | 说明 |
| --- | --- |
| `isDirty()` | 返回是否需要同步 |
| `writeToBuf(FriendlyByteBuf buf)` | 写入网络数据 |
| `readFromBuf(FriendlyByteBuf buf)` | 从网络数据恢复 |

实现 `FPSMCapability.DataSynchronizable` 可提供自定义同步入口：

| 方法 | 说明 |
| --- | --- |
| `sync()` | 同步给默认目标 |
| `sync(Player player)` | 同步给指定玩家 |

## 能力持久化

实现 `FPSMCapability.Savable<T>` 可让能力数据以 `Codec<T>` 编码为 JSON。

| 方法 | 说明 |
| --- | --- |
| `getName()` | 存档字段名 |
| `codec()` | 数据 Codec |
| `write(T value)` | 写入运行时状态 |
| `read()` | 读取运行时状态 |

## 新增能力命令

能力 factory 可返回 `FPSMCapability.Factory.Command`。FPSMatch 会自动把命令挂到地图或队伍的 `capability` 分支。

地图能力命令路径：

```text
/fpsm map modify <gameType> <mapName> capability <capCommand>
```

队伍能力命令路径：

```text
/fpsm map modify <gameType> <mapName> team teams <teamName> capability <capCommand>
```

## 新增普通命令

监听 `RegisterFPSMCommandEvent`，向 `/fpsm` 根节点添加子命令。

```java
@SubscribeEvent
public static void onCommandRegister(RegisterFPSMCommandEvent event) {
    event.addChild(Commands.literal("my_command")
            .executes(context -> {
                context.getSource().sendSuccess(() -> Component.literal("ok"), false);
                return 1;
            }));
    event.registerHelp("fpsm my_command", "commands.example.my_command.help");
}
```

## 新增网络包

FPSMatch 的网络包注册器通过反射检查 packet 类。每个 packet 必须提供：

| 方法 | 要求 |
| --- | --- |
| `static encode(PacketType packet, FriendlyByteBuf buf)` | 静态编码方法 |
| `static decode(FriendlyByteBuf buf)` | 静态解码方法，返回当前 packet 类型 |
| `handle(Supplier<NetworkEvent.Context> context)` | 实例处理方法 |

S2C packet 类不要直接引用 client-only 类型。客户端执行逻辑应通过 `ClientPacketExecutor` 和 `ClientPacketRegistry` 分发。

发送辅助方法：

```java
FPSMatch.sendToPlayer(serverPlayer, packet);
FPSMatch.sendToServer(packet);
FPSMatch.sendTo(player, packet);
```

## 新增商店类型

商店类型通常是实现 `INamedType` 的枚举。每个枚举项返回默认 `ShopSlot` 列表。

```java
public enum MyShopType implements INamedType {
    RIFLE,
    GRENADE;

    @Override
    public String getName() {
        return name().toLowerCase(Locale.ROOT);
    }

    @Override
    public ArrayList<ShopSlot> defaultSlots() {
        return new ArrayList<>();
    }
}
```

注册和创建：

```java
FPSMShop.registerShopType("my_shop", MyShopType.class);
FPSMShop<MyShopType> shop = FPSMShop.create(MyShopType.class, "red", 800);
```

## 新增存档数据

监听 `RegisterFPSMSaveDataEvent`：

```java
@SubscribeEvent
public static void onDataRegister(RegisterFPSMSaveDataEvent event) {
    event.registerData(MyData.class, "MyData",
            new SaveHolder.Builder<>(MyData.CODEC)
                    .withLoadHandler(MyData::load)
                    .withSaveHandler(MyData::save)
                    .build()
    );
}
```

服务端启动时，FPSMatch 会发布注册事件并读取所有已注册数据；服务端停止时会保存所有数据。
