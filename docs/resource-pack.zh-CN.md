# 3DGames · 资源包

[返回项目首页](../README.zh-CN.md) · [English](resource-pack.md)

## 可选资源包

新安装时，将本插件和 CraftEngine 的 JAR 放入 `plugins/` 后启动即可。插件自动补充 `plugins/CraftEngine/resources/3dgames/` 下缺少的注册文件和内置物品条目，保留现有自定义条目，将桌游素材加入 CraftEngine 统一资源包，复用其下载服务。CraftEngine 默认的自托管 `port: auto` 复用 Minecraft 游戏端口，普通直连服务器不需要额外开放 8137。

默认配置如下；已有明确的配置保留，切换旧安装时修改后重启：

```yaml
rendering:
  mode: auto
  resource-pack:
    source: craftengine
```

CraftEngine 已有的资源内容与托管配置保留。如果它的托管被关闭，或服务器使用 Velocity／BungeeCord、特殊端口映射，需要按 CraftEngine 的托管说明配置玩家可访问的地址。插件不会自动改写其他插件的网络配置。

资源包重建期间，请等待完成后再执行 CraftEngine 的其他重载或生成指令。

首次启用时，插件将内置素材释放到 `plugins/3DGames/resource-pack/`，生成 `plugins/3DGames/resource-pack.zip` 作为统一包的输入。实际下载的是 CraftEngine 生成的完整统一包。更新插件时只补充缺少的默认文件，已有自定义图片不会被覆盖。

**日常换图不需要编译，也不需要 Python、Maven 或替换 JAR：**

1. 在服务端资源文件夹中覆盖同名、同路径的图片，例如 `assets/3dgames/textures/item/tabletop/color_eight/color_eight_blue_2_face.png`。
2. 执行 `/3dgames reload-pack`，需要管理员权限；控制台也可执行。
3. 插件在后台校验和打包，再重建并发布 CraftEngine 统一包，为已启用资源包的在线玩家加载新版。图片或 JSON 损坏时保留原包；桌游内容没有变化时不重复下发。房间和玩家选择保持不变。其他 CraftEngine 内容的修改使用它自己的重载指令。

资源来源默认使用 `craftengine`，仅填写 `url` 不会自动切换到外部模式。独立托管可指定 `source: local`；已有 HTTP／HTTPS 服务可指定 `source: external`，并填写与 JAR 内置校验值匹配的交付 ZIP 直链。修改资源来源后重启。

独立模式 `source: local` 使用 `local.bind-address`、`local.port` 和 `local.public-url`。默认监听 `0.0.0.0:8137`；公开地址为空时使用玩家进服地址与下载端口。这种独立托管方式需要开放下载端口，或将公开 HTTP(S) 地址的 `/3dgames/` 反向代理到独立服务。

默认 `auto` 在启动时检测 CraftEngine：已启用则选择 `mixed`，未安装或未启用则选择 `vanilla`。已有明确的模式设置保持不变，升级旧配置时可手动改成 `auto`。安装或移除 CraftEngine 后重启以重新检测。

`vanilla` 无需 CraftEngine 或资源包。`mixed` 允许玩家单独开关桌游显示，资源包不可用时显示原版。关闭开关只撤回本插件发出的加载请求；CraftEngine 或其他插件自行发送的包继续由它们管理。`resource-pack` 要求资源包加载成功、模型注册就绪后才能进行游戏。三种显式模式仍可用于手动覆盖自动选择。修改游戏逻辑、增加资源标识或更改原版头颅纹理仍需更新插件；此重载命令处理客户端资源包的图片、模型与音效。
