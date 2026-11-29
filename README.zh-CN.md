<p align="center"><a href="README.md" lang="en">English</a></p>

<a name="3dgames"></a>
<p align="center"><img src="docs/images/tabletop-dice-banner.png" width="864" alt="3DGames"></p>

<p align="center">
  <a href="https://modrinth.com/plugin/3dgames"><img src="docs/images/readme/modrinth.png" width="120" alt="在 Modrinth 下载 3DGames"></a>
  <a href="https://github.com/GoldenEggOVO/3DGames/releases/tag/v1.0.1"><img src="docs/images/readme/github-releases.png" width="172" alt="在 GitHub 下载 3DGames 1.0.1"></a>
  <a href="docs/playing.zh-CN.md"><img src="docs/images/readme/player-guide.png" width="178" alt="玩家指南"></a>
  <a href="docs/server.zh-CN.md"><img src="docs/images/readme/server-guide.png" width="178" alt="服主指南"></a>
  <a href="https://ko-fi.com/goldeneggovo"><img src="docs/images/readme/ko-fi.png" width="100" alt="在 Ko-fi 支持 GoldenEggOVO"></a>
</p>

在 Minecraft 里玩 **30 种桌游玩法**。四个人围一桌麻将，两个人坐下来一盘国际象棋，也可以独自接着玩上次保存的纸牌接龙。棋子、手牌和骰子都能在桌面上直接操作。

<p align="center"><img src="docs/images/tabletop-divider.png" width="320" alt=""></p>

### <img src="docs/images/icon.png" width="28" alt=""> 挑一张桌子

**想一个人玩？** 2048、纸牌接龙、猜颜色和记忆卡牌都可以单人开局。选「保存并离开」，下次就能从单人游戏接着玩。

**想和朋友玩？** 建好房间等大家入座；支持陪练的游戏也可以补齐空位开局。潜行并右键桌子即可打开房间选项。

#### <img src="docs/images/readme/board.png" width="28" alt=""> 棋盘与牌桌

四个人坐下打麻将，暗牌只有自己能看见；换到国际象棋桌，选中棋子就能在棋盘上点出下一步。麻将可以选立直、广东、四川或台湾规则。

<p align="center">
  <a href="docs/images/mahjong.png"><img src="docs/images/mahjong.png" width="48%" alt="麻将桌一侧的手牌和四家的牌河"></a>
  <a href="docs/images/chess.png"><img src="docs/images/chess.png" width="48%" alt="国际象棋开局时的棋盘和立体棋子"></a>
  <br><em>麻将 · 国际象棋 · 游戏内截图</em>
</p>

#### <img src="docs/images/readme/cards.png" width="28" alt=""> 手牌与出牌

斗地主先叫地主，再从手里选一组牌打出去。彩八可以点手牌跟颜色或点数，打出万能牌时再选下一轮的颜色。

<p align="center">
  <a href="docs/images/doudizhu.png"><img src="docs/images/doudizhu.png" width="48%" alt="斗地主圆桌上自己的手牌与其他玩家的牌背"></a>
  <a href="docs/images/color-eight.png"><img src="docs/images/color-eight.png" width="48%" alt="彩八桌上的彩色手牌与中央弃牌堆"></a>
  <br><em>斗地主（3 人） · 彩八（2～5 人） · 游戏内截图</em>
</p>

#### <img src="docs/images/readme/pawn.png" width="28" alt=""> 骰子与走格

飞行棋和大富翁都能在棋盘旁的侧桌上掷骰子。一个要把棋子送回终点，一个要买地、谈交易，在凑齐的同色地产上盖房。

<p align="center">
  <a href="docs/images/ludo.png"><img src="docs/images/ludo.png" width="48%" alt="飞行棋的四色棋盘和右侧骰盘"></a>
  <a href="docs/images/monopoly.png"><img src="docs/images/monopoly.png" width="48%" alt="大富翁棋盘四周的地产与独立骰桌"></a>
  <br><em>飞行棋（2～4 人） · 大富翁（2～6 人） · 游戏内截图</em>
</p>

[查看全部玩法、人数和操作](docs/playing.zh-CN.md)

<p align="center"><img src="docs/images/tabletop-divider.png" width="320" alt=""></p>

<a name="install"></a>

### <img src="docs/images/readme/install.png" width="28" alt=""> 快速开始

服务端使用 **Java 25**，支持 Paper、Purpur、Spigot、CraftBukkit 和 Folia 的指定 Minecraft 26.x 版本。安装前可查阅[各服务端的兼容版本](docs/server.zh-CN.md#兼容性)。

1. 在 <a href="https://modrinth.com/plugin/3dgames"><img src="docs/images/readme/modrinth-project.png" width="24" height="24" alt=""> Modrinth</a> 获取插件，或直接下载 [`3DGames-1.0.1.jar`](https://github.com/GoldenEggOVO/3DGames/releases/download/v1.0.1/3DGames-1.0.1.jar)。
2. 停服，把 JAR 放入 `plugins/`，再启动服务器。
3. 在游戏内输入 `/3dgames`，选择**单人游戏**或**多人游戏**。

玩家使用原版客户端即可加入。JAR 内置可选资源包；安装 CraftEngine 后，默认会把素材加入它的统一资源包。

<p align="center"><img src="docs/images/tabletop-divider.png" width="320" alt=""></p>

### <img src="docs/images/readme/guide.png" width="28" alt=""> 文档

- [开一局或查规则](docs/playing.zh-CN.md)
- [配置服务端、命令与权限](docs/server.zh-CN.md)
- [替换贴图与分发资源包](docs/resource-pack.zh-CN.md)
- [更新日志](docs/changelog.zh-CN.md)
- [从源码构建与查找代码](docs/development.zh-CN.md)

代码采用 [GPL-3.0-or-later](LICENSE)。美术、音效与第三方库的授权见[许可与署名](docs/credits.zh-CN.md)。
