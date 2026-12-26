<div align="center">

# Quota PromptDock（QuotaDock）

**在 Windows 桌面查看 Codex 與 Claude Code 的剩餘額度、重置時間與本機 Token 用量。**<br>
常用指令可一鍵貼上，由你確認後送出。

*A Windows desktop widget for Codex / Claude Code quotas, local token usage and one-click prompts.*

[![最新正式版](https://img.shields.io/github/v/release/and910805/QuotaDock?label=%E6%9C%80%E6%96%B0%E6%AD%A3%E5%BC%8F%E7%89%88&color=35E28A)](https://github.com/and910805/QuotaDock/releases/latest)
![平台：Windows x64](https://img.shields.io/badge/Windows-x64-0B1220)
[![授權：MIT](https://img.shields.io/badge/License-MIT-334155)](LICENSE)

[**下載 Windows x64 版本**](https://github.com/and910805/QuotaDock/releases/latest) · [快速開始](#下載與快速開始) · [資料與隱私](#資料與隱私) · [已知限制](#已知限制) · [更新說明](https://github.com/and910805/QuotaDock/releases) · [驗證紀錄](驗證紀錄.md)

<sub>下載版無需另裝 Python。Windows 執行檔尚未簽章，請先核對發行來源與版本。<a href="#已知限制">查看更新檢查的限制</a></sub>

<img src="token-preview.png" width="290" alt="Quota PromptDock 主畫面：額度圓環、Codex Token 摘要與常用指令；數字為示範資料">
<img src="docs/token-details-preview.png" width="500" alt="Codex Token 明細視窗：依模型與推理強度列出輸入、輸出與總量；數字為示範資料">

<sub>畫面皆為展示模式的示範資料，非實際用量；圖中的模型名稱不代表支援清單。</sub>

</div>

## 為什麼用它

同時使用 Codex 與 Claude Code 時，額度、用量和常用指令散落在不同地方。Quota PromptDock 把三件事放在桌面一角：

- **還剩多少**：Codex／Claude Code 的剩餘額度與重置時間。
- **用在哪裡**：依模型與推理強度整理本機 Token 紀錄。
- **少打重複的字**：點一下貼上常用指令，**由你確認後自行送出**。

不需填寫 API Key。

## 主要功能

| 功能 | 說明 |
|---|---|
| 額度資訊 | 已用與剩餘百分比、進度條、重置倒數（台灣時間） |
| Token 用量 | Codex 與 Claude Code 各一張卡，依模型 × 推理強度彙總，支援日期篩選與各回合明細 |
| 常用指令 | 內建 11 個指令，可新增、編輯、刪除、排序及一鍵貼上，不會自動送出 |
| 額度提醒 | 額度重置、每下降 5% 或額度偏低時顯示提醒，可個別開關 |
| 桌面操作 | 視窗置頂、系統匣、側邊懸浮圖示與開機啟動（預設關閉） |
| 顯示設定 | 75%～150% 縮放、Token 區塊顯示／隱藏、數字滾動動畫 |

<details>
<summary>播放數字動畫示範（示範資料）</summary>

<img src="docs/odometer-preview.gif" width="340" alt="百分比與 Token 數字更新時的滾動動畫；數字為示範資料">

</details>

## 下載與快速開始

| 項目 | 內容 |
|---|---|
| 下載位置 | [GitHub Releases 最新正式版](https://github.com/and910805/QuotaDock/releases/latest) |
| 檔案名稱 | **`QuotaDock-Windows-x64.exe`** |
| 本文件對應的原始碼版本 | v1.5.1；可下載的版本以 Releases 頁面標示為準 |
| 系統 | Windows x64，介面為繁體中文 |
| 查看額度的前提 | 本機已安裝並登入 Codex 或 Claude Code CLI；只用常用指令則不需要 |

1. 從 [Releases](https://github.com/and910805/QuotaDock/releases/latest) 下載執行檔。若舊版正在執行，先從系統匣選單按「結束」。
2. 雙擊執行。重複啟動只會喚醒原本的程式。
3. 等待第一次額度查詢。歷史 Token 紀錄會在背景整理，紀錄較多時需要一些時間。
4. 先點一下目標工具的輸入框，再點小工具的指令按鈕，確認內容後自行送出。

### 安裝到使用者目錄（選用）

一般雙擊即為免安裝執行。需要固定安裝位置與桌面捷徑時，在執行檔所在資料夾執行：

```powershell
.\QuotaDock-Windows-x64.exe --install
```

安裝位置為 `%LOCALAPPDATA%\Programs\QuotaDock\QuotaDock.exe`。升級會沿用既有設定、常用指令及 Token 資料庫。

## 常用指令與鍵盤操作

點選指令後，程式會把文字複製到剪貼簿、切回你上一個使用的視窗，並只模擬一次 `Ctrl＋V`。

> [!IMPORTANT]
> **程式不會按 `Enter`，也不會自動送出。** Commit、推送等工作，要由你在目標 AI 工具確認並送出後才會執行。

| 操作 | 行為 |
|---|---|
| 點選指令按鈕 | 複製文字，並嘗試貼到上一個使用的視窗 |
| `Ctrl＋V` | Windows 限制切換或貼上時，回到輸入框手動貼上；文字已在剪貼簿 |
| 貼上時正按著 `Ctrl`、`Shift`、`Alt` 或 `Win` | 不模擬按鍵，只保留剪貼簿內容，避免觸發其他快捷鍵 |
| `Tab`／`Shift＋Tab` | 在指令編輯視窗內移動焦點 |
| `Esc` | 關閉指令編輯視窗 |

本工具沒有全域快速鍵。貼上會取代剪貼簿原有的內容。

<details>
<summary>查看內建的 11 個指令</summary>

| 按鈕 | 用途 |
|---|---|
| Commit＋推送 | 說明修改原因、內容、影響與測試，再推送遠端 |
| 同步遠端 | 確認分支、保留本機修改並同步 |
| 查流程 | 確認實際流程、觸發條件與讀寫的資料表 |
| 查錯誤 | 找出根因與最小修正方式，先分析不修改 |
| 修改＋測試 | 完成修改與必要驗證 |
| 前端文件 | 整理欄位、API 與前端串接流程 |
| 查表／SQL | 釐清資料表關聯，提供唯讀查詢 |
| 白話說明 | 使用繁體中文與簡單例子解釋 |
| 整理 README | 更新用途、設定、操作與常見問題 |
| 整理週報 | 依專案整理已完成與待確認的工作 |
| 檢查邏輯漏洞 | 尋找邊界情況與實際錯誤 |

</details>

「更多指令」可展開全部；「編輯指令」可新增、修改、刪除與排序，最後按「儲存變更」。儲存失敗會保留草稿與順序，排除問題後可重試。既有的自訂清單在升級後會保留。

## 額度與主畫面

- **額度是帳號的已用／剩餘百分比，不等於累計 Token。** 主圓環可在設定選擇自動、5 小時或 7 天額度。
- 啟動、展開與按下「立即更新」時會查詢額度；預設每 1 分鐘更新，可改為 5 或 15 分鐘。
- Codex 查詢失敗時，會保留本次執行中最後成功的數值並標示狀態。Claude Code 查詢失敗時顯示「暫時無法讀取」，不沿用舊數值。
- 找不到 Claude Code 時可手動指定執行檔；尚未登入時可從卡片開啟官方 CLI 的登入流程。
- 拖曳頂部可移動視窗；右上角「—」可收合為側邊懸浮圖示；系統匣選單可顯示或結束程式。
- 螢幕空間不足時會縮小摘要或使用捲動區，常用指令與底部操作仍可使用。

## Token 用量

這個區塊回答「哪些模型與推理強度用了多少 Token」。清單由本機紀錄產生，不同模型版本分開統計；能否列入取決於紀錄是否有可核對的用量，**不代表支援任何特定模型或推理強度**。

Codex 卡位於主畫面中段；Claude 卡在額度捲動區內、Claude Code 額度卡下方。兩者操作相同，日期區間各自記住。

| 操作 | 顯示內容 |
|---|---|
| 今日／近 7 天／本月／全部 | 依台灣時間篩選；近 7 天包含今天及前 6 個日曆日 |
| 主畫面摘要 | 區間總量，以及用量最高的 3 個模型 × 強度組合；小螢幕可能減少列數 |
| 查看全部 | 總量、輸入、輸出及所有組合，使用完整千分位數字 |
| 快取與推理明細 | 展開快取輸入、快取寫入與推理 Token 欄位 |
| 選取模型列 | 查看該組合的各回合時間、用量及回應次數，每頁 100 回合 |
| 統計範圍與說明 | 查看涵蓋日期、未納入紀錄及異常原因 |

<details>
<summary>收錄方式與計算規則</summary>

- **Codex**：讀取 `CODEX_HOME` 指定的目錄，未設定時使用使用者的 `.codex`，涵蓋 `sessions` 與 `archived_sessions`。使用 `token_usage_record.usage` 的逐次回應用量，以 `response_id` 去重，再透過回合 UUID 對應當時記錄的模型與推理強度。
- **Claude Code**：讀取 `CLAUDE_CONFIG_DIR` 指定的目錄，未設定時使用使用者的 `.claude`，涵蓋 `projects` 下所有工作區與子代理逐字稿。以訊息 ID 去重；同一則訊息拆成多行、resume／fork 複製，以及子代理重複的快照（取總量最大者）都只計一次。快取讀取與快取寫入計入輸入，思考計入輸出。
- **快取輸入已包含在輸入 Token，推理已包含在輸出 Token**，不再次加進總量；也不將逐次用量與回合／對話累計相加。
- 首次在背景逐行、分批整理歷史。執行中每 10 秒讀取新增內容，每 60 秒尋找新檔案；「立即更新」也會觸發檢查。
- 隱藏區塊仍會背景收錄。程式關閉期間留下的紀錄，會在下次啟動時補入。
- 已收錄的統計保存在 SQLite，不因來源紀錄被刪除而消失。

</details>

<details>
<summary>缺漏與異常如何處理</summary>

- 只有舊版 `token_count` 累計事件的紀錄不回推，也不納入逐次總量。
- 缺少模型／強度、設定衝突或可辨識但無法歸屬的模型轉送，列為未知分類。未記錄的服務端轉送無法保證辨識。
- 同一回應 ID 的用量互相衝突時，排除該回應並標示。缺少必要用量、格式損壞或過大的紀錄行不當成零。
- `—` 表示缺少可核對資料或完整明細，不是零。
- 來源格式變動、暫時鎖定或讀取失敗時，保留已有統計並顯示狀態。

</details>

## 資料與隱私

Token 統計與常用指令都存在你的電腦上，本工具不會上傳。

| 行為 | 實際範圍 |
|---|---|
| 讀取 | Codex 與 Claude Code 的本機紀錄檔，用於擷取用量統計 |
| Token 資料庫保存 | 統計數字、模型／強度、時間、紀錄識別碼、來源檔案路徑與讀取進度 |
| Token 資料庫不保存 | 提示詞、回答內容與登入憑證 |
| 額度查詢 | 啟動本機的 Codex App Server 與 Claude Code CLI，由它們使用既有登入連線到各自的服務 |
| 本工具自行連線 | 只有 GitHub 版本檢查，以及你點擊更新後的下載；版本檢查可在設定關閉 |
| 剪貼簿 | 指令文字會寫入剪貼簿，並貼到你選擇的工具 |

> [!NOTE]
> 來源檔案路徑可能包含使用者名稱或專案名稱，分享資料庫前請先檢查。常用指令以純文字保存，請勿放入密碼或金鑰。

### 資料位置與備份

| 資料 | 位置 |
|---|---|
| 常用指令 | `%LOCALAPPDATA%\CodexUsageWidget\prompts.json` |
| 上一次指令備份 | 同目錄的 `prompts.json.bak` |
| Codex Token 統計 | 同目錄的 `token_usage.sqlite3` |
| Claude Token 統計 | 同目錄的 `claude_token_usage.sqlite3` |
| 方案與額度快取 | 同目錄的 `usage_state.json`、`claude_usage_state.json` |
| 設定 | Windows 登錄檔 `HKEY_CURRENT_USER\Software\EricTools\CodexUsageWidget` |

設定環境變數 `QUOTA_PROMPTDOCK_DATA_DIR` 可替換本機資料目錄；一般模式的設定仍使用上述登錄檔位置。

備份 SQLite 前，先從系統匣結束程式。若同目錄仍有對應資料庫的 `-wal`／`-shm` 檔，需一併保存。

## 設定與自動更新

「設定」可調整更新頻率、提醒、額度來源、開機啟動及顯示偏好。

- **顯示 Token 用量**：預設開啟，儲存後立即生效；隱藏仍會收錄。
- **介面縮放**：75%、90%、100%、110%、125%、150%，預設 100%。改變後會重新開啟程式，效果會疊加 Windows 縮放。
- **額度偏低提醒**：只在關閉「每下降 5% 顯示提醒」時作用，避免重複通知。
- **檢查新版本（連線 GitHub）**：預設開啟。執行檔啟動約 5 秒後查一次，持續開著則每 24 小時再查；原始碼與展示模式不檢查。

偵測到新版後會顯示「有新版 · 點此更新」，**由你點擊後才下載與安裝**，既有設定、指令與 Token 資料庫會沿用。

**主畫面的「立即更新」更新的是額度與 Token 資料，不是檢查 App 新版。**

<details>
<summary>版本檢查的來源與條件</summary>

- 同時讀取 [and910805/QuotaDock](https://github.com/and910805/QuotaDock/releases/latest) 與 [Andy61490963/Quota-PromptDock](https://github.com/Andy61490963/Quota-PromptDock/releases/latest) 的最新正式 Release，取版本較新者。單一來源查詢失敗不影響另一邊。
- 版本號必須高於目前版本，且附有名稱完全相同的 `QuotaDock-Windows-x64.exe`，下載網址也必須屬於該專案的 Release。
- 草稿、預發行及只有程式碼變動的版本不會提示更新。
- 更新流程會下載至暫存目錄、結束舊程式、替換安裝位置的執行檔，再重新開啟。

</details>

## 已知限制

- **只統計本機紀錄**：Token 數字不等於所有裝置或整個帳號的用量，不換算訂閱額度百分比或費用，也不跨裝置同步。
- **依賴上游介面**：額度查詢與紀錄解析依賴 Codex 和 Claude Code 的本機介面與檔案格式，上游改版可能使部分資料暫時無法讀取。
- **不保證模型支援**：能顯示的模型、推理強度與額度週期，以本機紀錄和服務實際回傳的資料為準。
- **貼上受 Windows 限制**：目標視窗可能拒絕切換焦點或模擬按鍵，此時需手動按 `Ctrl＋V`。
- **尚未完成的實機驗收**：跨程式中文多行貼上、實際切換 Windows DPI、多螢幕插拔，以及完整鍵盤操作。詳見[驗證紀錄](驗證紀錄.md)。
- **程式簽章**：目前的建置流程沒有程式碼簽章步驟，Windows 或防毒軟體可能顯示警告。自動更新會檢查下載網址與檔案大小，但不驗證簽章或校驗碼。
- **平台與語言**：僅提供 Windows x64 執行檔與繁體中文介面，時間固定以台灣時間顯示。

## 常見問題

| 情況 | 處理方式 |
|---|---|
| 額度顯示尚無資料或同步失敗 | 確認對應工具已安裝、登入且可連線，再按「立即更新」；常用指令仍可使用 |
| 已登入 Claude 桌面版，卻顯示未登入 | 桌面版登入不會建立 CLI 憑證，請按卡片上的「登入 Claude Code」 |
| Token 顯示統計不完整 | 開啟明細的「統計範圍與說明」，查看舊格式、缺漏、衝突或損壞來源的原因 |
| 使用過的模型沒出現在清單 | 確認日期區間與本機來源；只有累計事件或不在本機的紀錄不會推算補入 |
| 看不到數字動畫 | 需有數值變化才播放；首次載入、相同值、隱藏介面或 Windows 關閉動畫時不會播放 |
| 常用指令貼上失敗 | 回到目標輸入框按 `Ctrl＋V`；文字已複製至剪貼簿 |
| 放大後內容超出視窗 | 捲動額度區或指令區，或在設定降低介面縮放比例 |
| 執行新版卻仍看到舊畫面 | 先從系統匣結束原本的程式，再開新版 |
| 沒收到新版提示 | 確認版本檢查已開啟、可連到 GitHub，且正式 Release 比目前版本新；查詢失敗時不會跳出錯誤 |

## 架構概覽

```mermaid
flowchart LR
    CLI["Codex App Server<br/>Claude Code CLI"] -->|額度百分比| APP["主視窗<br/>app.py"]
    LOG["本機紀錄檔<br/>.codex／.claude"] -->|唯讀、增量讀取| COL["用量收集與去重<br/>token_usage.py／claude_usage.py"]
    COL --> DB[("本機 SQLite")]
    DB --> PANEL["摘要與明細<br/>token_panel.py"]
    PANEL --> APP
    APP --> PROMPT["常用指令<br/>prompt_tools.py"]
    PROMPT -->|剪貼簿＋Ctrl＋V| TARGET["你選擇的輸入框"]
    GH["GitHub Releases"] -->|版本檢查| APP
```

| 檔案 | 職責 |
|---|---|
| `app.py` | 額度查詢、主視窗、設定、通知與版本更新 |
| `token_usage.py` | Codex 紀錄讀取、SQLite 儲存及彙總查詢 |
| `claude_usage.py` | Claude Code 紀錄讀取與去重（沿用同一套儲存） |
| `token_panel.py` | Token 背景服務、摘要與明細視窗（Codex 與 Claude 共用） |
| `odometer.py` | 數字滾動、動畫狀態與表格數值呈現 |
| `prompt_tools.py` | 常用指令保存、編輯與原生貼上 |

介面設計規範見 [DESIGN.md](DESIGN.md)。

## 開發與測試

使用 Python／PySide6 開發；正式打包環境為 Windows x64、Python 3.13，依賴版本固定於 [`requirements-lock.txt`](requirements-lock.txt)。

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-lock.txt
.\.venv\Scripts\python.exe app.py
```

展示模式使用明確標示的示範數字，不讀寫 Token 資料庫：

```powershell
.\.venv\Scripts\python.exe app.py --demo
```

執行測試與打包：

```powershell
$env:QT_QPA_PLATFORM = "offscreen"
.\.venv\Scripts\python.exe -m pytest -q
Remove-Item Env:QT_QPA_PLATFORM
.\build_release.ps1
```

打包腳本會先執行測試，通過後才產生 `release/QuotaDock.exe`；發布時由 [GitHub Actions](https://github.com/and910805/QuotaDock/actions) 重跑。測試使用隔離資料與替身，各項測試結果與未涵蓋範圍見[驗證紀錄](驗證紀錄.md)。請依紀錄標明的版本解讀，較早版本的結果無法代表 v1.5.1 已完成相同的實機驗收。

<details>
<summary>發布新版本</summary>

1. 更新 `APP_VERSION` 並通過測試，提交程式碼後建立對應的 `v*` 標籤並推送。預設分支為 `mainer`。
2. [發布流程](.github/workflows/release.yml)會安裝固定依賴、測試、打包，並上傳 `QuotaDock-Windows-x64.exe`。
3. 若已有草稿 Release，執行檔會上傳至草稿，仍需檢查後手動公開；若沒有 Release，流程會直接建立正式版。
4. 工作流程也支援手動執行，但必須選擇 `v*` 標籤。

正式公開前確認版本號、發布說明、執行檔與下載測試，並附上原始碼、第三方授權及校驗碼。

</details>

## 授權

本專案延續 [and910805/QuotaDock](https://github.com/and910805/QuotaDock)，使用 [MIT 授權](LICENSE)。Qt／PySide6 等第三方元件的授權與元件清單見 [`licenses/`](licenses/)，正式 Release 另附授權壓縮檔。
