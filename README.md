# SlimyTreeTaps · 天工开物维护版

本仓库 fork 自 [SlimefunGuguProject/SlimyTreeTaps](https://github.com/SlimefunGuguProject/SlimyTreeTaps)（原作者项目：[Slimefun-Addon-Community/SlimyTreeTaps](https://github.com/Slimefun-Addon-Community/SlimyTreeTaps)），基于上游 `a73f9ea`。`tiangong` 分支是 MiaoMC「天工开物」服务器使用的版本，下方保留上游原有说明。

## 相对上游的改动

### 修复
- **展示框中的魔镜无视保护，访客可借此传送**：魔镜监听器不跳过已取消的事件，也不检查保护；岛主把绑定好的魔镜放进展示框后，无交互权限的访客右键展示框仍会被传送到绑定点。现在监听改为 `HIGH` 优先级并忽略已取消的事件，同时检查 `INTERACT_ENTITY` 权限。
- **橡胶的指南配方与实际加工不一致**：指南显示 1 份粘性树脂制作橡胶，橡胶工厂实际需要 2 份。指南配方改为 2 份粘性树脂；加工配方与后续生塑料、塑料片的加工不变。

### 兼容与构建
- Slimefun RC-27 依赖的 groupId 由 `com.github.Slimefun` 改为发布坐标 `com.github.slimefun`。

## 验证
本版未附自动化测试。

## 构建
使用 Maven 执行 `mvn clean package`（编译目标 Java 8）。依赖 `com.github.slimefun:Slimefun4:RC-27`（provided）。

## 许可证
沿用上游 MIT，见 LICENSE。

---

> 以下为上游原 README。

# SlimyTreeTaps 粘液木龙头

SlimyTreeTaps 是一个 Slimefun4 附属插件。
你需要安装 Slimefun4 才能让此插件运行。

SlimyTreeTaps 受到知名模组 [工业2](https://www.curseforge.com/minecraft/mc-mods/industrial-craft) 的启发，它向 Slimefun 添加了木龙头。
对着任何原木使用木龙头，即可获取树脂。然后你可以将其制成塑料。

这向 Slimefun 添加了一个获取塑料备用的方法。

该附属也添加了一些魔法相关物品，比如琥珀、魔镜以及其他琥珀相关的物品。

## 下载 SlimyTreeTaps

[下载 SlimyTreeTaps](https://resources.guizhanss.com/plugin/SlimyTreeTaps)

## Discord

你可以在Discord上找到Slimefun社区!
点击下方的图片即可加入我们的服务器。你可以讨论本插件、提问题或给出宝贵的建议。

<p align="center">
  <a href="https://discord.gg/fsD4Bkh">
    <img src="https://img.shields.io/discord/565557184348422174?color=7289DA&label=Discord&style=for-the-badge" alt="Discord Invite"/>
  </a>
</p>

## 开源
本项目以[MIT协议](/LICENSE)开源。
