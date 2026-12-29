<p align="center">
  <img src="docs/project-mark.svg" width="72" height="72" alt="Quota PromptDock 標誌">
</p>

<!-- header:start -->
<h1 align="center">Quota PromptDock</h1>
<!-- header:end -->

<p align="center">
  在 Windows 桌面查看 Codex 或 Claude Code 的剩餘額度與 Token 用量。<br>
  點一下就能貼上常用指令。
</p>

<p align="center">
  <a href="https://github.com/and910805/QuotaDock/releases/latest"><img alt="最新正式版" src="https://img.shields.io/github/v/release/and910805/QuotaDock?label=%E6%9C%80%E6%96%B0%E6%AD%A3%E5%BC%8F%E7%89%88&color=35E28A"></a>
  <img alt="平台：Windows x64" src="https://img.shields.io/badge/Windows-x64-0B1220">
  <a href="LICENSE"><img alt="授權：MIT" src="https://img.shields.io/badge/License-MIT-334155"></a>
</p>

<p align="center">
  <a href="https://github.com/and910805/QuotaDock/releases/latest"><strong>下載程式</strong></a> ·
  <a href="#下載與快速開始">快速開始</a> ·
  <a href="docs/guide.md">使用指南</a>
</p>

<p align="center">
  <img src="token-preview.png" width="290" alt="主畫面：Codex 剩餘額度圓環、今日 Token 用量與常用指令按鈕（示範資料）">
  <img src="promptdock-preview.png" width="290" alt="隱藏 Token 區塊的主畫面：Codex 與 Claude Code 的剩餘額度、重置時間與常用指令按鈕（示範資料）">
</p>

<p align="center">
  <sub>左：顯示 Token 用量。右：隱藏 Token 區塊。圖中數字皆為示範資料，模型名稱不代表支援清單。</sub>
</p>

*A small Windows desktop widget that shows your remaining Codex and Claude Code quota, adds up token usage from local logs, and pastes saved prompts with one click. It never presses Enter for you. The interface and documentation are in Traditional Chinese.*

## 下載與快速開始

不用安裝 Python，也不用填 API Key。

1. 從 [Releases](https://github.com/and910805/QuotaDock/releases/latest) 下載 `QuotaDock-Windows-x64.exe`，雙擊執行。執行檔沒有程式碼簽章，Windows 或防毒軟體可能顯示警告。
2. 等第一次查詢完成，畫面會出現剩餘百分比與重置時間。過去的 Token 紀錄在背景整理，量多時要等一下。
3. 先點一下 AI 工具的輸入框，再點小工具上的指令按鈕。文字貼上後，由你確認並送出。

要看到額度，電腦上需有已登入的 Codex（桌面版，或 `PATH` 找得到的 `codex.exe`）或 Claude Code CLI。只用常用指令則不需要。

想固定安裝位置並建立桌面捷徑，在下載資料夾執行：

```powershell
.\QuotaDock-Windows-x64.exe --install
```

程式會裝到 `%LOCALAPPDATA%\Programs\QuotaDock`。要結束程式，在系統匣圖示按右鍵選「結束」。

## 主要功能

- **額度**：Codex 與 Claude Code 的剩餘百分比和重置倒數。額度重置、每下降 5% 或偏低時可跳出提醒。
- **Token 用量**：整理本機紀錄，依模型與推理強度列出輸入、輸出和總量，可看今日、近 7 天、本月或全部。
- **常用指令**：內建 11 個，可自行新增、修改、刪除與排序。
- **桌面小工具**：可置頂、收成側邊懸浮圖示、縮放 75%～150%，也可設定開機啟動（預設關閉）。

<p align="center">
  <img src="docs/token-details-preview.png" width="640" alt="Codex Token 明細視窗：各模型與推理強度的輸入、輸出與總量（示範資料）">
</p>

<p align="center">
  <sub>Token 明細視窗，數字為示範資料。</sub>
</p>

<details>
<summary><strong>看數字更新時的滾動動畫（示範資料）</strong></summary>

<p align="center">
  <img src="docs/odometer-preview.gif" width="340" alt="百分比與 Token 數字更新時的滾動動畫（示範資料）">
</p>

</details>

每個畫面的操作、統計規則與設定，見[使用指南](docs/guide.md)。

## 運作方式

```mermaid
flowchart LR
    CLI["本機的 Codex 與<br/>Claude Code"] -->|額度| APP["Quota PromptDock"]
    LOG["本機紀錄檔<br/>.codex／.claude"] -->|唯讀| DB[("本機 SQLite")]
    DB -->|Token 統計| APP
    APP -->|剪貼簿＋Ctrl＋V| TARGET["你選的輸入框"]
    GH["GitHub Releases"] -->|版本檢查| APP
```

額度由你電腦上的 Codex 與 Claude Code 用既有登入查詢；Token 用量則從它們留下的紀錄檔計算。兩者是不同的數字，不能互相換算。

## 資料與隱私

- Token 統計與常用指令只存在你的電腦，本工具不會上傳。
- Token 資料庫不保存提示詞、回答或登入憑證，但會記下來源檔案路徑，其中可能有使用者名稱或專案名稱，分享前請先檢查。
- 本工具自己只連線 GitHub：檢查新版（可在設定關閉），以及在你點擊後下載更新。查詢額度時，由 Codex 與 Claude Code 連線到各自的服務。
- 貼上指令會取代剪貼簿原有內容。指令以純文字保存，請勿放入密碼或金鑰。

檔案位置、備份與移除方式見[資料位置](docs/guide.md#資料位置備份與移除)。

## 已知限制

- Token 用量只涵蓋這台電腦的紀錄，不含其他裝置，也不換算費用。
- 額度與紀錄依賴 Codex 和 Claude Code 的內部介面與格式，上游改版可能讓部分資料暫時讀不到。
- 有些視窗會拒絕切換焦點或模擬按鍵，這時回到輸入框自己按 `Ctrl＋V`。
- 更新來源除了本專案，還有協作者的 [Quota-PromptDock](https://github.com/Andy61490963/Quota-PromptDock)，程式會提供版本號較高的一方，按鈕不會標出來源，功能也可能不同。下載後只檢查網址與檔案大小，不驗證簽章或校驗碼。
- 跨程式貼上中文多行文字、切換 Windows DPI、插拔多螢幕與完整鍵盤操作，尚未完成實機驗收，見[驗證紀錄](驗證紀錄.md)。請依紀錄標明的版本解讀，較早版本的結果不代表 v1.5.1 也做過同樣的驗收。
- 只有 Windows x64 版與繁體中文介面，時間一律以台灣時間顯示。

## 常見問題

**Claude 桌面版已登入，為什麼還顯示未登入？** 桌面版登入不會建立 CLI 憑證，請按卡片上的「登入 Claude Code」。

**「立即更新」會更新程式嗎？** 不會，它只重新讀取額度與 Token。有新版時會另外出現「有新版」按鈕。

其他狀況見[問題排解](docs/guide.md#問題排解)。

## 開發與測試

正式版以 Python 3.13 與 PySide6 打包。在 PowerShell 建立環境並執行測試：

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-lock.txt
$env:QT_QPA_PLATFORM = "offscreen"
.\.venv\Scripts\python.exe -m pytest -q
Remove-Item Env:QT_QPA_PLATFORM
```

要從原始碼開啟程式，執行 `.\.venv\Scripts\python.exe app.py`。

展示模式、程式架構、打包與發布步驟見[開發說明](docs/guide.md#開發)，介面規範見 [DESIGN.md](DESIGN.md)。

## 參與與回報

問題與建議請開 [Issue](https://github.com/and910805/QuotaDock/issues)，也歡迎 Pull Request。Issue 是公開的，請勿貼上憑證或 Token 資料庫。若發現安全問題，請先開 Issue 索取聯絡方式，不要寫出細節。

常用指令、介面縮放、Codex Token 統計與數字動畫由 [Andy61490963](https://github.com/Andy61490963) 貢獻（[#1](https://github.com/and910805/QuotaDock/pull/1)、[#2](https://github.com/and910805/QuotaDock/pull/2)）。Quota-PromptDock 是該帳號從本專案分出的 fork，另有自己的發行版本。

## 授權

[MIT](LICENSE)。Qt／PySide6 等第三方元件另有授權，見[第三方元件](第三方元件.md)與 [`licenses/`](licenses/)。
