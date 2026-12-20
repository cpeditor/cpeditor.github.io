---
title: "Extensions"
weight: 50
---

## 程式碼排版

### Clang Format

Clang Format is used to format the C/C++ and Java codes. You can click Actions->Format Code or press the shortcut <kbd>Ctrl+Shift+I</kbd> to format the codes. If you have selected a part of the code, only the selection (and its necessary adjacent codes) will be formatted.

**See also** [設定 Clang Format](../../setup/\_index.zh_tw.md#設定-clang-format).

#### Program

The path to the `clang-format` executable, or simply `clang-format` if it's in the `PATH` environment variable.

#### Arguments

The arguments passed to `clang-format`. It should NOT contain `-i` (the in-place modification option).

#### Style

The Clang Format style. The content here is the same as the content of a `.clang-format` file.

You can read [Clang-Format Style Options documentation](https://clang.llvm.org/docs/ClangFormatStyleOptions.html) or search for other materials to learn how to write the styles.

### YAPF

YAPF is used to format the Python codes. You can click Actions->Format Code or press the shortcut <kbd>Ctrl+Shift+I</kbd> to format the codes. If you have selected a part of the code, only these lines will be formatted.

**See also** [設定 YAPF](../../setup/\_index.zh_tw.md#設定-yapf).

#### Program

The program of YAPF. It could be one of:

-   `yapf`: You should be able to run `yapf` in the command line. The arguments can be empty.
-   A Python interpreter, i.e. `python`, `python2`, etc. or the path to an interpreter. The arguments should be `-m yapf`.

Note that [you need to use Python 2 to format Python 2, use Python 3 to format Python 3](https://github.com/google/yapf#python-versions). So you may need to choose the correct Python interpreter.

#### Arguments

The arguments passed to the YAPF program. This should be `-m yapf` if the program is a Python interpreter. It should NOT contain `-i` (the in-place modification option).

#### Style

The YAPF Format style. The content here is the same as the content of a `.style.yapf` file. You can check all possible configurations by running `yapf --style-help`, read the [documentation](https://github.com/google/yapf#formatting-style) or search for other materials to learn how to write the styles.

## Language Server

**See also** [設定 Language Server](../../setup/\_index.zh_tw.md#設定-language-server).

### Use Linting with Language Server

Use language server to lint errors, warnings, hints, etc.

You can hover over the squiggles to see the tooltips for the explanation of the errors/warnings.

### 使用 Language Server 提供的自動完成

開啟 **偏好設定 → 擴充功能 → Language Server**，選擇 **C++ Server**、**Java Server** 或 **Python Server**，勾選此選項。各語言的自動完成預設關閉。所設定的伺服器支援自動完成時，編輯器會在輸入過程中顯示建議。

自動完成和診斷可以分別啟用。開啟任一選項後，即可設定 **Path to LSP executable** 和 **Arguments for Language Server**。**Delay in Linting** 只控制診斷的更新。

用方向鍵選擇建議，按 <kbd>Enter</kbd> 或 <kbd>Tab</kbd> 插入，按 <kbd>Esc</kbd> 關閉清單。選取函式或方法後，輸入 `(` 會插入或沿用括號，並將游標放在括號內。

開啟 Vim 模式後，在插入模式（Insert）下輸入時會顯示建議。清單開啟時，按 <kbd>Ctrl+N</kbd> 選取下一項，按 <kbd>Ctrl+P</kbd> 選取上一項，方向鍵也可以使用。按 <kbd>Esc</kbd> 會關閉清單並返回一般模式（Normal）。在 **Vim 設定** 中自訂的插入模式按鍵對應優先於預設的自動完成快速鍵。

如果語言伺服器也提供匯入陳述式等額外修改，CP Editor 會連同自動完成的文字一起套用。只要復原一次，就能撤回整次自動完成。

### 自動完成延遲（毫秒）

停止輸入後，CP Editor 會等待指定的時間，再向語言伺服器請求自動完成。每種語言可以分開設定，預設為 140 毫秒。設為 0 時，輸入後會立即發出請求。

### 選擇下一個補全項（Vim 插入模式）

在 Vim 插入模式下自動完成清單開啟時，用於選取下一項建議的按鍵，預設為 <kbd>Ctrl+N</kbd>。無論此設定為何，<kbd>向下</kbd>方向鍵始終可用。

### 選擇上一個補全項（Vim 插入模式）

在 Vim 插入模式下自動完成清單開啟時，用於選取上一項建議的按鍵，預設為 <kbd>Ctrl+P</kbd>。無論此設定為何，<kbd>向上</kbd>方向鍵始終可用。

### Delay in Linting

Update linting if you haven't been typing for *delay* milliseconds.

### Path to LSP executable

The path to the language server program, or the name if it's in the `PATH` environment variable.

### Arguments for Language Server

Additional arguments for the language server program. See the documentation of the language server program you are using for more information.

For example, if you are using `pyls` for Python, you probably want to use `python` as the language server program, and use `-m pyls` as the arguments.

## Competitive Companion

**See also** [設定 Competitive Companion](../../setup/\_index.zh_tw.md#設定-competitive-companion).

### Open New Tabs

Open a new tab when a problem is parsed.

If this is disabled, when parsing a problem, the test cases in the current tab will be replaced by the new test cases.

### Connection Port

Usually, you don't have to modify this setting. The default port `10045` is supported by Competitive Companion, so if you are using the default port, you don't have to add custom ports in Competitive Companion. However, in case of port conflicts, etc., you can change the port and add custom ports in Competitive Companion.

### Use the time limit from Competitive Companion

Use the time limit parsed by Competitive Companion as the time limit of the corresponding tab.

### Head Comments

The head comments are added at the head of the code when parsing a problem.

#### Content of the head comments

The content of the head comments. You can use the following place holders:

-   `${time}`: The time when the problem was parsed. The time format can be set in [Time format for the head comments](#time-format-for-the-head-comments).
-   `${json.X.Y}`: An attribute of the data provided by Competitive Companion. You can read more about the attributes in [the documentation of Competitive Companion](https://github.com/jmerle/competitive-companion#explanation). For example, `${json.name}` is the name of the problem.

#### Time format for the head comments

The format of the `${time}` place holder in the head comments. You can read the Qt documentation for available expressions:

-   [Date Format](https://doc.qt.io/qt-5/qdate.html#toString-3)
-   [Time Format](https://doc.qt.io/qt-5/qtime.html#toString)

## CF Tool

You can use [CF Tool](https://github.com/xalanq/cf-tool/) to submit your solutions to [Codeforces](https://codeforces.com).

To submit a solution, you have to either parse a problem by [Competitive Companion](#competitive-companion) from Codeforces or manually set the problem URL of a tab in the context menu of it.

**See also** [設定 CF Tool](../../setup/\_index.zh_tw.md#設定-cf-tool).

### Path

The path to the `cf` executable file, or simply `cf` if it's in the `PATH` environment variable.

### Show toast messages for submission verdicts

Show a toast message when the verdict of a submission is determined.

A toast message is a "system notification", which is visible outside of CP Editor.

This is useful if you want to get the verdict of the previous problem when reading/solving the next problem.

## WakaTime

[WakaTime](https://wakatime.com/) can help you to track your time usage.

**See also** [Setup WakaTime](../../setup/\_index.zh_tw.md#setup-wakatime).

### Enable WakaTime

Use WakaTime to track your time usage.

### Path

The path to the `wakatime` executable file, or simply `wakatime` if it's in the `PATH` environment variable.

### Api Key

Can be found at [WakaTime Settings](https://wakatime.com/settings/account).

It can be empty if you have the global wakatime config file `~/.wakatime.cfg`.

### Use Proxy

Use [Network Proxy](../advanced/\_index.zh_tw.md#network-proxy) to send data to WakaTime.
