# 3DGames · 许可与署名

[返回项目首页](../README.zh-CN.md) · [English](credits.md)

整合后的插件采用 [GPL-3.0-or-later](../LICENSE)。对应源码可在本仓库及构建工具生成的 `3DGames-source.zip` 中获取。

### 第三方代码与素材

原始许可声明和准确的代码来源保存在 [`src/main/resources/META-INF/`](../src/main/resources/META-INF/)：

- NucleoidMC/Gomoku — MIT。
- jwang541/Xiangqi — MIT。
- hongsenliu/chinese-checkers — GPL-3.0-or-later。
- bhlangonijr/chesslib — Apache-2.0。
- Gson — Apache-2.0，运行时库已包含在打包后的 JAR 中。
- Adventure API、MiniMessage 与文本序列化库 — MIT；内置于 JAR，供 Spigot 和 CraftBukkit 使用。原始声明保留在 `META-INF/licenses/adventure-MIT.txt`。
- Kyori Option — MIT；内置的 Adventure 依赖。原始声明保留在 `META-INF/licenses/option-MIT.txt`。

`Core/text/MessageText.java` 和 `Core/text/LabelLayout.java` 改编自 GoldenEggOVO/3DCasinoGames 的 `a4ddd20` 修订版，沿用其 GPL-3.0 许可。本插件的文字排版会保留所有状态行。这些工具的源码已内置，不要求安装其他插件。

服务端 API 和 JOML 由所选服务端提供；Paper 专用入口隔离加载。私人字体、运行配置、世界数据以及第三方服务端或插件 JAR 不包含在本仓库交付中。

内置的 chesslib 子集移除了未使用的事件观察器、废弃 FEN 别名和 Polyglot 开局库哈希；标准走子验证与重复局面检测仍保留。原始 Apache-2.0 声明和代码来源也保留。内置源码位于 `Multiplayer/game/chess/engine/`、`Multiplayer/game/xiangqi/engine/` 和 `Multiplayer/game/chinesecheckers/engine/`。

资源包使用 [lietxia/mahjong_graphic](https://github.com/lietxia/mahjong_graphic) 的透明麻将牌图案，修订版为 `3e275804ff58325306710bef3a7406860444bc6a`，采用允许修改和商业使用的 M+ fonts 许可。选用的 PNG 和 SVG 源文件保存在 `resource-pack/originals/tabletop/textures/mahjong/tiles/`；完整声明和文件摘要集中记录于 `resource-pack/sources.json`，客户端资源包也包含声明。

麻将桌布为本项目原创的纯色绿色桌布，SVG 源文件保存在 `resource-pack/originals/tabletop/textures/mahjong/`。麻将音效采用 Kenney 的 CC0-1.0 素材，准确来源、许可和 SHA-256 摘要记录于 `resource-pack/sources.json`，客户端资源包包含声明。Color Eight 图案和模型几何由本项目制作。CraftEngine 为可选组件，其二进制文件不随本项目分发。

资源包的象棋棋子采用用户选定的 Wikimedia Commons 繁体字 SVG，作者为 Inductiveload，现用矢量修订由 Wj654cj86 提供，已释出至公有领域。每张 SVG 选用第一枚红棋和第三枚黑棋。原始 SVG 与本地渲染的 PNG 保存在 `resource-pack/originals/tabletop/textures/xiangqi/`；准确摘要和文件页面链接记录于 `resource-pack/sources.json`。资源包扑克牌面和蓝色牌背使用 George Blackwell 的 [Pixel Playing Cards Pack](https://georgeblackwell.itch.io/playing-cards-sprite-pack)，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。原始 60×84 PNG 保存在 `resource-pack/originals/shared/textures/playing-cards/`。牌面保持原有宽高比，不增加空白，通过最近邻方式放大两倍；蓝色牌背简化为纯色底和象牙白边框；大王角标文字改为红色。作者署名、许可链接及上述改动记录于 `resource-pack/sources.json` 和客户端资源包声明。原版头颅纹理和源图片内容未改变；资源包每张牌使用一个模型显示实体。

当前共用玩法音效（包括出牌、黑白棋翻面和骰子）使用基于 Kenney CC0 录音制作的实物音效与混音；确认采用的母带位于 `resource-pack/originals/shared/sounds/approved/`，对应事件、处理方式和成品摘要记录在 `resource-pack/sources.json` 的 `approved_audio` 中。其他 Kenney 原始录音按用途保存在 `originals/shared/sounds/`，麻将录音在 `originals/tabletop/sounds/mahjong/`；客户端包保留许可声明。原稿目录另保留用户提供的 `oxidvideos-taking-playing-card-522520.mp3`，其原始下载页面与许可凭证未提供，来源状态仍记录在 `sources.json`，它不是当前出牌事件采用的母带。

原版扑克使用从用户的 Minecraft 26.2 客户端 JAR（`assets/minecraft/textures/entity/`）中裁切的僵尸、骷髅和苦力怕头部纹理。卡牌布局、花色和凋零像素图案由本项目制作。Minecraft 纹理归 Mojang/Microsoft 所有，与 GPL 插件代码分别处理。离线 PNG 源文件仅导入头部正面像素，原版渲染所需的带签名皮肤属性已内置。API Key 和生成缓存不包含在交付中。

将棋与五将棋共用用户选定的 [Kadagaden 双字红木棋子](https://github.com/Kadagaden/shogi-pieces/tree/3a7643b8f6aa9910b360b61e062961e70213c6cc/2-kanji_red_wood)。Kadagaden 的美术采用 CC BY 4.0；双字字形由 Hari Seldon 制作，采用 CC BY-SA 3.0。15 张原始 SVG 和摘要保存在 `resource-pack/originals/tabletop/shogi/`。资源包以 128×128 透明图像呈现原稿，保留奶白字与红木色，每颗棋子使用一个封闭立体模型。来源、许可链接及转换说明记录于 `resource-pack/sources.json` 和 `resource-pack/licenses/shogi-art.txt`。

共用方块材质 PNG 来自 Minecraft 26.2 客户端，仍属于 Mojang/Microsoft 素材，不采用插件代码的 GPL 许可；来源与摘要记录在 `resource-pack/sources.json`。

#### 公开规则参考

以下资料用于参考独立实现的游戏规则。地区规则采用游戏内说明中列出的选项和自定义规则。

- [RIF 规则 9.2–9.3](https://gomoku.renju.net/rifrules/)
- [Switch Ludo 指南](https://gamefaqs.gamespot.com/switch/286602-clubhouse-games-51-worldwide-classics/faqs/78437/ludo)
- [Nintendo 更新说明](https://en-americas-support.nintendo.com/app/answers/detail/a_id/49554/p/989)
- [中国跳棋指南](https://gamefaqs.gamespot.com/switch/286602-clubhouse-games-51-worldwide-classics/faqs/78437/chinese-checkers)
- [Blazing 8s FAQ](https://support-apps.discord.com/hc/en-us/articles/26501925147415-Blazing-8s-FAQ)
- [Nintendo 游戏目录](https://www.nintendo.com/jp/switch/as7ta/games/index.html)
- [EMA 2025 日麻规则](https://mahjong-europe.org/portal/images/docs/Riichi-rules-2025-EN.pdf)
- [四川省体育场馆协会规则](https://www.ssva.org.cn/upload/file/2025-08-22/6389146967009551555075859.pdf)
- [麻将术语参考](https://new.mjonline.com.tw/aboutgame_d.html)
