# Right+ (RightPlus App)

<p align="center">
  <img src="assets/logo.svg" width="96" height="96" alt="Right+ Logo">
</p>

<p align="center">
  <b>Mac 不能剪切文件？Right+ 把它带回来了——还有新建文件、钉选应用、复制路径，全在右键菜单里。</b>
</p>
<p align="center">
  免费、零遥测。原生 Swift，macOS 15.0+。
</p>

<p align="center">
  <b>简体中文</b> | <a href="README.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/jixiaoyong/RightPlus-App/releases/latest"><img src="https://img.shields.io/github/v/release/jixiaoyong/RightPlus-App?color=blue&label=Latest%20Release" alt="Latest Release"></a>
  <img src="https://img.shields.io/badge/Platform-macOS%2015.0%2B-lightgrey" alt="macOS 15.0+">
  <img src="https://img.shields.io/badge/Arch-Apple%20Silicon%20%7C%20Intel-success" alt="Architecture"></p>

---

## 简介

**Right+** 是一款极简原生的 macOS Finder 右键菜单扩展，基于 Swift 与 Apple 原生 `FIFinderSync` 框架。它把 Finder 缺失的功能补回来——剪切/粘贴、新建文件、钉选应用——无冗余常驻服务，内存占用极低。

### 核心亮点

- **Windows 式剪切 / 粘贴到这里**：剪切只记账不动文件，粘贴时才真正移动，中途退出或崩溃也不会丢数据。已剪切项目带剪刀徽章，粘贴绝不覆盖同名文件（自动改名），跨盘粘贴先校验复制结果再删除源文件。
- **常用文件快速新建**：支持快速新建 Markdown (`.md`)、Word (`.docx`)、Excel (`.xlsx`)、PPT (`.pptx`)、纯文本 (`.txt`)、Shell (`.sh`)、Python (`.py`) 等文件；支持自定义模版，同名自动递增命名，安全不覆盖。
- **常用应用快速唤起**：将日常必备的高频编辑器（VS Code、Sublime Text、Typora、Xcode 等）固定在右键，支持应用实时搜索与分类筛选。
- **多选批量复制路径 / 文件名**：一键提取所选文件的绝对 POSIX 路径或文件名，复制时在当前鼠标屏幕中央底部弹出超薄毛玻璃（`.ultraThinMaterial`）HUD 胶囊提示，带路径智能折叠与轻柔音效。
- **所在目录直达终端**：右键快速在系统终端或 iTerm2 中直接定位当前文件所在目录。
- **原生双架构深度优化**：分别为 Apple Silicon (M 系列芯片) 与 Intel 架构提供原生独立安装包。内置图标内存缓存与异步预热机制，彻底消除菜单弹出延迟。
- **100% 离线与隐私安全**：绝无网络通信、绝不上报数据，所有配置与缓存严格保留在本机。

---

## 下载与安装

### 1. 下载

请前往 [GitHub Releases](https://github.com/jixiaoyong/RightPlus-App/releases/latest) 下载对应架构的最新版安装包：
- **Apple Silicon (M系列芯片)**：下载 `RightPlus-0.2.0-arm64.zip`
- **Intel 芯片**：下载 `RightPlus-0.2.0-x86_64.zip`

### 2. 安装步骤

1. 双击解压下载的 zip 压缩包，获得 `RightPlus.app`。
2. 将 `RightPlus.app` 拖入系统 **访达 -> 应用程序 (Applications)** 目录。
3. **解除 Gatekeeper 安全隔离（仅首次需要）**：
   本项目短期内未加入 Apple Developer 开发者计划（未签名公证），若首次启动提示“无法验证开发者”或“损坏”，打开 **终端 (Terminal)** 运行一次以下命令即可：
   ```bash
   xattr -cr /Applications/RightPlus.app
   ```
4. **启用访达扩展**：
   - 启动 `RightPlus.app`；
   - 打开 macOS **系统设置 -> 隐私与安全性 -> 扩展 -> 访达扩展**；
   - 勾选启用 **Right+**；
   - 若扩展未立即出现，可在终端执行 `killall Finder` 刷新访达缓存。

---

## 官方展示页

- 在线访问：[https://jixiaoyong.github.io/RightPlus-App/](https://jixiaoyong.github.io/RightPlus-App/)

---

## 反馈与建议

如果您在使用过程中遇到任何问题或有新功能构想，欢迎随时提交 [Issues](https://github.com/jixiaoyong/RightPlus-App/issues)。
