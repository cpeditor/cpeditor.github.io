---
title: "首次設定"
linkTitle: "首次設定"
weight: 30
description: 調整 CP Editor 並準備使用
---

## 調整 UI 語言

CP Editor 支援多種語言，包括英文及俄文。

您可以在 [偏好設定->介面->一般->UI 語言](../preferences/appearance/\_index.zh_tw.md#介面語言) 調整介面的顯示語言。需要重開 CP Editor 以生效。

## 設定編譯及執行指令

依據您使用的程式語言，需要安裝 `g++`、`python`、`java` 等軟體。為了讓 CP Editor 可以順利找到它們，可能需要將其加到系統的 PATH 環境變數。

接下來可以在偏好設定畫面中設定輸入編譯及執行的指令。例如在[偏好設定->程式語言->C++->C++ 指令](../preferences/language/\_index.zh_tw.md#c-commands)設定 C++ 指令。

## 設定 CF Tool

需要安裝[CF Tool](https://github.com/xalanq/cf-tool)才能在 CP Editor 裡繳交答案至 Codeforces。

接著將 CF Tool 加入系統 PATH 環境變數，或者在[偏好設定->擴充功能->CF Tool](../preferences/extensions/\_index.zh_tw.md#cf-tool)設定其路徑。

此外在使用之前，還需要在命令列中輸入 `cf config` 以調整其組態。

## 設定 Competitive Companion

[Competitive Companion](https://github.com/jmerle/competitive-companion) 是用來剖析線上評測系統（Online Judge）的題目。安裝了它，您就可以單鍵取得範例測資，跟手動複製貼上說掰掰。

您可以在這些瀏覽器外掛元件商店安裝：

-   [Firefox 附加元件](https://addons.mozilla.org/en-US/firefox/addon/competitive-companion/)
-   [Chrome 擴充功能](https://chrome.google.com/webstore/detail/competitive-companion/cjnmckjndlpiamhfimnnjmnckgghkjbl)

## Setup WakaTime

You can use [WakaTime](https://wakatime.com) to track your time usage.

If you are a Linux/macOS user and your distro provides the WakaTime CLI, it's recommended to use it.

Otherwise, there are two options:

-   The deprecated Python version. You can install it via `pip install wakatime`.
-   The new Go version. You can download it at <https://github.com/wakatime/wakatime-cli/releases>.

## 安裝程式碼排版工具

### 設定 Clang Format

CP Editor 使用[Clang Format](http://releases.llvm.org/download.html)排版 C/C++、Java 程式碼。

您需要將 Clang Format 加入系統 PATH 環境變數，或者在[偏好設定->擴充功能->Clang Format](../preferences/extensions/\_index.zh_tw.md#clang-format)設定其路徑。

### 設定 YAPF

CP Editor 使用[YAPF](https://github.com/google/yapf)排版 Python 程式碼。

請依照[安裝指示](https://github.com/google/yapf#installation)操作，在完成之後應該就能運作。若沒有，請在[偏好設定->擴充功能->程式碼排版->YAPF](../preferences/extensions/\_index.zh_tw.md#yapf)中設定其路徑及引數。

## 設定 Language Server

為使用的語言安裝 [Language Server 程式](https://microsoft.github.io/language-server-protocol/implementors/servers/)。開啟 [偏好設定 → 擴充功能 → Language Server](../preferences/extensions/\_index.zh_tw.md#language-server)，選擇 C++、Java 或 Python 對應的伺服器設定頁面。

勾選 **使用 Language Server 提供的自動完成**，即可在輸入時查看建議。若要顯示診斷，可同時勾選 **使用 Language Server 的 Linting**。可執行檔路徑可填寫程式名稱或完整路徑，引數依下文設定。

### C++ Server

安裝 [clangd](https://clangd.llvm.org/installation)，將可執行檔設為 `clangd`。若無額外啟動選項，引數留空。

### Java Server

安裝 [Eclipse JDT LS](https://github.com/eclipse-jdtls/eclipse.jdt.ls#installation) 及其所需的 JDK。若使用 [啟動指令碼](https://github.com/eclipse-jdtls/eclipse.jdt.ls#running-from-command-line-with-wrapper-script)，將可執行檔設為 `jdtls`，引數填入 `-configuration "<設定目錄>" -data "<工作區目錄>"`。請為兩個目錄分別填寫可寫入目錄的絕對路徑。若直接使用 `java` 啟動，請參照 [命令列說明](https://github.com/eclipse-jdtls/eclipse.jdt.ls#running-from-the-command-line)，並給 JAR 檔和目錄填寫絕對路徑。

### Python Server

執行 `python -m pip install python-lsp-server` 安裝 [Python LSP Server](https://github.com/python-lsp/python-lsp-server#installation)。將可執行檔設為 `pylsp`，引數留空。若安裝在虛擬環境中，請填寫該環境中可執行檔的完整路徑。
