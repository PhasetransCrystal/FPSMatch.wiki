# 从零开始：开发者教程

本文面向想基于 FPSMatch 开发新竞技 FPS 玩法的开发者。你不需要先理解 FPSMatch 全部源码，但需要熟悉 Forge 1.20.1、Java 21、Gradle 和 Minecraft 服务端/客户端分离模型。

## 1. 环境准备

安装以下工具：

| 工具 | 要求 |
| --- | --- |
| JDK | Java 21 |
| IDE | IntelliJ IDEA 或 Eclipse |
| Gradle | 使用项目自带 wrapper 即可 |
| Minecraft | 1.20.1 |
| Forge | 47.3.11 |

FPSMatch 自身使用 `net.neoforged.moddev.legacyforge` 构建，开发运行任务由 `legacyForge.runs` 提供。

## 2. 获取 FPSMatch 源码

```bash
git clone https://github.com/SSOrangeCATY/FPSMatch.git
cd FPSMatch
```

如果你是在 BlockOffensive 工作区中开发，FPSMatch 位于：

```text
FPSMatch/
```

## 3. 导入 IDE

### IntelliJ IDEA

1. 选择 `Open`。
2. 打开 `FPSMatch` 目录。
3. 等待 Gradle 同步完成。
4. 使用 Gradle 面板运行 `runClient`、`runServer`、`runGameTestServer` 或 `runData`。

### Eclipse

仓库包含 `.eclipse/configurations` 下的启动配置，可用于客户端、服务端、数据生成和测试服务端。

## 4. 本地运行

在 FPSMatch 根目录运行：

```bash
./gradlew runClient
```

Windows PowerShell 可运行：

```powershell
.\gradlew.bat runClient
```

常用任务：

| 任务 | 用途 |
| --- | --- |
| `runClient` | 启动开发客户端 |
| `runServer` | 启动开发服务端，自动带 `--nogui` |
| `runGameTestServer` | 启动 GameTest 服务端 |
| `runData` | 运行数据生成 |
| `build` | 编译并打包 jar |
| `sourcesJar` | 打包源码 jar |

## 5. 在自己的模组中依赖 FPSMatch

FPSMatch 可从 Modrinth Maven 或 CurseForge Maven 拉取。

### Modrinth Maven

```gradle
repositories {
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
    }
}

dependencies {
    modImplementation "maven.modrinth:fpsmatch:1.2.5"
}
```

### CurseForge Maven

```gradle
repositories {
    maven {
        name = "CurseMaven"
        url = "https://www.cursemaven.com"
    }
}

dependencies {
    modImplementation "curse.maven:fpsmatch-1331710:7109977"
}
```

如果你使用源码构建或私有 Maven 发布产物，坐标为：

```gradle
dependencies {
    modImplementation "com.phasetranscrystal:fpsmatch:<FPSMatch版本>"
}
```

## 6. 创建第一个地图类型

FPSMatch 的玩法入口是 `BaseMap`。一个最小地图类型需要：

1. 继承 `BaseMap`。
2. 实现 `getGameType()`。
3. 实现 `victoryGoal()`。
4. 在构造函数中添加队伍。
5. 监听 `RegisterFPSMapEvent` 注册类型。

```java
package com.example.examplefps.map;

import com.phasetranscrystal.fpsmatch.core.data.AreaData;
import com.phasetranscrystal.fpsmatch.core.map.BaseMap;
import com.phasetranscrystal.fpsmatch.core.team.TeamData;
import net.minecraft.server.level.ServerLevel;

public class ExampleArenaMap extends BaseMap {
    public static final String TYPE = "example_arena";

    public ExampleArenaMap(ServerLevel serverLevel, String mapName, AreaData areaData) {
        super(serverLevel, mapName, areaData);
        this.addTeam(TeamData.of("red", 5));
        this.addTeam(TeamData.of("blue", 5));
    }

    @Override
    public String getGameType() {
        return TYPE;
    }

    @Override
    public boolean victoryGoal() {
        return false;
    }
}
```

注册地图类型：

```java
package com.example.examplefps.map;

import com.example.examplefps.ExampleFPS;
import com.phasetranscrystal.fpsmatch.common.event.register.RegisterFPSMapEvent;
import net.minecraftforge.eventbus.api.SubscribeEvent;
import net.minecraftforge.fml.common.Mod;

@Mod.EventBusSubscriber(modid = ExampleFPS.MODID, bus = Mod.EventBusSubscriber.Bus.FORGE)
public class ExampleMapRegister {
    @SubscribeEvent
    public static void onMapRegister(RegisterFPSMapEvent event) {
        event.registerGameType(ExampleArenaMap.TYPE, ExampleArenaMap::new);
    }
}
```

## 7. 创建地图实例

进入游戏后使用管理员权限执行：

```text
/fpsm map create example_arena test_map ~ ~ ~10 ~10 ~10
```

命令参数含义：

| 参数 | 说明 |
| --- | --- |
| `example_arena` | `getGameType()` 返回的地图类型 |
| `test_map` | 地图实例名称 |
| `from` | 地图区域第一个角点 |
| `to` | 地图区域第二个角点 |

## 8. 加入队伍并启动地图

```text
/fpsm map modify example_arena test_map team join @s
/fpsm map modify example_arena test_map debug start
```

常用调试动作：

| 动作 | 命令 |
| --- | --- |
| 启动 | `/fpsm map modify <gameType> <mapName> debug start` |
| 重置 | `/fpsm map modify <gameType> <mapName> debug reset` |
| 新回合 | `/fpsm map modify <gameType> <mapName> debug new_round` |
| 清理地图 | `/fpsm map modify <gameType> <mapName> debug cleanup` |
| 切换调试显示 | `/fpsm map modify <gameType> <mapName> debug switch` |

## 9. 保存和加载地图数据

如果你的地图类型需要持久化，需要提供 `Codec`，并在 `RegisterFPSMSaveDataEvent` 中注册。`SaveHolder` 的保存回调接收 `FPSMDataManager`，通常在回调中把当前运行时地图集合写入数据管理器；最小教程可以先参考 BlockOffensive 的 `CSGameMap.CODEC` 和 `CSDeathMatchMap.CODEC` 实现。

```java
@SubscribeEvent
public static void onDataRegister(RegisterFPSMSaveDataEvent event) {
    event.registerData(ExampleArenaMap.class, "ExampleArenaMaps",
            new SaveHolder.Builder<>(ExampleArenaMap.CODEC)
                    .withLoadHandler(ExampleArenaMap::load)
                    .withSaveHandler(ExampleArenaMap::saveAll)
                    .build()
    );
}
```

真实示例可参考 BlockOffensive 的 `MapRegister`：它注册了 `cs`、`csdm` 两种地图类型，并把 `CSGameMap`、`CSDeathMatchMap` 接入 FPSMatch 的数据管理器。

## 10. 开发顺序建议

推荐按以下顺序实现玩法：

1. 最小 `BaseMap` 子类。
2. 地图类型注册。
3. 两个基础队伍和出生点。
4. `start()`、`reset()`、`victoryGoal()`。
5. 玩家死亡处理 `handleDeath(DeathContext context)`。
6. 计分板和 HUD 同步。
7. 商店和经济。
8. 自定义命令、网络包、KubeJS 或 Bukkit 事件桥。

先让一个最小地图能创建、加入、启动和重置，再逐步叠加能力系统和商店系统。
