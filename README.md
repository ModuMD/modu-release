<div align="center">

<img src="https://raw.githubusercontent.com/ModuMD/.github/main/profile/assets/logo-96.png" width="72" alt="Modu logo">

# Modu 默讀

**讀時無聲，寫時無擾。**<br>
極簡 Markdown 閱讀器與編輯器，雙擊就開，像記事本一樣快。

[**⬇ 下載最新版（Windows，約 10 MB）**](https://github.com/ModuMD/modu-release/releases/latest/download/Modu_x64-setup.exe)
&nbsp;·&nbsp;
[所有版本](https://github.com/ModuMD/modu-release/releases)
&nbsp;·&nbsp;
[官網](https://modumd.github.io/)
&nbsp;·&nbsp;
[**English**](README.en.md)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ModuMD/.github/main/profile/assets/shot-zh-dark.webp">
  <img src="https://raw.githubusercontent.com/ModuMD/.github/main/profile/assets/shot-zh-light.webp" width="760" alt="Modu 默讀的主視窗：左側檔案樹，右側渲染後的 Markdown 文件">
</picture>

</div>

這裡發佈 Modu 的安裝程式，也是回報問題的地方。功能介紹請看[官網](https://modumd.github.io/)。

## 下載哪個檔案

每個版本的 [Releases](https://github.com/ModuMD/modu-release/releases) 頁面有這些檔案：

| 檔案 | 說明 |
|---|---|
| `Modu_x.y.z_x64-setup.exe` | **安裝程式（建議）**。不需要系統管理員權限，之後會自動更新 |
| `Modu_x64-setup.exe` | 跟上面是同一個安裝程式，只是檔名固定不變，方便直接連結 |
| `modu.exe` | 免安裝版，下載後直接執行。不會自動更新，也不會註冊 `.md` 關聯 |
| `*.sig`、`latest.json` | 自動更新用的檔案，不需要下載 |

## 系統需求

- Windows 10 或 11（64 位元）
- Microsoft Edge WebView2：Windows 11 已內建，大部分 Windows 10 也已經有。如果沒有，安裝程式會自動下載；免安裝版則需要先自行安裝 WebView2。

macOS 版開發中。

## 安裝

1. 下載並執行安裝程式，選擇安裝語言（支援 8 種語言）。
2. 安裝程式還沒有程式碼簽章，Windows 可能會顯示「Windows 已保護您的電腦」。請按 **其他資訊** → **仍要執行**。
3. 安裝完成後，`.md` 和 `.markdown` 檔會自動改用 Modu 開啟。如果還是由其他程式開啟，在檔案上按右鍵 →「開啟檔案」→「選擇其他應用程式」，選 Modu，並勾選「一律使用此應用程式」。

## 自動更新

用安裝程式裝的 Modu 會自己保持在最新版本：

- 每天最多檢查一次，有新版就在背景下載，並驗證簽章。
- 關閉所有 Modu 視窗後才安裝，不會打斷你正在讀或寫的文件。
- 想馬上更新，或想關掉自動更新，到 **設定 → 關於**：可以按「檢查更新」、「立即安裝」，也可以關閉自動更新。

免安裝版 `modu.exe` 只會提示有新版本，需要自己下載新版。

## 解除安裝

到 Windows 的 **設定 → 應用程式 → 已安裝的應用程式**，找到 Modu → 解除安裝。

設定檔放在 `%APPDATA%\app.modu.desktop\`。想把設定也清掉，解除安裝後刪除這個資料夾即可。

## 隱私

Modu 不需要帳號，文件只存在你的電腦上。只有以下兩種情況會連網：

- 每天一次向 GitHub 檢查有沒有新版本
- 顯示文件裡的網路圖片

## 回報問題與建議

到 [Issues](https://github.com/ModuMD/modu-release/issues) 回報。開新 issue 前先搜尋一下，看看是不是已經有人回報過。回報時請附上：

- Modu 版本（**設定 → 關於**）和 Windows 版本
- 操作步驟、預期的結果、實際發生的狀況
- 如果問題跟特定文件有關，附上可以重現問題的 `.md` 檔，或截圖

功能建議也歡迎開 issue。

## 版本紀錄

每個版本的變更寫在 [Releases](https://github.com/ModuMD/modu-release/releases) 頁面。

<sub>Modu 可免費下載使用。</sub>
