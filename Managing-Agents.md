Agent 管理 (Managing Agents)
檔案名稱: Managing-Agents.md
# Agent 管理 (Managing Agents)

本章節說明如何在其生命週期內建立、控制與移除 AI Agent。Neural Hive 設計上支援同時運行 **20 個以上** 的 Agent 實例 [3]。

## 1. 新增 Agent (Adding Agents)

要啟動一個新的助手，請執行以下步驟：

1.  點擊主介面左上角的 **[+]** 按鈕。
2.  從下拉選單中選擇 Agent 類型。預設支援以下類型 (需安裝對應 CLI 工具) [3]：
    *   **Claude Code** (`claude`)
    *   **Gemini CLI** (`gemini`)
    *   **Aider** (`aider`)
3.  系統會自動分配一個唯一名稱 (如 `Claude-01`) 並啟動獨立的終端機進程。

> **提示**: 若要新增自定義工具 (Custom Tools)，請參考 [[設定檔說明 | Configuration]] 修改 `parsers.json` [4]。

## 2. 生命周期控制 (Lifecycle Control)

您可以對每個 Agent 進行獨立的程序控制 [3]：

*   **啟動 (Start)**: 初始化 Agent 進程。
*   **暫停/停止 (Pause/Stop)**: 暫時凍結或終止該終端機進程。
*   **重啟 (Restart)**: 當 Agent 卡死或無回應時，可強制重啟。
*   **移除 (Remove)**: 關閉進程並將卡片從網格中移除。

## 3. 多實例策略 (Multi-instance Strategy)

Neural Hive 的強項在於並行處理。建議的使用策略包括：
*   **分工合作**: 開啟一個 `Claude` 負責寫程式碼，同時開啟一個 `Gemini` 負責撰寫文檔。
*   **競爭審查**: 針對同一個 Bug，開啟三個 `Aider` 實例分別進行修復，看誰的解法最好。