# Mac Utilities Collection

A curated collection of small, practical macOS tools built, adapted, and maintained by [Jingyuan Zheng](https://github.com/Jingyuan-Zheng).

These projects focus on everyday friction: temporary text work, Finder automation, private local translation, multilingual typing, native dictionary lookup, browser readability, conversation export, and calmer web browsing. Each tool lives in its own repository so it can be downloaded, used, and maintained independently.

[简体中文](README.zh-CN.md)

## Native macOS Tools

| Project | What it helps you do | Format | Get it |
| --- | --- | --- | --- |
| [Text Tray](https://github.com/Jingyuan-Zheng/TextTray) | Quickly view, edit, count, clean, translate, and save temporary text without opening a full editor. | Native macOS app | [Latest release](https://github.com/Jingyuan-Zheng/TextTray/releases/latest) |
| [Translate Document Quick Action](https://github.com/Jingyuan-Zheng/translate-document-quick-action) | Translate documents, PDFs, and images from Finder; also transcribe media, resize images, and create searchable PDFs. | Finder Quick Actions + native app | [Latest release](https://github.com/Jingyuan-Zheng/translate-document-quick-action/releases/latest) |
| [Mac Lite Translator for TranslateGemma](https://github.com/Jingyuan-Zheng/Mac-Lite-Translator_TranslateGemma) | Translate selected text locally on Apple Silicon with a reusable TranslateGemma MLX model. | Native macOS app + Shortcuts | [Source and setup](https://github.com/Jingyuan-Zheng/Mac-Lite-Translator_TranslateGemma#readme) |
| [MixTeX LaTeX OCR for macOS](https://github.com/Jingyuan-Zheng/MixTeX-Latex-OCR-MacOS) | Turn formulas, tables, and mixed Chinese-English text in images into editable LaTeX with local CPU inference. | macOS OCR app adaptation | [Latest release](https://github.com/Jingyuan-Zheng/MixTeX-Latex-OCR-MacOS/releases/latest) |
| [ABC Custom Keyboard](https://github.com/Jingyuan-Zheng/ABC-Custom-Keyboard) | Keep the standard US layout while adding mnemonic access to European characters, Greek, pinyin tones, math, and technical symbols. | macOS input source | [Latest release](https://github.com/Jingyuan-Zheng/ABC-Custom-Keyboard/releases/latest) |
| [The Little Dict for macOS](https://github.com/Jingyuan-Zheng/The-Little-Dict-macOS) | Use The Little Dict through macOS Dictionary, Spotlight, and three-finger Look Up. | Apple Dictionary package | [Project page](https://github.com/Jingyuan-Zheng/The-Little-Dict-macOS#readme) |
| [Ġabra Maltese Dictionary for macOS](https://github.com/Jingyuan-Zheng/gabra-maltese-macos-dictionary) | Look up Maltese words natively on macOS with 21,000 entries and 4.5 million word forms. | Apple Dictionary package | [Latest release](https://github.com/Jingyuan-Zheng/gabra-maltese-macos-dictionary/releases/latest) |

## Browser Companion

| Project | What it helps you do | Format | Get it |
| --- | --- | --- | --- |
| [BewlyBewly for Safari](https://github.com/Jingyuan-Zheng/BewlyBewly_Safari) | Use the BewlyBewly Bilibili interface redesign as a packaged Safari extension. | Safari extension adaptation | [Latest release](https://github.com/Jingyuan-Zheng/BewlyBewly_Safari/releases/latest) |
| [Safari CJK Font Fallback Fix](https://github.com/Jingyuan-Zheng/Safari-CJK-Font-Fallback-Fix) | Fix incorrect Song/Ming font fallback on Chinese webpages while preserving sites that intentionally use serif Chinese fonts. | Safari user stylesheet | [Source and installation](https://github.com/Jingyuan-Zheng/Safari-CJK-Font-Fallback-Fix#readme) |
| [No New Tab](https://github.com/Jingyuan-Zheng/No-New-Tab) | Keep supported sites in the current tab instead of letting them force-open new tabs. | Userscript | [Install from GitHub](https://github.com/Jingyuan-Zheng/No-New-Tab/raw/main/no_new_tab.user.js) |
| [ChatGPT to Markdown UserScript](https://github.com/Jingyuan-Zheng/ChatGPT-To-Markdown-UserScript) | Export ChatGPT conversations to standard Markdown while preserving code, formulas, and links. | Userscript | [Install from Greasy Fork](https://greasyfork.org/scripts/529601) |

## Developer Tool

| Project | What it helps you do | Format | Get it |
| --- | --- | --- | --- |
| [dmg-maker](https://github.com/Jingyuan-Zheng/dmg-maker) | Create customized macOS DMG installers with background images and precise icon placement. | Bash build tool | [Source and usage](https://github.com/Jingyuan-Zheng/dmg-maker#readme) |

## Choose by Task

- **Work with temporary text:** [Text Tray](https://github.com/Jingyuan-Zheng/TextTray)
- **Process files from Finder:** [Translate Document Quick Action](https://github.com/Jingyuan-Zheng/translate-document-quick-action)
- **Translate privately with a local model:** [Mac Lite Translator for TranslateGemma](https://github.com/Jingyuan-Zheng/Mac-Lite-Translator_TranslateGemma)
- **Convert formulas and tables from images to LaTeX:** [MixTeX LaTeX OCR for macOS](https://github.com/Jingyuan-Zheng/MixTeX-Latex-OCR-MacOS)
- **Type multilingual and academic symbols:** [ABC Custom Keyboard](https://github.com/Jingyuan-Zheng/ABC-Custom-Keyboard)
- **Use a native offline dictionary:** [The Little Dict for macOS](https://github.com/Jingyuan-Zheng/The-Little-Dict-macOS)
- **Look up Maltese words natively:** [Ġabra Maltese Dictionary for macOS](https://github.com/Jingyuan-Zheng/gabra-maltese-macos-dictionary)
- **Use BewlyBewly in Safari:** [BewlyBewly for Safari](https://github.com/Jingyuan-Zheng/BewlyBewly_Safari)
- **Fix inconsistent Chinese fonts in Safari:** [Safari CJK Font Fallback Fix](https://github.com/Jingyuan-Zheng/Safari-CJK-Font-Fallback-Fix)
- **Reduce unwanted browser tabs:** [No New Tab](https://github.com/Jingyuan-Zheng/No-New-Tab)
- **Archive ChatGPT conversations as Markdown:** [ChatGPT to Markdown UserScript](https://github.com/Jingyuan-Zheng/ChatGPT-To-Markdown-UserScript)
- **Package a macOS app as a custom DMG:** [dmg-maker](https://github.com/Jingyuan-Zheng/dmg-maker)

## Installation and Safety

Requirements and installation steps differ by project. Follow the README and release notes in the linked repository before installing. Some downloadable apps are distributed outside the Mac App Store and may not be notarized; review the source and project-specific instructions if macOS blocks them.

## About This Repository

This repository is an index, not a monorepo. Bugs, feature requests, and contributions should be opened in the repository for the relevant tool. The machine-readable list in [`projects.json`](projects.json) can be used to build other indexes or check links.

Individual projects have their own licenses and notices. This collection's original text and metadata are available under the [MIT License](LICENSE).
