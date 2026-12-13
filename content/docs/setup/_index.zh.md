---
title: "初始化"
linkTitle: "初始化"
weight: 30
description: 完成 CP Editor 的初始化以做好使用准备
---

## 更改界面语言

现在 CP Editor 支持多种语言，包括英文，中文和俄语。

在默认情况下 CP Editor 的界面语言与系统设置一致。如果你需要对界面语言进行更改，可以在 [设置->外观->通用->界面语言](../preferences/appearance/\_index.zh.md#界面语言-ui-language) 中进行更改。注意你需要重启 CP Editor 以使更改生效。

## 设置编译与运行命令

根据你使用的编程语言，你需要安装 `g++` / `python` / `java` 等环境。你需要将它们加入 `PATH` 环境变量以使 CP Editor 能找到它们。

接下来在设置页面设置编译与运行命令。例如，你可以在 [设置->语言->C++->C++ 命令](../preferences/language/\_index.zh.md#c-命令) 中设置 C++ 的相关命令。

## 安装 CF Tool

如果你需要在 CP Editor 中提交 Codeforces 题目，你需要安装 [CF Tool](https://github.com/xalanq/cf-tool)。

你可以将其加入 `PATH` 环境变量，或是在 [设置->扩展->CF Tool](../preferences/extensions/\_index.zh.md#cf-tool) 中设置其路径。

在使用 CF Tool 之前，你需要在终端运行 `cf config` 命令完成相关配置。

## 安装 Competitive Companion

[Competitive Companion](https://github.com/jmerle/competitive-companion) 用于从在线评测系统中解析题目/比赛的信息。在安装它后，你只需点击一下即可从题目中获取测试样例，免除了手动复制的麻烦。

你可以通过安装浏览器扩展的方式来安装 Competitive Companion。

-   [Chrome](https://chrome.google.com/webstore/detail/competitive-companion/cjnmckjndlpiamhfimnnjmnckgghkjbl)
-   [Firefox](https://addons.mozilla.org/zh-CN/firefox/addon/competitive-companion/)

## 安装 WakaTime

[WakaTime](https://wakatime.com/) 可以帮助你进行工作量的统计。

如果你正在使用 Linux/macOS 提供 WakaTime CLI 的发行版，我们建议直接通过你的操作系统的软件包管理器安装。

否则，有两种方式安装 WakaTime：

-   已被弃用的 Python 版本。 可以通过 `pip install wakatime` 安装。
-   Go 版本。 可在 <https://github.com/wakatime/wakatime-cli/releases> 下载。

## 安装代码格式化程序

### 安装 Clang Format

CP Editor 使用 [Clang Format](http://releases.llvm.org/download.html) 来格式化 C/C++ 以及 Java 代码。

你需要将其加入 `PATH` 环境变量，或是在 [设置->扩展->Clang Format](../preferences/extensions/\_index.zh.md#clang-format) 中设置其路径。

### 安装 YAPF

CP Editor 使用 [YAPF](https://github.com/google/yapf) 来格式化 Python 代码。

[安装](https://github.com/google/yapf#installation) 后应该就可以使用了。如果不能，请在 [设置->扩展->代码格式化->YAPF](../preferences/extensions/\_index.zh.md#yapf) 进行设置。

## 安装 Language Server

为所用语言安装 [Language Server 程序](https://microsoft.github.io/language-server-protocol/implementors/servers/)。打开 [设置 → 扩展 → Language Server](../preferences/extensions/\_index.zh.md#language-server)，选择 C++、Java 或 Python 对应的服务器设置页。

勾选 **使用 Language Server 的自动补全**，即可在输入时查看候选。需要显示诊断时，可同时勾选 **启用 Language Server**。可执行文件路径可填程序名或完整路径，参数按下文配置。

### C++ Server

安装 [clangd](https://clangd.llvm.org/installation)，将可执行文件设为 `clangd`。没有额外启动选项时，参数留空。

### Java Server

安装 [Eclipse JDT LS](https://github.com/eclipse-jdtls/eclipse.jdt.ls#installation) 及其所需的 JDK。如果使用 [启动脚本](https://github.com/eclipse-jdtls/eclipse.jdt.ls#running-from-command-line-with-wrapper-script)，将可执行文件设为 `jdtls`，参数填 `-configuration "<配置目录>" -data "<工作区目录>"`。两个目录应分别使用可写目录的绝对路径。直接用 `java` 启动时，请参照 [命令行说明](https://github.com/eclipse-jdtls/eclipse.jdt.ls#running-from-the-command-line)，并给 JAR 文件及目录填写绝对路径。

### Python Server

运行 `python -m pip install python-lsp-server` 安装 [Python LSP Server](https://github.com/python-lsp/python-lsp-server#installation)。将可执行文件设为 `pylsp`，参数留空。如果安装在虚拟环境中，请填写该环境中可执行文件的完整路径。
