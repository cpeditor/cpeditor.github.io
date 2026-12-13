---
title: "Setup"
linkTitle: "Setup"
weight: 30
description: Setup CP Editor to prepare for using it
---

## Change UI Language

Now CP Editor is available in multiple languages, including English and Chinese.

You can change the UI language in [Preferences->Appearance->General->UI Language](../preferences/appearance/\_index.md#ui-language). Note that you need to restart CP Editor to apply the change.

## Set Compile and Run Commands

You need to install `g++` / `python` / `java` depending on which language you are using. You need to add them to system PATH to have them found by CP Editor.

Then you can set the Compile and Run Commands in the preferences. For example, you can set C++ Commands in [Preferences->Languages->C++->C++ Commands](../preferences/language/\_index.md#c-commands).

## Setup CF Tool

To submit Codeforces problems in CP Editor, you need to install [CF Tool](https://github.com/xalanq/cf-tool).

You can add it to your system PATH to use it directly, or you can set the path to it in [Preferences->Extensions->CF Tool](../preferences/extensions/\_index.md#cf-tool).

You need to configure the tool by running the command `cf config` in the command line before using it.

## Setup Competitive Companion

[Competitive Companion](https://github.com/jmerle/competitive-companion) is used to parse problems/contests from online judges. After you install it, you can parse sample test cases with a single click, instead of copying them manually.

You can install it from the addon/extension markets:

-   [Chrome Extension](https://chrome.google.com/webstore/detail/competitive-companion/cjnmckjndlpiamhfimnnjmnckgghkjbl)
-   [Firefox Addon](https://addons.mozilla.org/en-US/firefox/addon/competitive-companion/)

## Setup WakaTime

You can use [WakaTime](https://wakatime.com) to track your time usage.

If you are a Linux/macOS user and your distro provides the WakaTime CLI, it's recommended to use it.

Otherwise, there are two options:

-   The deprecated Python version. You can install it via `pip install wakatime`.
-   The new Go version. You can download it at <https://github.com/wakatime/wakatime-cli/releases>.

## Setup Code Formatter

### Setup Clang Format

CP Editor uses [Clang Format](http://releases.llvm.org/download.html) to format your C/C++ and Java code.

You need to add it to your system PATH, or set the path to it at [Preferences->Extensions->Clang Format](../preferences/extensions/\_index.md#clang-format).

### Setup YAPF

CP Editor uses [YAPF](https://github.com/google/yapf) to format your Python code.

It should work after [installation](https://github.com/google/yapf#installation). If not, set the program and arguments in [Preferences->Extensions->Code Formatting->YAPF](../preferences/extensions/\_index.md#yapf).

## Setup Language Server

Install a [language server](https://microsoft.github.io/language-server-protocol/implementors/servers/) for the language you use. Open [Preferences → Extensions → Language Server](../preferences/extensions/\_index.md#language-server) and select **C++ Server**, **Java Server**, or **Python Server**.

Enable **Use auto-complete with Language Server** to get suggestions while typing, or **Use Linting with Language Server** to see diagnostics. You can enable both. Set **Path to LSP executable** to the server command or its full path, and set **Arguments for Language Server** as needed.

### C++ Server

Install [clangd](https://clangd.llvm.org/installation) and set the executable to `clangd`. Leave the arguments empty unless your installation needs additional options.

### Java Server

Install [Eclipse JDT LS](https://github.com/eclipse-jdtls/eclipse.jdt.ls#installation) and the JDK it requires. If using the [wrapper script](https://github.com/eclipse-jdtls/eclipse.jdt.ls#running-from-command-line-with-wrapper-script), set the executable to `jdtls` and pass `-configuration "<configuration-directory>" -data "<workspace-directory>"`. Use absolute paths to separate writable directories. To launch with `java` directly, follow the [command-line instructions](https://github.com/eclipse-jdtls/eclipse.jdt.ls#running-from-the-command-line) and use absolute paths for the JAR and directories.

### Python Server

Install [Python LSP Server](https://github.com/python-lsp/python-lsp-server#installation) with `python -m pip install python-lsp-server`. Set the executable to `pylsp` and leave the arguments empty. If you installed it in a virtual environment, use the full path to that environment's executable.
