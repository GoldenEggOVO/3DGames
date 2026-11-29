# 3DGames · 服主指南

[返回项目首页](../README.zh-CN.md) · [English](server.md)

## 兼容性

| 服务端 | 已测试的 Minecraft 版本 | 结果 |
| --- | --- | --- |
| Paper | 26.1.1、26.1.2、26.2、26.3 | 支持 |
| Purpur | 26.1.2、26.2、26.3 | 支持 |
| Spigot／CraftBukkit | 26.1、26.1.1、26.1.2、26.2、26.3 | 支持 |
| Folia | 26.1.2、26.2、26.3 | 支持 |

需要 **Java 25**。在上述 20 个平台／版本组合中，牌面朝向和全部 30 款游戏的操作记录均与 Paper 26.2 基准一致。发布版本通过了 1,472 项 Java 测试和 147 项资源检查。

Spigot／CraftBukkit 的 26.1、26.1.1 使用官方历史提交精确重建后验证，当前同名 BuildTools 入口实际指向 26.1.2。Paper 当前没有提供 26.1 构建，Purpur 与 Folia 没有提供 26.1、26.1.1 构建。表格覆盖指定构建，不包含所有历史 build、快照或未来版本。

Paper／Purpur 检查使用代理玩家和真实世界／实体；Spigot／CraftBukkit 使用真实 ServerPlayer 与内存连接。Folia 26.3 另通过了双图形客户端的菜单、资源包下载、固定视角、方向输入、跨区域操作和断线／停服恢复检查。其他 Folia 版本验证真实区域实体和存档恢复。自动检查与实际画面、声音、手感验收分别处理。

服务端差异集中在 `Core/platform/`，菜单与游戏规则共用。Folia 按区域调度棋桌操作，按玩家调度器处理玩家操作；可选插件也需要支持所用服务端。

Folia 的部分原生异步传送不触发 `PlayerTeleportEvent`，这是已复现的[上游限制](https://github.com/PaperMC/Folia/issues/490)。通过此事件取消传送的其他插件需要额外核对。更换 JAR 时完整停服再启动，第三方热卸载不在兼容范围内。

## 安装

1. 准备 Java 25 和上表中的服务端，然后从 [GitHub Releases](https://github.com/GoldenEggOVO/3DGames/releases) 下载插件 JAR。自行编译见[开发指南](development.zh-CN.md)。
2. 完全停服，备份世界与 `plugins/3DGames/`。
3. 将一份 `3DGames-*.jar` 放进 `plugins/`，不要安装 `original-*.jar`。
4. 启动后执行 `/3dgames`，选择“单人游戏”或“多人游戏”。需要中文时设置 `language: zh_CN`。

直接安装本插件即可使用原版模型。需要资源包模型时，可额外安装 CraftEngine，默认 `auto` 模式会选择混合显示并加入其统一资源包，见[可选资源包](resource-pack.zh-CN.md)。

## 指令与权限

| 指令 | 用途 |
| --- | --- |
| `/3dgames [menu]` | 打开主菜单 |
| `/3dgames create <kind> [players]` | 创建房间 |
| `/3dgames join <room-prefix>` | 加入开放房间 |
| `/3dgames ready`／`bots` | 准备／房主补充陪练 |
| `/3dgames resume`／`leave` | 返回桌面／离开房间 |
| `/3dgames rematch` | 准备再来一局 |
| `/3dgames move <action>` | 执行合法动作，例如 `drop:3` |
| `/3dgames rules [kind]` | 查看规则 |
| `/3dgames reload-language` | 管理员重载语言文件 |
| `/3dgames reload-pack` | 管理员重建并重新发送本插件资源包 |
| `3dgames status` | 控制台查看房间数量 |

游戏标识：`xiangqi`、`gomoku`、`chess`、`ludo`、`checkers`、`draughts`、`reversi`、`go`、`go9`、`go13`、`connectfour`、`color-eight`、`mahjong`、`yacht`、`doudizhu`、`liars-bar`、`texas-holdem`、`2048`、`mancala`、`nine-mens-morris`、`dots-and-boxes`、`mastermind`、`hex`、`memory`、`backgammon`、`battleship`、`klondike`、`shogi`、`mini-shogi`、`monopoly`。其中 `checkers` 是中国跳棋，`go` 是 19 路围棋。

例如先执行 `/3dgames create connectfour`，再执行 `/3dgames bots`。指令创建使用默认规则，自定义规则请使用菜单。Tab 会提示游戏、人数、房间和合法动作。`3dgames.use` 默认所有玩家可用，`3dgames.admin` 默认 OP，用于管理与语言重载。

## 配置与语言

配置文件位于 `plugins/3DGames/config.yml`：

| 配置项 | 默认值 | 用途 |
| --- | --- | --- |
| `language` | `en_US` | `languages/` 中的语言文件名 |
| `max-rooms` | `12` | 房间数量上限 |
| `reconnect-seconds` | `120` | 离线重连宽限秒数 |
| `idle-room-minutes` | `30` | 空闲房间超时分钟数 |
| `turn-seconds` | `60` | 默认回合时限，部分游戏有独立时限 |
| `sounds.enabled` | `true` | 游戏与界面音效开关 |
| `sounds.volume` | `1.0` | 0～1 的音量倍率 |
| `rendering.mode` | `auto` | 有已启用的 CraftEngine 时使用混合显示，否则使用原版；可手动指定 `vanilla`、`mixed` 或 `resource-pack` |
| `rendering.resource-pack.source` | `craftengine` | 加入 CraftEngine 统一包；可指定 `local` 独立下载或 `external` 外部 ZIP |
| `rendering.resource-pack.url` | 空 | 外部模式中与 JAR 匹配的资源包直链 |
| `rendering.resource-pack.local.port` | `8137` | 仅 `local` 模式使用的独立下载端口 |
| `rendering.resource-pack.local.public-url` | 空 | 可选公开基础地址；为空时使用玩家进服地址和下载端口 |

中文设置为 `language: zh_CN`。可编辑首次启动生成的 `languages/en_US.yml`、`languages/zh_CN.yml`，或复制一份作为其他语言。保留消息键名与 `{player}` 等参数名；支持 MiniMessage 样式及旧颜色码，语言文件不能定义回调或指令。

修改翻译或语言选项后执行 `/3dgames reload-language`，其他配置修改后重启。标准英文和中文文件缺少的条目使用对应的内置翻译补全，不会改写你的文件；其他语言缺失的条目回退到英文。重载校验失败时保留原语言。菜单布局由代码维护，标题和说明来自翻译文件。

`rooms.json` 保存房间、桌子位置和动作历史；`table-map-ids.yml` 保存插件使用的地图编号。启用收费对局后还会生成资金账本 `economy.json`。升级时保留这些文件，不在开服期间手工修改生成的数据。

## 可选经济与变量

Vault 和 PlaceholderAPI 都是可选的服务端插件，客户端不需要安装。它们的接口只用于编译，不打包进本插件。Vault 还需要可用的经济服务；兼容标准接口的经济插件均通过相同方式对接，具体实现仍需验证。

经济功能默认关闭。需要启用时修改 `config.yml` 并重启：

```yaml
economy:
  enabled: true
  stakes:
    enabled: true
    minimum: 1.0
    maximum: 1000.0
```

所有游戏共用管理员设置的正金额上下限。新房间金额默认为 **0**。房主在房间菜单设置每人金额，保存后清空全员准备；每人确认显示金额后，开局才扣款。机器人对局金额为 0。桌游分配玩家实际缴纳的奖池；德州筹码和麻将点数仍为局内分数。

中途主动退出视为认输，立即结束本局，其余对手平分奖池；斗地主确定地主后按阵营判负，叫地主前按个人结算。掉线或离开桌子所在世界时暂停操作，允许 `reconnect-seconds`（默认 120 秒）内返回；超时按认输处理。多人同时超时则共同判负，所有人均超时按平局退款。重新启动服务器后，恢复中的下注局重新给予一次完整重连宽限。分账按经济插件的小数精度，不能整除的最小货币单位按原座位顺序分配。

平局、管理员取消及开局失败退还确认扣除的金额。认输后退出者可以加入其他房间；原桌保留对手的结算页面，人员不全时须重新建房。正常结束后可以全员再次确认相同金额再战，每次再战是新的收费对局。房间列表显示每人赌注和满员奖池；余额及差额仅向本人显示。结算分别显示已付赌注、已收退款、已收奖池份额、净收支和待到账金额，已完成的支付不会因离开结果页面而撤销。

`economy.stakes.enabled` 控制桌游房主的金额设置。旧版固定费用房间和资金记录继续兼容读取；新建房间总是从金额 0 开始。

每局捕获金额与参与者。明确失败的退款、派奖每 30 秒或重启后重试。Vault 没有交易幂等编号，崩溃或提供者异常可能使交易结果未知；这类记录保留在`economy.json`，**不会自动重复执行**，须由管理员对照经济插件记录核查。损坏或无法写入的账本会阻止正金额对局并保留原文件。未决付款会阻止该玩家新开正金额局。桌游账本使用 schema 2 并兼容读取旧版 schema 1；有资金记录时不要直接降级到不支持 schema 2 的旧插件，降级版会拒绝读取该账本。

语言文件使用当前内置目录提供的语义键。离开提示按房间状态读取 `menu.leave.lobby`、`menu.leave.active`、`menu.leave.finished` 和 `menu.leave.refund`。

安装 PlaceholderAPI 后自动注册内置的 `3dgames` 扩展，`/papi reload` 后仍保留。可用于计分板、玩家列表或全息文字：

| 变量 | 含义 |
| --- | --- |
| `%3dgames_rooms%`、`%3dgames_players%` | 房间数、真人席位数，包含暂时离线席位 |
| `%3dgames_in_room%`、`%3dgames_room_id%`、`%3dgames_room_name%` | 是否入座、完整房间编号、本地化房间名称 |
| `%3dgames_game%`、`%3dgames_game_id%` | 本地化游戏名称、固定游戏标识 |
| `%3dgames_state%`、`%3dgames_state_id%` | 本地化房间状态、固定小写状态标识 |
| `%3dgames_room_players%`、`%3dgames_room_humans%`、`%3dgames_room_bots%`、`%3dgames_room_capacity%` | 总席位数、真人数、机器人数、容量 |
| `%3dgames_ready%`、`%3dgames_your_turn%`、`%3dgames_turn_player%` | 是否准备、是否轮到自己、当前行动玩家 |
| `%3dgames_economy_available%`、`%3dgames_balance%`、`%3dgames_balance_formatted%` | 经济服务是否可用、余额、经济插件格式化后的余额 |

房间数据每秒刷新；被请求的余额通过插件调度任务最多每五秒刷新一次，首次请求在下一次刷新前为空。没有经济服务时余额为空。未入座玩家的房间文字为空、人数为零、布尔值为 `false`；未知变量保持未解析。变量回调只读取不可变快照，不会读取隐藏手牌，也不会在回调里操作数据库或经济插件。

## 升级

停服并完整备份插件数据后替换 JAR，保留现有配置、自定义翻译、房间和其他插件。当前 schema 1 房间文件继续支持，已退役玩法的旧格式不自动转换。升级前可用候选 JAR 验证备份：

```sh
java -cp target/3DGames-1.0.1.jar GoldenEggOVO.TDGames.Multiplayer.room.RoomReplayVerifier /backup/3DGames/rooms.json
```

使用外部资源分发时同时更新匹配的 ZIP 和 URL；统一包与本地模式从 JAR 中补充缺少的文件。启动后检查房间恢复、菜单与桌面操作，再决定是否清理备份。
