# TeaNeko Render

**可选安装。** 在本地绘制田地、植株和机器，提供模型选框、图文教程和配方高亮。原版客户端仍可接受服务器资源包。

## 按客户端版本下载

按启动器里选择的 Minecraft Java 版下载。即使连接同一个服务器，26.2 和 26.3 也使用不同的 JAR。

| Minecraft | TeaNeko Render | 配套 Fabric API | 安装说明与校验 |
| --- | --- | --- | --- |
| **26.3** | [下载 1.2.0 稳定版](https://github.com/Tea-Neko-Party/TeaNeko-MC-Render/releases/download/v1.2.0/TeaNeko-Render-26.3-1.2.0.jar) | [0.170.0+26.3](https://maven.fabricmc.net/net/fabricmc/fabric-api/fabric-api/0.170.0+26.3/fabric-api-0.170.0+26.3.jar) | [安装指南](https://github.com/Tea-Neko-Party/TeaNeko-MC-Render/releases/tag/v1.2.0) · [SHA-256](https://github.com/Tea-Neko-Party/TeaNeko-MC-Render/releases/download/v1.2.0/TeaNeko-Render-26.3-1.2.0.jar.sha256) |
| **26.2** | [下载 1.2.0-beta.1 测试版](https://github.com/Tea-Neko-Party/TeaNeko-MC-Render/releases/download/v1.2.0-beta.1/TeaNeko-Render-26.2-1.2.0-beta.1.jar) | [0.161.2+26.2](https://maven.fabricmc.net/net/fabricmc/fabric-api/fabric-api/0.161.2+26.2/fabric-api-0.161.2+26.2.jar) | [安装指南](https://github.com/Tea-Neko-Party/TeaNeko-MC-Render/releases/tag/v1.2.0-beta.1) · [SHA-256](https://github.com/Tea-Neko-Party/TeaNeko-MC-Render/releases/download/v1.2.0-beta.1/TeaNeko-Render-26.2-1.2.0-beta.1.jar.sha256) |

其他版本请继续使用原版资源包。跨版本进服需要服务器提供相应支持。

## 安装

1. 关闭游戏，在启动器中选择对应游戏版本和 Fabric Loader 0.20.1，使用 Java 25。官方启动器可使用 [Fabric 安装器](https://fabricmc.net/use/installer/)。
2. 下载上表同一行的 TeaNeko Render 和 Fabric API，把两个 JAR 放进该实例的 `mods` 文件夹，无需解压。已装同版 Fabric API 可以沿用。每个实例只保留一个 TeaNeko Render。
3. 通过 Fabric 实例进入服务器。内置素材匹配且协商成功时可以省去服务器的可选资源包。若仍收到提示，请照常接受。用 `/teanekorender` 检查状态。

## 切换显示

| 客户端指令 | 作用 |
| --- | --- |
| `/teanekorender` | 检查当前显示方式 |
| `/teanekorender off` | 立即切回原版展示 |
| `/teanekorender on` | 重新请求本地绘制 |

开启 Iris 光影时通过游戏物品渲染流程绘制模型，关闭光影时复用本地网格。光影编译时，绘制超时按实际游戏刻判定。遇到不兼容或关闭本地绘制时会回到服务器展示。要卸载，请先退出游戏，再移出本实例中的 TeaNeko Render。

## 核对下载

从上表选择对应的 SHA-256 校验文件。两个版本的文件名、大小和摘要如下。

**26.2**　`TeaNeko-Render-26.2-1.2.0-beta.1.jar`，1,997,391 字节。

```text
50cc6cd11573c99fdb88f24222241fc2c979f6060865699e83221f7408a229fe
```

**26.3**　`TeaNeko-Render-26.3-1.2.0.jar`，1,998,643 字节。

```text
0555487e11f77a9927ec55c941a853b949b803ba24a26dd16c0d47e7ff77ebb5
```
