<h1 align="center"><img src="docs/images/tabletop-dice-banner.png" width="864" alt="3DGames"></h1>

<p align="center"><a href="https://github.com/GoldenEggOVO/3DGames/releases/tag/v1.0.1">下载 1.0.1</a> · <a href="https://modrinth.com/plugin/3dgames">Modrinth</a> · <a href="docs/playing.zh-CN.md">玩家指南</a> · <a href="docs/server.zh-CN.md">服主指南</a> · <a href="README.md">English</a></p>

在 Minecraft 里玩 **30 种桌游玩法**。四个人围一桌麻将，两个人坐下来一盘国际象棋，也可以独自接着玩上次保存的纸牌接龙。棋子、手牌和骰子都能在桌面上直接操作。

<p align="center">
  <a href="docs/images/mahjong.png"><img src="docs/images/mahjong.png" width="48%" alt="麻将桌上的手牌和牌河"></a>
  <a href="docs/images/chess.png"><img src="docs/images/chess.png" width="48%" alt="木制棋盘上的立体国际象棋棋子"></a>
  <br><em>麻将与国际象棋 · 游戏内截图</em>
</p>

## <img src="docs/images/icon.png" width="24" height="24" alt=""> 坐下来怎么玩

- **自己玩。** 2048、纸牌接龙、猜颜色和记忆卡牌都支持单人。选择“保存并离开”即可收桌，下次从“单人游戏”继续。
- **开房间。** 等好友入座，或补齐陪练后开局。自己的暗牌只有自己能看到，其他玩家可以旁观。
- **在桌上操作。** 先选棋子，再点目标格；潜行并右键棋桌可以打开房间菜单。[完整游戏列表与玩家指南](docs/playing.zh-CN.md)列出了各游戏人数、麻将规则和专属操作。

<p align="center"><img src="docs/images/tabletop-divider.png" width="320" alt=""></p>

## 快速开始

服务端使用 **Java 25**，支持 Paper、Purpur、Spigot、CraftBukkit 和 Folia 的指定 Minecraft 26.x 版本。安装前可查阅[各服务端的兼容版本](docs/server.zh-CN.md#兼容性)。

1. 下载 [`3DGames-1.0.1.jar`](https://github.com/GoldenEggOVO/3DGames/releases/download/v1.0.1/3DGames-1.0.1.jar)。
2. 停服，把 JAR 放入 `plugins/`，再启动服务器。
3. 在游戏内输入 `/3dgames`，选择**单人游戏**或**多人游戏**。

玩家使用原版客户端即可加入。JAR 内置可选资源包；安装 CraftEngine 后，默认会把素材加入它的统一资源包。

## 文档

- [服务端配置、命令与权限](docs/server.zh-CN.md)
- [替换贴图与分发资源包](docs/resource-pack.zh-CN.md)
- [从源码构建与查找代码](docs/development.zh-CN.md)

代码采用 [GPL-3.0-or-later](LICENSE)。美术、音效与第三方库的授权见[许可与署名](docs/credits.zh-CN.md)。
