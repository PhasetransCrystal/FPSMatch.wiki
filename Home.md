# FPSMatch Developer Wiki

FPSMatch 是面向 Minecraft 1.20.1 Forge 的库模组。它提供团队竞技 FPS 玩法所需的对局框架、地图实例、队伍系统、能力系统、经济商店、事件、网络包与持久化基础设施，但不直接提供完整游戏模式。

如果你要基于 FPSMatch 做一个自己的玩法模组，建议按下面顺序阅读：

1. [从零开始：开发者教程](Developer-Getting-Started)
2. [扩展指南](Extension-Guide)
3. [API 与接口文档](API-Reference)
4. [命令与地图制作](Commands-and-Map-Tools)
5. [事件参考](Events)

## 适用版本

| 项目 | 版本 |
| --- | --- |
| Minecraft | 1.20.1 |
| Forge | 47.3.11 |
| Java | 21 |
| FPSMatch | 1.3.0 snapshot / 1.2.5 release |
| Gradle 插件 | `net.neoforged.moddev.legacyforge` 2.0.140 |

## 核心概念

| 概念 | 说明 | 主要类 |
| --- | --- | --- |
| Core | 服务端运行时单例，保存所有地图类型、地图实例和数据管理器 | `FPSMCore` |
| Map | 一个可运行的对局地图实例 | `BaseMap` |
| Team | 地图内的队伍、玩家数据和队伍能力容器 | `MapTeams`, `ServerTeam`, `BaseTeam` |
| Capability | 可挂载到地图或队伍的功能模块 | `FPSMCapability`, `MapCapability`, `TeamCapability` |
| Shop | 类型化商店和玩家购买数据 | `FPSMShop`, `ShopData`, `ShopSlot` |
| Event | Forge 事件扩展点 | `FPSMapEvent`, `FPSMTeamEvent`, `FPSMShopEvent` |
| Packet | Forge SimpleChannel 网络包 | `NetworkPacketRegister` |
| Persistence | 基于 Codec 和 SaveHolder 的地图/数据保存 | `FPSMDataManager`, `SaveHolder` |

## 推荐开发路径

1. 新建 Forge 1.20.1 模组项目。
2. 在 Gradle 中依赖 FPSMatch、TaCZ 和必需兼容库。
3. 创建一个继承 `BaseMap` 的地图类型。
4. 监听 `RegisterFPSMapEvent` 注册地图类型。
5. 为地图添加队伍、出生点、配置项和胜利条件。
6. 按需接入 `TeamCapability`、`MapCapability`、商店、事件和网络包。
7. 使用 `/fpsm map create` 创建地图区域，用 `/fpsm map modify` 调试和保存配置。

## 真实接入示例

当前仓库中的 BlockOffensive 是 FPSMatch 的真实使用方，可作为参考：

| 场景 | 文件 |
| --- | --- |
| 注册地图类型与存档 | `src/main/java/com/phasetranscrystal/blockoffensive/map/MapRegister.java` |
| 基础 CS 玩法地图 | `src/main/java/com/phasetranscrystal/blockoffensive/map/CSMap.java` |
| 死斗模式地图 | `src/main/java/com/phasetranscrystal/blockoffensive/map/CSDeathMatchMap.java` |

## Wiki 文件结构

这些 Markdown 文件可直接复制到 GitHub Wiki 仓库：

```text
Home.md
_Sidebar.md
Developer-Getting-Started.md
Extension-Guide.md
API-Reference.md
Commands-and-Map-Tools.md
Events.md
```
