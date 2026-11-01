# Mac 小工具集合

这是 [Jingyuan Zheng](https://github.com/Jingyuan-Zheng) 开发、适配或维护的 32 个实用应用、扩展、脚本、词典和网页项目。

合集覆盖 macOS、Linux、浏览器和 Web。每个项目保留独立仓库，并提供各自的环境要求和安装说明。适配版和前端项目在条目中注明，上游组件保留各自的作者归属和许可证。

[English README](README.md)

## 原生 macOS 应用

| 项目 | 用途 | 形式 | 获取 |
| --- | --- | --- | --- |
| [Archive Peek](https://github.com/Jingyuan-Zheng/Archive-Peek) | 通过 Quick Look 浏览压缩包和磁盘镜像，无需挂载或完整解压。 | Quick Look 扩展 | [源码与使用说明](https://github.com/Jingyuan-Zheng/Archive-Peek#readme) |
| [Auto Filename Helper](https://github.com/Jingyuan-Zheng/AutoFilenameHelper) | 校验快捷指令生成的文件名建议，确认后重命名并避免覆盖现有文件。 | 原生 App + 快捷指令 | [源码与使用说明](https://github.com/Jingyuan-Zheng/AutoFilenameHelper#readme) |
| [Compare Files Viewer](https://github.com/Jingyuan-Zheng/CompareFilesViewer) | 展示快捷指令或其他比较工具提供的文件关系、版本顺序和证据。 | 原生结果查看器 | [源码与使用说明](https://github.com/Jingyuan-Zheng/CompareFilesViewer#readme) |
| [Display Layout](https://github.com/Jingyuan-Zheng/DisplayLayout) | 在双屏扩展桌面中，将副屏放置在主屏上、下、左或右侧。 | 原生 macOS App | [源码与使用说明](https://github.com/Jingyuan-Zheng/DisplayLayout#readme) |
| [Icon Finder](https://github.com/Jingyuan-Zheng/macos-icon-finder) | 浏览、复制系统及应用图标，并检查 Assets.car 资源目录。 | 原生 macOS App | [源码与使用说明](https://github.com/Jingyuan-Zheng/macos-icon-finder#readme) |
| [Mac Lite Translator for TranslateGemma](https://github.com/Jingyuan-Zheng/Mac-Lite-Translator_TranslateGemma) | 在 Apple Silicon Mac 上复用本地 TranslateGemma MLX 模型，快速翻译选中文本。 | 原生 macOS App + 快捷指令 | [源码与配置](https://github.com/Jingyuan-Zheng/Mac-Lite-Translator_TranslateGemma/blob/main/README-zh.md) |
| [MacHunt SwiftUI](https://github.com/Jingyuan-Zheng/MacHunt_SwiftUI) | 以原生 Swift 界面、SQLite FTS5 和增量索引搜索文件名；基于 MacHunt 重写。 | 原生 App + CLI 改写版 | [源码与使用说明](https://github.com/Jingyuan-Zheng/MacHunt_SwiftUI#readme) |
| [MixTeX LaTeX OCR for macOS](https://github.com/Jingyuan-Zheng/MixTeX-Latex-OCR-MacOS) | 使用本地 CPU 推理，把图片中的公式、表格和中英文混排内容转换成可编辑的 LaTeX。 | macOS OCR App 适配版 | [最新 Release](https://github.com/Jingyuan-Zheng/MixTeX-Latex-OCR-MacOS/releases/latest) |
| [PDF Page Extractor](https://github.com/Jingyuan-Zheng/PDF-Page-Extractor) | 通过 App 和 Finder 快速操作预览 PDF、选择页面并导出 PNG 图片。 | 原生 App + Finder 快速操作 | [源码与使用说明](https://github.com/Jingyuan-Zheng/PDF-Page-Extractor#readme) |
| [Text Tray](https://github.com/Jingyuan-Zheng/TextTray) | 不用打开完整编辑器，就能快速查看、编辑、统计、清理、翻译和保存临时文本。 | 原生 macOS App | [最新 Release](https://github.com/Jingyuan-Zheng/TextTray/releases/latest) |
| [Translate Document Quick Action](https://github.com/Jingyuan-Zheng/translate-document-quick-action) | 直接从 Finder 翻译文档、PDF 和图片，也可转录音视频、调整图片以及生成可搜索 PDF。 | Finder 快速操作 + 原生 App | [最新 Release](https://github.com/Jingyuan-Zheng/translate-document-quick-action/releases/latest) |
| [View Media Info](https://github.com/Jingyuan-Zheng/View-Media-Info) | 查看照片、视频、音频和 Live Photo 元数据，不修改源文件。 | 原生 App + Finder 快速操作 | [源码与使用说明](https://github.com/Jingyuan-Zheng/View-Media-Info#readme) |
| [What File Is This](https://github.com/Jingyuan-Zheng/What-File-Is-This) | 展示 Finder 快捷指令传入的 AI 文件分析结果。 | 原生结果查看器 | [源码与使用说明](https://github.com/Jingyuan-Zheng/What-File-Is-This#readme) |

## Linux 桌面工具

| 项目 | 用途 | 形式 | 获取 |
| --- | --- | --- | --- |
| [Fast Translate — Hot Reload Edition](https://github.com/Jingyuan-Zheng/fast-translate-hot-reload) | 基于 translate-assistant 改造，在 GNOME 中提供选中文字翻译、悬浮窗口和运行时热更新。 | GNOME Shell 扩展改造版 | [源码与使用说明](https://github.com/Jingyuan-Zheng/fast-translate-hot-reload#readme) |
| [LiveCaptions Nemotron](https://github.com/Jingyuan-Zheng/LiveCaptions-Nemotron) | 基于 LiveCaptions 适配 Nemotron 流式语音识别，并可使用本地 Ollama 翻译。 | GTK4 桌面 App 适配版 | [源码与使用说明](https://github.com/Jingyuan-Zheng/LiveCaptions-Nemotron#readme) |
| [Omdrop Desktop](https://github.com/Jingyuan-Zheng/omdrop-desktop) | 通过 GNOME 面板和 Nautilus 发送窗口使用 Omdrop；需另装 CLI 和兼容的无线后端。 | GNOME Shell + GTK4 前端 | [源码与使用说明](https://github.com/Jingyuan-Zheng/omdrop-desktop#readme) |
| [Vicinae Local MDict](https://github.com/Jingyuan-Zheng/vicinae-local-mdict) | 在 Vicinae 中检索本地 MDX/MDD 词典，支持富文本释义和选中文字查词。 | Vicinae 扩展 + Python 工作进程 | [源码与使用说明](https://github.com/Jingyuan-Zheng/vicinae-local-mdict#readme) |

## 浏览器辅助工具

| 项目 | 用途 | 形式 | 获取 |
| --- | --- | --- | --- |
| [BewlyBewly for Safari](https://github.com/Jingyuan-Zheng/BewlyBewly_Safari) | 在 Safari 中使用经过打包适配的 BewlyBewly B 站界面优化扩展。 | Safari 扩展适配版 | [最新 Release](https://github.com/Jingyuan-Zheng/BewlyBewly_Safari/releases/latest) |
| [ChatGPT 对话导出 Markdown](https://github.com/Jingyuan-Zheng/ChatGPT-To-Markdown-UserScript) | 把 ChatGPT 对话导出为标准 Markdown，并保留代码、公式和链接。 | Userscript 脚本 | [从 Greasy Fork 安装](https://greasyfork.org/zh-CN/scripts/529601) |
| [No New Tab](https://github.com/Jingyuan-Zheng/No-New-Tab) | 阻止已支持的网站强制打开新标签页，让链接留在当前标签页。 | Userscript 脚本 | [从 GitHub 安装](https://github.com/Jingyuan-Zheng/No-New-Tab/raw/main/no_new_tab.user.js) |
| [Safari 中文字体回退修复](https://github.com/Jingyuan-Zheng/Safari-CJK-Font-Fallback-Fix) | 修复中文网页意外回退成宋体的问题，同时保留网站真正需要的中文衬线字体。 | Safari 用户样式表 | [源码与安装说明](https://github.com/Jingyuan-Zheng/Safari-CJK-Font-Fallback-Fix#readme) |

## 词典与输入

| 项目 | 用途 | 形式 | 获取 |
| --- | --- | --- | --- |
| [ABC Custom Keyboard](https://github.com/Jingyuan-Zheng/ABC-Custom-Keyboard) | 保持标准美式键位，同时快速输入欧洲语言字母、希腊字母、拼音声调、数学和技术符号。 | macOS 输入源 | [最新 Release](https://github.com/Jingyuan-Zheng/ABC-Custom-Keyboard/releases/latest) |
| [The Little Dict for macOS](https://github.com/Jingyuan-Zheng/The-Little-Dict-macOS) | 在 macOS 词典、Spotlight 和三指查词中使用 The Little Dict。 | Apple Dictionary 词典包 | [项目说明](https://github.com/Jingyuan-Zheng/The-Little-Dict-macOS#readme) |
| [Ġabra Maltese Dictionary](https://github.com/Jingyuan-Zheng/gabra-maltese-dictionary) | 通过 MDX 阅读器或 macOS 原生词典离线查询马耳他语；包含 21,083 条源记录，原生版支持约 450 万可检索词形。 | MDX + Apple Dictionary | [源码与下载](https://github.com/Jingyuan-Zheng/gabra-maltese-dictionary#readme) |

## 文件处理与自动化

| 项目 | 用途 | 形式 | 获取 |
| --- | --- | --- | --- |
| [Eject Disk Images](https://github.com/Jingyuan-Zheng/Eject-Disk-Images) | 一次弹出已挂载的磁盘镜像，保留普通外置磁盘。 | 快捷指令 + AppleScript | [源码与使用说明](https://github.com/Jingyuan-Zheng/Eject-Disk-Images#readme) |
| [Finder Folder Sizes](https://github.com/Jingyuan-Zheng/finder-folder-sizes) | 为文件夹树中已有的 Finder 列表视图记录启用“计算所有大小”。 | Python 命令行 + 可选快速操作 | [源码与使用说明](https://github.com/Jingyuan-Zheng/finder-folder-sizes#readme) |
| [Gallery Organizer](https://github.com/Jingyuan-Zheng/gallery-organizer) | 整理本地媒体、检测重复文件、配对 Live Photo 与附属文件，并执行批处理任务。 | Python Web、命令行及终端界面 | [源码与使用说明](https://github.com/Jingyuan-Zheng/gallery-organizer#readme) |

## 开发与 Agent 工具

| 项目 | 用途 | 形式 | 获取 |
| --- | --- | --- | --- |
| [dmg-maker](https://github.com/Jingyuan-Zheng/dmg-maker) | 使用背景图片和精确的图标位置，为 macOS App 制作自定义 DMG 安装盘。 | Bash 构建工具 | [源码与用法](https://github.com/Jingyuan-Zheng/dmg-maker#readme) |
| [MDX to macOS Dictionary Skill](https://github.com/Jingyuan-Zheng/mdx-to-macos-dictionary-skill) | 通过 Agent 工作流将 MDX 转为 macOS 原生词典，并打包 DMG 安装盘。 | Agent Skill | [源码与使用说明](https://github.com/Jingyuan-Zheng/mdx-to-macos-dictionary-skill#readme) |
| [SpotlightShell](https://github.com/Jingyuan-Zheng/SpotlightShell) | 从 Spotlight 和快捷指令运行 Shell 命令，支持输出报告、超时处理和转交 Terminal。 | 原生 App + AppIntents | [源码与使用说明](https://github.com/Jingyuan-Zheng/SpotlightShell#readme) |

## 网站模板与组件

| 项目 | 用途 | 形式 | 获取 |
| --- | --- | --- | --- |
| [Apple-Style Web Clock Widget](https://github.com/Jingyuan-Zheng/apple-style-web-clock-widget) | 嵌入无依赖的双时区时钟，支持 IANA 时区与主题感知表盘。 | JavaScript + CSS 组件 | [源码与使用说明](https://github.com/Jingyuan-Zheng/apple-style-web-clock-widget#readme) |
| [Liquid Stack](https://github.com/Jingyuan-Zheng/Liquid-Stack) | 使用基于 Stack 主题扩展的可复用模板构建双语 Hugo 网站。 | Hugo 网站模板 | [源码与使用说明](https://github.com/Jingyuan-Zheng/Liquid-Stack#readme) |

## 安装与安全

不同项目的系统要求和安装方式不同，请在安装前阅读对应仓库的 README 与 Release 说明。部分 App 从 Mac App Store 之外分发，可能没有经过 Apple 公证；如果 macOS 阻止运行，请先检查源码并按照对应项目的说明处理。

## 关于这个仓库

这是一个索引仓库，不是把所有源码合并到一起的 monorepo。Bug、功能建议和代码贡献请提交到对应工具自己的仓库。项目列表同时保存在 [`projects.json`](projects.json)，便于生成其他索引或自动检查链接。

各项目使用自己的许可证与声明；本集合原创的说明文字和元数据采用 [MIT License](LICENSE)。
