# Mac 小工具集合

这是 [Jingyuan Zheng](https://github.com/Jingyuan-Zheng) 开发、适配和维护的实用 macOS 小工具集合。

这些项目主要解决日常使用中的小麻烦：临时处理文本、在 Finder 中批量处理文件、本地翻译、多语言输入、系统原生词典查词、改善网页阅读、导出对话，以及减少浏览器里不必要的新标签页。每个工具保留独立仓库，方便分别下载、使用和维护。

[English README](README.md)

## 原生 macOS 工具

| 项目 | 用途 | 形式 | 获取 |
| --- | --- | --- | --- |
| [Text Tray](https://github.com/Jingyuan-Zheng/TextTray) | 不用打开完整编辑器，就能快速查看、编辑、统计、清理、翻译和保存临时文本。 | 原生 macOS App | [最新 Release](https://github.com/Jingyuan-Zheng/TextTray/releases/latest) |
| [Translate Document Quick Action](https://github.com/Jingyuan-Zheng/translate-document-quick-action) | 直接从 Finder 翻译文档、PDF 和图片，也可转录音视频、调整图片以及生成可搜索 PDF。 | Finder 快速操作 + 原生 App | [最新 Release](https://github.com/Jingyuan-Zheng/translate-document-quick-action/releases/latest) |
| [Mac Lite Translator for TranslateGemma](https://github.com/Jingyuan-Zheng/Mac-Lite-Translator_TranslateGemma) | 在 Apple Silicon Mac 上复用本地 TranslateGemma MLX 模型，快速翻译选中文本。 | 原生 macOS App + 快捷指令 | [源码与配置](https://github.com/Jingyuan-Zheng/Mac-Lite-Translator_TranslateGemma/blob/main/README-zh.md) |
| [MixTeX LaTeX OCR for macOS](https://github.com/Jingyuan-Zheng/MixTeX-Latex-OCR-MacOS) | 使用本地 CPU 推理，把图片中的公式、表格和中英文混排内容转换成可编辑的 LaTeX。 | macOS OCR App 适配版 | [最新 Release](https://github.com/Jingyuan-Zheng/MixTeX-Latex-OCR-MacOS/releases/latest) |
| [ABC Custom Keyboard](https://github.com/Jingyuan-Zheng/ABC-Custom-Keyboard) | 保持标准美式键位，同时快速输入欧洲语言字母、希腊字母、拼音声调、数学和技术符号。 | macOS 输入源 | [最新 Release](https://github.com/Jingyuan-Zheng/ABC-Custom-Keyboard/releases/latest) |
| [The Little Dict for macOS](https://github.com/Jingyuan-Zheng/The-Little-Dict-macOS) | 在 macOS 词典、Spotlight 和三指查词中使用 The Little Dict。 | Apple Dictionary 词典包 | [项目说明](https://github.com/Jingyuan-Zheng/The-Little-Dict-macOS#readme) |
| [Ġabra Maltese Dictionary for macOS](https://github.com/Jingyuan-Zheng/gabra-maltese-macos-dictionary) | 在 macOS 中原生查询马耳他语，包含 2.1 万个词条和 450 万种词形。 | Apple Dictionary 词典包 | [最新 Release](https://github.com/Jingyuan-Zheng/gabra-maltese-macos-dictionary/releases/latest) |

## 浏览器辅助工具

| 项目 | 用途 | 形式 | 获取 |
| --- | --- | --- | --- |
| [BewlyBewly for Safari](https://github.com/Jingyuan-Zheng/BewlyBewly_Safari) | 在 Safari 中使用经过打包适配的 BewlyBewly B 站界面优化扩展。 | Safari 扩展适配版 | [最新 Release](https://github.com/Jingyuan-Zheng/BewlyBewly_Safari/releases/latest) |
| [Safari 中文字体回退修复](https://github.com/Jingyuan-Zheng/Safari-CJK-Font-Fallback-Fix) | 修复中文网页意外回退成宋体的问题，同时保留网站真正需要的中文衬线字体。 | Safari 用户样式表 | [源码与安装说明](https://github.com/Jingyuan-Zheng/Safari-CJK-Font-Fallback-Fix#readme) |
| [No New Tab](https://github.com/Jingyuan-Zheng/No-New-Tab) | 阻止已支持的网站强制打开新标签页，让链接留在当前标签页。 | Userscript 脚本 | [从 GitHub 安装](https://github.com/Jingyuan-Zheng/No-New-Tab/raw/main/no_new_tab.user.js) |
| [ChatGPT 对话导出 Markdown](https://github.com/Jingyuan-Zheng/ChatGPT-To-Markdown-UserScript) | 把 ChatGPT 对话导出为标准 Markdown，并保留代码、公式和链接。 | Userscript 脚本 | [从 Greasy Fork 安装](https://greasyfork.org/zh-CN/scripts/529601) |

## 开发者工具

| 项目 | 用途 | 形式 | 获取 |
| --- | --- | --- | --- |
| [dmg-maker](https://github.com/Jingyuan-Zheng/dmg-maker) | 使用背景图片和精确的图标位置，为 macOS App 制作自定义 DMG 安装盘。 | Bash 构建工具 | [源码与用法](https://github.com/Jingyuan-Zheng/dmg-maker#readme) |

## 按需求选择

- **临时处理文本：** [Text Tray](https://github.com/Jingyuan-Zheng/TextTray)
- **从 Finder 处理文件：** [Translate Document Quick Action](https://github.com/Jingyuan-Zheng/translate-document-quick-action)
- **使用本地模型进行隐私翻译：** [Mac Lite Translator for TranslateGemma](https://github.com/Jingyuan-Zheng/Mac-Lite-Translator_TranslateGemma)
- **把图片中的公式和表格转为 LaTeX：** [MixTeX LaTeX OCR for macOS](https://github.com/Jingyuan-Zheng/MixTeX-Latex-OCR-MacOS)
- **输入多语言字符和学术符号：** [ABC Custom Keyboard](https://github.com/Jingyuan-Zheng/ABC-Custom-Keyboard)
- **使用系统原生离线词典：** [The Little Dict for macOS](https://github.com/Jingyuan-Zheng/The-Little-Dict-macOS)
- **原生查询马耳他语：** [Ġabra Maltese Dictionary for macOS](https://github.com/Jingyuan-Zheng/gabra-maltese-macos-dictionary)
- **在 Safari 使用 BewlyBewly：** [BewlyBewly for Safari](https://github.com/Jingyuan-Zheng/BewlyBewly_Safari)
- **修复 Safari 中文字体混乱：** [Safari 中文字体回退修复](https://github.com/Jingyuan-Zheng/Safari-CJK-Font-Fallback-Fix)
- **减少浏览器里不必要的新标签页：** [No New Tab](https://github.com/Jingyuan-Zheng/No-New-Tab)
- **把 ChatGPT 对话存成 Markdown：** [ChatGPT 对话导出 Markdown](https://github.com/Jingyuan-Zheng/ChatGPT-To-Markdown-UserScript)
- **把 macOS App 打包成自定义 DMG：** [dmg-maker](https://github.com/Jingyuan-Zheng/dmg-maker)

## 安装与安全

不同项目的系统要求和安装方式不同，请在安装前阅读对应仓库的 README 与 Release 说明。部分 App 从 Mac App Store 之外分发，可能没有经过 Apple 公证；如果 macOS 阻止运行，请先检查源码并按照对应项目的说明处理。

## 关于这个仓库

这是一个索引仓库，不是把所有源码合并到一起的 monorepo。Bug、功能建议和代码贡献请提交到对应工具自己的仓库。项目列表同时保存在 [`projects.json`](projects.json)，便于生成其他索引或自动检查链接。

各项目使用自己的许可证与声明；本集合原创的说明文字和元数据采用 [MIT License](LICENSE)。
