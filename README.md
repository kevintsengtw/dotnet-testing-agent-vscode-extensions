# Dotnet-Testing-Agent 工具包

在 VS Code 中安裝與管理 Claude Code、Codex 的 .NET 測試工作流程。工具包會將工作流程所需的 Skills、Agents 與 scripts 部署到專案工作區，並提供安裝、升級、修復、解除安裝及環境診斷。

[使用方式](#使用方式) · [範例專案](#範例專案與操作指南) · [工作區模式更新](#工作區模式更新) · [問題排查](#環境診斷與問題排查) · [.NET 測試相關專案](#net-測試相關專案)

## 功能介紹

- **測試工作流程**　Claude Code 和 Codex 各有 Full 與 Lite 兩種模式。Full 支援 Unit、TUnit、Integration 和 Aspire，Lite 專注於單元測試。四種模式可在同一工作區並存。
- **安裝與管理**　可逐一安裝、升級、修復或解除安裝各模式。環境診斷會檢查 Node.js、CLI、工作流程版本、檔案和設定。
- **預設提示詞**　可離線查看與複製範本。將範本貼到 Claude Code 或 Codex 對話並送出後，才會啟動工作流程。
- **Codex Agent 設定**　可為每個 Agent 選擇模型與推理強度，Full 和 Lite 各自保留設定。
- **Code Coverage**　依測試專案使用的 VSTest 或 Microsoft.Testing.Platform（MTP）產生覆蓋率與 HTML 報告指令。

## 最新版本：v0.8.8

下載 [v0.8.8 Release](https://github.com/kevintsengtw/dotnet-testing-agent-vscode-extensions/releases/tag/v0.8.8) 中的 `dotnet-testing-agent-0.8.8.vsix`。安裝與升級步驟見 [v0.8.8 安裝指南](docs/v0.8.8.md)。

## v0.8.8：Codex Lite 更新與 GPT-6.3 Astra

內建 Codex Lite 更新至 v1.2.6，支援 GPT-6.3 Astra 的 Standard credits 用量換算。Codex Full／Lite 的 Agent 模型選單可選 GPT-6.3 Astra。Codex Full 內建來源為 v1.3.1，Codex Lite Author 和 Verifier 的來源預設為 GPT-6.2 Sol／Medium。

歷次變更請見 [CHANGELOG](CHANGELOG.md)，各版的安裝與升級步驟請見 [版本指南](docs/)。

## 使用方式

準備 VS Code 1.85 以上、Node.js 18 以上，以及工作流程所需的 Claude Code 或 Codex CLI 和 .NET SDK。

1. 下載 [最新版 VSIX](https://github.com/kevintsengtw/dotnet-testing-agent-vscode-extensions/releases/latest)，在 VS Code 的擴充套件面板選擇 **Install from VSIX...**，安裝後完整重啟 VS Code。
2. 開啟目標工作區，在工具包側邊欄展開「Claude 模式」或「Codex 模式」，選擇要使用的 Full 或 Lite。首次使用時選擇「安裝」。若無法取得線上版本，可使用 VSIX 內建的完整離線版本。
3. **已安裝工作流程的工作區**請先執行環境診斷，再依「總覽」提示升級。例如，若 Codex Lite 低於 v1.2.6，請在「Codex 模式 → Lite → 總覽」選擇「升級安裝至 v1.2.6」。完成後確認版本並重新執行環境診斷。
4. 如需設定 Codex Agent，從「Agents」逐一選擇模型與推理強度。按「套用」後執行 **Developer: Reload Window**，再開啟新的 Codex 對話。 [Codex Agent 模型設定](#codex-agent-模型設定)
5. 從該模式的「預設提示詞」複製所需範本，貼到對應的 Claude Code 或 Codex 對話，填入以工作區根目錄為基準的 `.csproj` 相對路徑與測試目標後送出。Codex Lite 的單元測試使用 `$dotnet-testing-lite-orchestrator-unit`。 [Unit 範例](samples/unit/practice/README.md#選擇操作範圍)

Codex Lite 工作流程完成後，可開啟對話回覆列出的 `usage/result.html`。使用 GPT-6.3 Astra 且要查看 credits 試算時，請選擇「按 Standard 模式換算」。

## 範例專案與操作指南

從[公開儲存庫](https://github.com/kevintsengtw/dotnet-testing-agent-vscode-extensions)選擇 **Code → Download ZIP** 或使用 Git 複製儲存庫，取得完整的 `samples/` 目錄。VSIX 不含範例與指南。初次練習請先閱讀[工作區準備與工具設定](samples/guides/getting-started.md)。

| 練習 | 操作入口 | 適用條件 |
| --- | --- | --- |
| Unit | [Unit：指定方法、單一類別與多類別範圍](samples/unit/practice/README.md) | Claude／Codex Full 或 Lite；多類別使用 Full |
| Integration | [Integration：API 操作、單一 Controller 與多個目標](samples/integration/practice_integration/README.md) | Full、Linux containers |
| Aspire | [Aspire：指定端點、預約流程與跨服務檢查](samples/aspire/practice_aspire/README.md) | Full、Linux containers |
| TUnit | [TUnit：指定方法、整個類別與 xUnit 移轉](samples/tunit/practice_tunit/README.md) | Full |
| MTP 原生 Coverage | [MTP 原生 Code Coverage：Step by Step](samples/coverage-mtp-native/README.md) | 不需 AI 模式；另需覆蓋率工具 |
| MTP 舊版相容 Coverage | [MTP 舊版相容 Code Coverage：Step by Step](samples/coverage-mtp-legacy/README.md) | 不需 AI 模式；另需覆蓋率工具 |

前四種練習都提供 .NET 8、9、10 範例。完成練習後，可參考[套用到自己的專案](samples/guides/apply-to-your-project.md)調整提示詞。更多操作說明見[範例總覽](samples/README.md)。

### Code Coverage

「Code Coverage」可獨立使用，無須安裝工作流程。選擇方案與測試範圍後，從面板複製同一組指令，在工作區根目錄用 PowerShell 先執行 Coverage，再執行 HTML Report。重新掃描或變更選擇後，請重新執行 Coverage。詳見 [Code Coverage 操作步驟](docs/v0.8.3.md#code-coverage-使用方式)。

## Full／Lite 模式

以下 v0.8.0 截圖供辨識查看模式與安裝狀態。使用 v0.8.8 時，請依面板目前顯示的版本與操作按鈕執行。

![Codex Full 與 Lite 可同時安裝，目前查看模式與安裝狀態分開顯示](images/v0.8.0-codex-modes-overview.png)

藍色實心按鍵與「✓ 目前」代表目前查看的模式；`● 已安裝`／`○ 尚未安裝` 則是獨立的安裝狀態。切換查看不會修改工作區，也不會改變另一模式的安裝內容。

## Codex Agent 模型設定

在「Agents」分頁，Codex Full 的 16 個 Agent 依 Unit、Integration、Aspire、TUnit 分組，Codex Lite 則有 Author 和 Verifier。每張卡片會列出「來源預設」和「目前」設定。

模型選單包含 GPT-6.3 Astra、GPT-6.2 Astra 和 GPT-6.2 Sol。未自訂時，選單預選 GPT-6.2 Sol。請以卡片上的「目前」確認實際設定。Codex Lite v1.2.6 的兩個 Agent 預設為 `gpt-6.2-sol / medium`。

![Codex Lite 的 Agent 資產狀態與模型設定集中在同一卡片](images/v0.8.0-codex-lite-agent-settings.png)

上圖為 v0.8.0 的介面示意。請在要調整的卡片選擇模型和推理強度（Low、Medium、High、XHigh 或 Max），按「套用」儲存，或按「重設」還原該 Agent 的來源預設。完成後執行 **Developer: Reload Window**，再開啟新的 Codex 對話。

## 工作區模式更新

安裝新版 VSIX 後，工作區仍使用原本的工作流程。請在各模式的「總覽」比較已安裝、內建與線上版本，先執行環境診斷，再按需要選擇「升級安裝」。無須先解除安裝。

- 更新通知和「升級安裝」會檢查來源相容性。若無法查詢線上版本，或線上新版尚未受支援，仍可使用較新的相容內建版本。工具包不會將已安裝的模式降版。
- 升級會保留自訂檔案與 Agent 設定。遇到設定無效或受管理檔案有衝突時，請依診斷結果處理。若操作失敗，可在「輸出 → dotnet-testing-agent」查看原因與回復結果。
- 共用 Skills 有新版時，工具包會顯示通知，不會自動改寫工作區。解除安裝單一模式時，會保留其他模式仍使用的檔案。

舊版工作區的移轉注意事項請參考[從 v0.7.0 升級](docs/v0.8.1.md#從-v070-升級)或[從 v0.8.0 升級](docs/v0.8.1.md#從-v080-升級)。

### v0.8.8 內建離線版本

| 內容 | 內建版本 |
| --- | --- |
| Claude Full | `v1.7.3` |
| Claude Lite | `v1.2.0` |
| Codex Full | `v1.3.1` |
| Codex Lite | `v1.2.6` |
| Shared Skills | `v2.4.5` |
| unit-test-scenarios | `d0050198` 精確 commit |

## 環境診斷與問題排查

- **找不到 Codex CLI**　若出現 `ENVIRONMENT_CODEX_CLI_MISSING`，請在新開的終端機執行 `codex --version`。確認 PATH 包含指令所在目錄後，完全關閉並重新開啟 VS Code，再執行環境診斷。
- **Codex Lite 無法還原套件**　若出現 `blocked / nuget-restore-unavailable`，請保留專案路徑與錯誤碼，依照 [NuGet 預檢排查](samples/guides/troubleshooting.md#codex-lite-nuget-預檢失敗)確認套件來源與快取。
- **Claude Full 與 Lite 共存**　Claude Full v1.7.3 的用量可能包含同一工作階段的 Lite 記錄。若診斷提示 Lite 索引與共用目錄的 Skills 數量不同，請保留原始索引，無須重新產生。

### 交易回復後的殘留檔案

環境診斷若列出 `TRANSACTION_RECOVERY_REQUIRED` 或 `TRANSACTION_DISCARD_CLEANUP_REQUIRED`，表示仍有該工作區的交易資料需要人工檢查。這些是提醒，不能只憑警告碼判定原檔已復原或資料可刪除；環境診斷不會自動清理。

| 項目 | 位置與用途 |
| --- | --- |
| 交易備份目錄 | 位於工作區的上一層，名稱形如 `.dta-workflow-backup-<識別碼>`，包含 `transaction.json`，也可能保留尚需復原的檔案。 |
| discard | 位於原 target 旁，名稱形如 `<原檔名>.dta-discard-<識別碼>`。回復時會先將當時的 target 移到此處，再將原檔放回；因此 discard 可能含失敗操作寫入的內容。 |

人工處理順序：

1. 暫停該工作區的安裝、更新、修復及 Agent 設定操作，保留環境診斷報告；若操作失敗，也保留「輸出 → dotnet-testing-agent」中可取得的結果與路徑。
2. 先將目前檔案、指定的 discard 及備份目錄另存於需留存的位置。開啟該備份目錄的 `transaction.json`，核對 `workspaceRoot` 是否為本工作區，並逐一確認 entries 的 `relativePath`、`backup`、`discard` 與實際檔案。不要修改 journal 來消除警告，也不要只因 state 顯示 `rolled-back` 或檔案存在就認定已復原。
3. 依操作前的備份、版本控制與實際內容，確認所有受影響檔案已正確復原，或原本不存在的項目已回復為不存在，且不再需要交易中的復原資料。仍有失敗、檔案缺漏、內容不符、journal 無法解讀或歸屬不明時，保留全部資料並停止處理。
4. 確認後，先保留 discard 中需要的內容，再人工移除已核對為該筆交易的 discard；若它已不存在，繼續核對對應備份目錄。只處理核對過的精確路徑，不依名稱批次刪除。
5. 確認該筆交易的 discard 已處理，且不再需要復原資料後，才人工移除對應的整個備份目錄（含 `transaction.json`）。只移除 discard 仍可能留下備份提醒；先刪備份則可能讓診斷失去尋找 discard 的紀錄，不能用來略過檢查。
6. 重新執行環境診斷，確認這筆交易的提醒已消失。若仍有提醒，依報告列出的其他路徑逐筆檢查，不要將其他交易或使用者檔案一併清理。

## .NET 測試相關專案

想了解測試技巧，可以從 30 天挑戰的範例開始。工具包使用的共用 Skills 和四種工作流程各有獨立的儲存庫，可在各專案查閱使用說明與版本資訊。

| 儲存庫 | 內容 |
| --- | --- |
| [30Days_in_Testing_Samples](https://github.com/kevintsengtw/30Days_in_Testing_Samples) | 2025 iThome 鐵人賽《重啟挑戰：老派軟體工程師的測試修練》的原版範例程式。 |
| [30days-in-testing-net10](https://github.com/kevintsengtw/30days-in-testing-net10) | 同系列的 .NET 10 更新版，包含文章與可執行範例，採用 xUnit v3 和 Microsoft Testing Platform。 |
| [dotnet-testing-agent-skills](https://github.com/kevintsengtw/dotnet-testing-agent-skills) | 從 30 天挑戰整理出的 .NET 測試 Skills，也是工具包內建共用 Skills 的來源。 |
| [Claude Full 工作流程](https://github.com/kevintsengtw/dotnet-testing-agent-orchestration-claude) | Claude Code 完整模式的上游，支援 Unit、TUnit、Integration 和 Aspire 測試。 |
| [Claude Lite 工作流程](https://github.com/kevintsengtw/dotnet-testing-agent-orchestration-claude-lite) | Claude Code 精簡模式的上游，專注於單元測試。 |
| [Codex Full 工作流程](https://github.com/kevintsengtw/dotnet-testing-agent-orchestration-codex) | Codex 完整模式的上游，支援 Unit、TUnit、Integration 和 Aspire 測試。 |
| [Codex Lite 工作流程](https://github.com/kevintsengtw/dotnet-testing-agent-orchestration-codex-lite) | Codex 精簡模式的上游，專注於單元測試。 |
