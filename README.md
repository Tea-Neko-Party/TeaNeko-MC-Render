# TeaNeko Render

在大片育种田旁，用电脑直接绘制田面、架子和植株。**可选安装**。原版玩家进服时接受服务器资源包就能正常游玩。

## 按客户端版本下载

按启动器里选择的 Minecraft Java 版下载。即使连接同一个服务器，26.2 和 26.3 也使用不同的 JAR。

| Minecraft | TeaNeko Render | 配套 Fabric API | 安装说明与校验 |
| --- | --- | --- | --- |
| **26.3** | [下载 1.0.0 稳定版](https://github.com/Tea-Neko-Party/TeaNeko-MC-Render/releases/download/v1.0.0/TeaNeko-Render-26.3-1.0.0.jar) | [0.170.0+26.3](https://maven.fabricmc.net/net/fabricmc/fabric-api/fabric-api/0.170.0+26.3/fabric-api-0.170.0+26.3.jar) | [安装指南](https://github.com/Tea-Neko-Party/TeaNeko-MC-Render/releases/tag/v1.0.0) · [SHA-256](https://github.com/Tea-Neko-Party/TeaNeko-MC-Render/releases/download/v1.0.0/TeaNeko-Render-26.3-1.0.0.jar.sha256) |
| **26.2** | [下载 1.1.0-beta.1 测试版](https://github.com/Tea-Neko-Party/TeaNeko-MC-Render/releases/download/v1.1.0-beta.1/TeaNeko-Render-26.2-1.1.0-beta.1.jar) | [0.161.2+26.2](https://maven.fabricmc.net/net/fabricmc/fabric-api/fabric-api/0.161.2+26.2/fabric-api-0.161.2+26.2.jar) | [安装指南](https://github.com/Tea-Neko-Party/TeaNeko-MC-Render/releases/tag/v1.1.0-beta.1) · [SHA-256](https://github.com/Tea-Neko-Party/TeaNeko-MC-Render/releases/download/v1.1.0-beta.1/TeaNeko-Render-26.2-1.1.0-beta.1.jar.sha256) |

其他版本请继续使用原版资源包。跨版本进服需要服务器提供相应支持。

## 安装

1. 关闭游戏，在启动器中选择对应游戏版本和 Fabric Loader 0.20.1，使用 Java 25。官方启动器可使用 [Fabric 安装器](https://fabricmc.net/use/installer/)。
2. 下载上表同一行的 TeaNeko Render 和 Fabric API，把两个 JAR 放进该实例的 `mods` 文件夹，无需解压。已装同版 Fabric API 可以沿用。每个实例只保留一个 TeaNeko Render。
3. 通过刚才的 Fabric 实例启动游戏，进入服务器并接受资源包。输入 `/teanekorender`，看到“本地外观”就表示已经生效。

## 切换显示

| 客户端指令 | 作用 |
| --- | --- |
| `/teanekorender` | 检查当前显示方式 |
| `/teanekorender off` | 立即切回原版展示 |
| `/teanekorender on` | 重新请求本地绘制 |

如果显示“当前使用原版外观”，请先确认资源包加载完成。暂时无法切换时也能照常种植和收获。要卸载，关闭游戏后从该实例的 `mods` 文件夹移出 TeaNeko Render 即可。

## 核对下载

从上表选择对应的 SHA-256 校验文件。两个版本的文件名、大小和摘要如下。

**26.2**　`TeaNeko-Render-26.2-1.1.0-beta.1.jar`，84,836 字节。

```text
d01c8ef100eb4041558b14df96d8def1de1c7b189c873fcdffac022365ef3773
```

**26.3**　`TeaNeko-Render-26.3-1.0.0.jar`，82,985 字节。

```text
b5ee7db8480834bdb36ed3539177b2a92b67bed1bdaa6e9862d91651f84f8789
```
