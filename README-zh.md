<p align="center">
  <img src="resources/info-zh.png" width="350">
</p>

# Jasmine Island

[English](./README.md) | 简体中文

**Jasmine Island 是 WinIsland 的一个分支。**

它是 [Jasmine Client](https://github.com/JasmineMods/Jasmine)（Minecraft Fabric 客户端）的附属项目。本项目不属于 WinIslandProject 组织，也未获得 WinIsland 作者的支持、认可或维护。

本分支正在与 Jasmine Client 做深度适配，并将提供两种形态：**Windows** 版本和 **Minecraft 模组**（Fabric 与 NeoForge）。

## 设计方向

Jasmine Island **不打算跟随 Apple 的灵动岛**，也不会去模仿 iOS 的观感。上游项目的外观以灵动岛为蓝本，本分支保留「常驻悬浮岛」这个思路，但视觉语言完全自成一套，围绕 Jasmine 的风格来设计。

也就是说，上游的截图和样式已经不能代表本项目。随着设计推进，布局、动效和配色还会进一步拉开差距。

## 状态

目前聚焦 Windows 版本，可以正常使用。Minecraft 模组处于计划中，尚未发布。在两个目标平台和新设计逐步打通的过程中，界面和插件接口都可能变动。

## 下载

构建产物发布在 [releases 页面](https://github.com/JasmineMods/Jasmine-Island/releases/)。安装包使用自签名证书签名，Windows 首次运行时会显示 SmartScreen 警告，运行前请确认文件来源。

## 构建项目

安装包含 **Cargo** 的 **Rust** 工具链，然后运行：

```cmd
git clone https://github.com/JasmineMods/Jasmine-Island.git

cd Jasmine-Island

cargo build --release
```

## 与 WinIsland 的关系

本仓库从 WinIsland 的源码树起步，并保留其提交历史。分叉点之前的所有内容都是 WinIsland 贡献者的工作；在此之后所做的修改与他们无关。本分支的问题请提交到本仓库，而不是上游。

## 隐私

Jasmine Island 不收集任何遥测数据。有关其处理的信息及需要联网的功能，请参阅[隐私政策](PRIVACY-zh.md)。

## 许可证

本项目采用 [GNU General Public License v3.0](LICENSE) 许可证，继承自 WinIsland。作为衍生作品，本项目保持同一许可证，并保留原有的版权声明。
