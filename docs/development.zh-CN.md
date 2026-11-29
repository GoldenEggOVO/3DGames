# 3DGames · 开发指南

[返回项目首页](../README.zh-CN.md) · [English](development.md)

## 构建

安装 **JDK 25、Maven 3.9+、Python 3.12+**。首次构建需要访问依赖仓库；已准备好缓存时可离线构建。普通打包只使用 Python 标准库，素材测试和头颅切片另需 Pillow。

```sh
python tools/build.py
```

Linux 可将 `python` 换成 `python3`。脚本依次清理旧输出、准备内置资源包、编译并运行 Java 测试，再核对 JAR 与 ZIP 的校验值。它优先查找工作区相邻的 Maven／缓存，否则使用 `PATH`；JDK 从 `JAVA_HOME` 或 `PATH` 检测。

也可以逐步构建，每步成功后再执行下一步：

```sh
mvn -B -ntp clean
python tools/package_resource_pack.py
mvn -B -ntp package
```

先生成资源包，再编译插件；Maven 会将 `target/3DGames-resource-pack.zip` 与校验值一起内置到 JAR。只运行 Maven 不会从素材目录生成这个 ZIP。

| 输出 | 用途 |
| --- | --- |
| `target/3DGames-1.0.1.jar` | 安装的插件，已内置默认资源包 |
| `target/3DGames-resource-pack.zip` | 独立客户端资源包，供检查或外部托管 |
| `target/resource-pack-manifest.json` | 资源清单、尺寸与摘要 |
| `target/surefire-reports/` | Java 测试结果 |

资源检查与源码导出：

```sh
python -m unittest discover -s tools/tests -v
python tools/package_source.py
```

源码导出需安装 Git，并在 Git 检出中运行，生成 `target/3DGames-source.zip`。它包含当前源码和未提交的新文件，排除 Git 忽略的构建、日志和运行数据。相同文件在同一 Python 环境中会得到相同资源 ZIP。

构建脚本不部署服务器。仓库没有 GitHub Actions 工作流，推送源码不会自动编译或发布。

## 源码目录

```text
3DGames/
├── src/             插件代码、默认配置、语言和 Java 测试
├── resource-pack/   可编辑资源包、物品注册和源素材
├── docs/            玩家、服主和开发文档
├── tools/           构建脚本、卡牌工具和验证
├── target/          自动生成的 JAR、ZIP 和测试结果
├── pom.xml          Maven 构建配置
├── README.md        英文说明
├── README.zh-CN.md  中文说明
└── LICENSE          代码许可
```

| 目录 | 内容 |
| --- | --- |
| `src/main/java/GoldenEggOVO/TDGames/` | `Core/` 应用服务、`Singleplayer/` 单人、`Multiplayer/` 多人、`Shared/` 共用会话与显示；`src/test/java/` 按同样结构存放测试 |
| Java 的 `Shared/interaction/` 和 `Shared/render/` | 在前者处理玩家输入，`BoardSelection` 匹配起点与合法落点。在后者由 `TableView` 管理几何和各玩家的预选显示 |
| `src/main/resources/` | 插件信息、默认配置、翻译和原版模型数据 |
| `src/main/resources/vanilla-models/` | 原版固定几何，按 `tabletop/`、`shared/` 分类；`index.json` 指向各个模型文件 |
| `resource-pack/assets/` | 客户端模型、物品、贴图和音效；`pack.mcmeta` 为资源包说明 |
| `resource-pack/craftengine/` | 随 JAR 内置并自动安装的默认物品注册 |
| `resource-pack/originals/` | 原始图片、SVG、录音和原版卡牌源图，按 `tabletop/`、`shared/` 分类；不打入客户端 ZIP |
| `resource-pack/licenses/`、`sources.json` | 随包署名，以及素材来源、摘要和许可记录 |
| `tools/*.py` | `build.py` 完整构建、`package_resource_pack.py` 只打资源包、`package_source.py` 导出源码 |
| `tools/native_heads/` | 原版卡牌皮肤切片与可选 MineSkin 纹理生成 |
| `tools/tests/` | Python 素材与构建检查，`client/` 使用 Minecraft 模型解析器，`server/` 运行隔离 Purpur 检查 |

历史交付和运行记录保存在仓库外；源码仓库只保留维护当前版本需要的文件。

### 从哪里看代码

插件代码位于 `src/main/java/GoldenEggOVO/TDGames/`，下表路径均相对于该目录；测试按相同结构分类。

```text
TDGames/
├─ TDGamesPlugin.java   插件总装、事件注册与清理
├─ Core/               游戏协调、命令、共用菜单、资源包与基础服务
├─ Singleplayer/       2048／接龙规则、个人进度与单人菜单
├─ Multiplayer/        多人规则、房间、准备／重连、机器人、经济与多人菜单
└─ Shared/             猜颜色／记忆规则、共用会话、模型与交互
```

| 想修改什么 | 从哪里开始 |
|---|---|
| 启动与配置 | `TDGamesPlugin.java` |
| 命令与 Tab 提示 | `Core/command/` |
| 服务端兼容与调度 | `Core/platform/`；Paper 与 Bukkit Dialog 后端共用菜单定义 |
| 游戏创建与模式路由 | `Core/game/GameFactory.java`、`GameService.java`；名称、顺序和人数在 `Shared/game/GameCatalog.java` |
| 单人会话与进度 | `Singleplayer/SingleplayerService.java`、`Singleplayer/progress/SoloProgressStore.java` |
| 多人准备、重连与存档 | `Multiplayer/MultiplayerService.java`、`Multiplayer/room/RoomStore.java`、`RoundActions.java` |
| 共用会话状态和桌面执行 | `Shared/session/GameSession.java`、`SessionHistory.java`、`SessionRuntime.java` |
| 游戏规则和合法操作 | `Singleplayer/game/<game>/`、`Multiplayer/game/<game>/`、`Shared/game/mastermind/` 和 `Shared/game/memory/` |
| 点击、准星与桌面交互 | `Shared/interaction/TableWorldController.java` |
| 桌边加入房间和打开菜单 | `Shared/interaction/TableAccessController.java` |
| 玩家聚焦视角、碰撞和状态恢复 | `Shared/interaction/TablePlayerController.java` |
| 菜单页面与按钮 | `Core/menu/GameMenus.java` 分派共用页面；`Singleplayer/menu/SoloMenus.java` 和 `Multiplayer/menu/RoomMenus.java` 管理模式动作；`Core/menu/GameMenuWindow.java` 适配窗口 |
| 多人金额输入 | `Multiplayer/menu/PokerRaiseWindow.java`、`StakeWindow.java` |
| 费用、余额和结算提示 | `Multiplayer/menu/RoomEconomyText.java`、`Multiplayer/economy/RoomPaymentLedger.java`；Vault/PAPI 接入在 `Multiplayer/integration/` |
| 棋盘显示与玩家可见范围 | `Shared/render/TableView.java`、`Core/render/DisplayAudience.java`、`Core/render/PlayerViews.java` |
| 棋盘坐标、点击区域与棋子几何 | `Shared/render/TableGeometry.java`、`BoardPieceModels.java` |
| 原版棋盘地图绘制和地图 ID 缓存 | `Shared/render/BoardMapArtwork.java`、`BoardMapStore.java` |
| 卡牌、麻将与骰子布局 | `Shared/render/cards/`、`Shared/render/mahjong/`、`Shared/render/dice/` |
| 共用资源包加载、发送和 CraftEngine 对接 | `Core/pack/ResourcePackService.java`；独立模型目录由 `Core/pack/PackedModels.java` 读取 |
| 资源包模型选择与显示 | `Shared/render/packed/BoardModelKeys.java`、`PackedDisplay.java` |
| 机器人、音效与翻译 | `Multiplayer/bot/`、`Shared/audio/`、`Shared/text/`；玩家文字在 `src/main/resources/languages/` |

通常一次操作会经过：输入 → `Core/game/GameService` 分派模式 → 单人或多人服务校验 → 共用运行时执行规则 → 对应模式保存并更新画面。单人服务管理个人进度，多人服务管理准备、断线等待与结算。两种模式共用玩家占用和桌号分配；座位、准备、离线和离席集合对使用方只读。游戏规则不依赖 Bukkit；显示代码不负责判断出牌是否合法。

共用扑克头颅位于 `Core/render/PlayingCardHeads.java`；原版与资源包观众通过 `ResourcePackState` 查询显示模式。麻将公共牌布局、桌体和原版牌面分别位于 `Shared/render/mahjong/MahjongLayout.java`、`MahjongTableFurniture.java` 和 `MahjongTilePatterns.java`。

`Core/platform/` 封装原生 Dialog、消息、事件和线程调度。`Core/render/PlayerViews.java` 保存玩家快照，`DisplayMovement.java` 处理展示实体移动；`Shared/interaction/TableChunks.java` 管理共享区块票据，`TableWorldController.java` 在区域准备好后执行桌面操作。

`Core/economy/` 提供经济接口和 Vault 适配；`Core/text/Language.java` 加载翻译；`Core/menu/DialogMenus.java` 通过平台适配层生成原生菜单。

`tools/tests/server/run_standalone.py` 检查隔离启动、玩法与重启恢复。`--server-dir` 测试目录需包含命名为 `purpur-2622.jar` 的 Purpur 26.2、已准备的依赖／缓存和已接受的 EULA。`--maven-repo` 指定自定义依赖缓存，默认 `~/.m2/repository`；可选 CraftEngine 参数用于资源模型检查。`run_soak.py` 检查连续对局与实体清理。回执与日志保存在本地生成目录。

`tools/tests/client/run_probe.py <Minecraft目录>` 使用已安装的官方客户端解析器检查模型加载和牌面朝向，默认版本为 26.2，可用 `--version` 选择其他已安装客户端。

原版扑克切片：`python tools/native_heads/build-native-card-heads.py --output target/native-heads`；彩八切片：`python tools/native_heads/build-color-eight-heads.py --output target/color-eight-heads`。只有手动运行 `generate-native-card-heads.py` 并指定本地 `--api-key-file` 时才会访问 MineSkin，普通构建和运行不需要密钥。

自动检查不能替代客户端验收。应在 Minecraft 中检查多人暗手隐私、资源包切换与下载失败、准星和点击范围、骰子移动、音量、重启恢复及帧时间表现。

### 修改原版模型

原版模型由 `vanilla-models/` 中的 JSON 描述，桌子、棋子、骰子、麻将图案和牌背都使用同一种格式。`Core/render/model/` 负责加载、校验和坐标变换；各游戏的 Java 负责选择模型、动态摆放、动画、点击和实体回收。

每个 `blocks` 部件包含 `name`、`material`、`position` 和 `size`。`position` 是部件中心，`size` 是三轴尺寸；可选 `rotation` 按 `[pitch, yaw, roll]` 填写角度，组合顺序为 Y、Z、X。可选 `brightness` 为 0～15，省略时使用所在场景的亮度。`labels` 用于固定文字，其内容仍可由语言文件覆盖。

桌体使用局部方块坐标。棋子坐标按棋格间距缩放；麻将图案的 X、Y 坐标按牌面宽高缩放，深度保持原有层次，图案平面内旋转使用 `roll`。同一个几何文件可在索引中被多个模型引用，修改前先核对引用范围。

`shared/cards/head_textures.json` 和 `tabletop/color_eight/head_textures.json` 是原版头颅牌面的签名纹理数据，不属于几何索引。重新制作这些牌面使用 `tools/native_heads/`。

修改上述内置数据后按[构建](#构建)流程重新安装 JAR。客户端资源包的模型仍在 `resource-pack/assets/` 中，两套模型分别维护；`reload-pack` 不会重新加载 JAR 内的原版几何。

### 修改资源包

模型 JSON 在 `resource-pack/assets/3dgames/models/item/`，物品定义在 `items/`，图片在 `textures/item/`，OGG 音频在 `sounds/`。音效事件由 `assets/3dgames/sounds.json` 管理。新增物品时，物品定义路径须与 CraftEngine 的 `item_model` 一致，其中的 `model.model` 须引用实际模型路径；CraftEngine 注册中的逻辑物品标识须与 `CraftEngineModels.IDS` 一致。修改后运行打包和检查，再编译插件；匹配的 JAR 和 ZIP 一起交付。打包不会重新绘图、缩放或转换素材。

文件名写明游戏、颜色、花色、牌面或部件，例如 `poker_spades_ace`（黑桃 A）、`color_eight_card_blue_2`（彩八蓝色 2）和 `mahjong_characters_1`（一万）。物品定义与模型文件使用相同文件名。稳定的逻辑标识通过 CraftEngine 的 `item_model` 注册对应到文件，打包器以注册表为索引。修改客户端文件名时同步路径引用与注册，逻辑标识、原版模型标识及玩法代码保持不变。

维护源码中的默认素材后，按[构建](#构建)的完整流程重新打包。资源打包步骤生成 `target/3DGames-resource-pack.zip` 并更新校验值，随后 Maven 运行 Java 测试，将默认 ZIP 和校验值一起内置到 `target/3DGames-<版本>.jar`。这是源码交付的构建流程；使用统一包或本地资源模式的服务器换图时，直接修改服务端资源文件夹并执行 `/3dgames reload-pack` 即可。外部模式仍须上传与 JAR 匹配的 ZIP。只修改现有 PNG 不需要调整 CraftEngine 注册。

| 目录或文件 | 自定义方式 |
| --- | --- |
| `assets/`、`pack.mcmeta` | 编辑贴图、模型、物品定义、音效及资源包说明；重命名或移动文件时同步更新引用 |
| `craftengine/` | 修改物品注册时保持逻辑标识及客户端资源路径对应；修改后同步更新服务端 CraftEngine 配置 |
| `originals/tabletop/` | 桌游图案、麻将录音和彩八原版卡牌源图 |
| `originals/shared/` | 共用扑克牌图案、原版扑克源图及通用玩法／菜单录音 |
| `originals/tabletop/native-cards/`、`originals/shared/native-cards/` | 原版头颅卡牌素材；修改 PNG 后还需重新生成签名头颅纹理并编译插件，普通资源包打包不会更新头颅图案 |
| `licenses/`、`sources.json` | 素材署名、来源与摘要记录，替换素材时保持记录准确 |

CraftEngine 物品注册按分类拆到 `craftengine/resources/3dgames/configuration/tabletop/items.yml` 和 `shared/items.yml`，逻辑物品标识与客户端模型路径保持不变。新安装使用这些分类文件；自动安装器会检查已有配置，保留自定义定义，只补充缺失的标识，避免重复注册。

原稿文件名写明内容，例如 `mahjong_characters_1.png`（一万）、`color_eight_blue_draw_one.png`（彩八蓝色加一）、`poker_spades_ace.png`（黑桃 A）和 `wood_place_1.ogg`（木棋子落子音效）。头颅导出工具会将这些名称对应到现有牌面标识与皮肤缓存摘要。来源链接、原始摘要和许可声明保留在 `sources.json`，音频对应关系记录在 `originals/shared/sounds/sound_events.json`。修改原稿不会自动更新 `assets/` 中的成品。

JSON 使用两空格缩进，方便直接编辑。

图片名称按游戏和部位命名，例如 `poker_spades_9_face.png`（黑桃 9 牌面）、`color_eight_yellow_6_face.png`（彩八黄色 6 牌面）、`xiangqi_red_pawn_face.png`（红方兵）、`mahjong_table_cloth.png`（麻将桌布）。`top`／`bottom` 表示上面／底面，`front`／`rear` 区分正反面的贴图，`shared_` 表示多个模型共用的图片。

`textures/item/` 下分为 `tabletop/<游戏>/` 和 `shared/`。桌游目录包含 `mahjong/`（麻将）、`xiangqi/`（象棋）、`chess/`（国际象棋）、`connect_four/`（四子棋）、`gomoku/`（五子棋）、`go/`（围棋）、`reversi/`（黑白棋）、`checkers/`（中国跳棋）、`draughts/`（西洋跳棋）、`ludo/`、`color_eight/`（彩八）、`doudizhu/`（斗地主）、`liars_bar/`（骗子酒馆）、`texas_holdem/`（德州扑克）和 `yacht/`（快艇骰子）。每个目录保留该游戏专用的图片；共用图片集中存放一份：

| 共用目录 | 内容 |
| --- | --- |
| `shared/materials/` | 木材、牌体和混凝土等基础材质 |
| `shared/playing_cards/` | 各扑克牌游戏共用的牌面和牌背 |
| `shared/table_parts/` | 多种桌子共用的桌底与桌柱材质 |
| `shared/pieces/` | 围棋／五子棋共用棋子，以及多个棋类共用的金色装饰 |
| `shared/dice/` | Ludo／快艇骰子共用的六面骰子贴图 |

模型和物品定义采用相同分类，在 `models/item/` 和 `items/` 下统一使用 `tabletop/` 和 `shared/`，专用文件继续按游戏分目录。共用扑克牌在 `shared/playing_cards/`，围棋／五子棋共用棋子在 `shared/pieces/`，Ludo／快艇骰子共用骰子在 `shared/dice/`。例如，`items/tabletop/mahjong/mahjong_characters_1.json` 的客户端标识是 `3dgames:tabletop/mahjong/mahjong_characters_1`，由 CraftEngine 的 `item_model` 引用；其中的 `model.model` 引用 `3dgames:item/tabletop/mahjong/mahjong_characters_1`。Java 代码和 CraftEngine 的自定义物品键仍使用逻辑标识 `3dgames:mahjong_m1`。声音事件统一在 `assets/3dgames/sounds.json` 中注册。已有自定义资源包和 CraftEngine 注册采用此布局时，需要同步对应的客户端路径。

资源路径、CraftEngine 物品键、音效、世界实体标签、玩家偏好和原版几何引用统一使用小写命名空间 `3dgames`，插件显示名称仍为 `3DGames`。

扑克牌图案位于 `textures/item/shared/playing_cards/`，55 张圆角牌模型（含大小王）位于 `models/item/shared/playing_cards/`；物品定义在 `items/` 下使用相同路径。
