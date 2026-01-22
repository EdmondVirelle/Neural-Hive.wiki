日誌與監控 (Logs and Monitoring)

Neural Hive 不僅是執行指令，更是一個強大的監控中心，協助您理解 AI 的決策過程與運行狀態。

## 1. 真實終端機輸出 (Real-time Output)

系統底層使用 `node-pty` 與 `xterm.js`，這意味著：
*   **完整呈現**: 保留了 CLI 工具的所有顏色 (Syntax Highlighting)、游標移動與格式 [3]。
*   **互動性**: 支援互動式問答 (如 `Yes/No` 確認)，您可以在專注模式下直接鍵入回應 [3]。
*   **效能優化**: 內建 **Output Throttler (輸出節流器)**，即使 Agent 瘋狂輸出大量文字 (如 `cat` 大檔案)，UI 也不會凍結 (每 100ms 更新一次) [5], [6]。

## 2. 智慧狀態解析 (Intelligent Parsing)

系統透過 `parser.ts` 與 `parsers.json` 中的正則表達式，實時監控輸出串流並判斷狀態 [2], [4]：

| 狀態 | 觸發條件 (範例) | 視覺回饋 |
| :--- | :--- | :--- |
| **THINKING** | 偵測到 `Thinking`, `Analyzing`, `Planning` | 黃色標籤 |
| **WORKING** | 偵測到 `Writing`, `Reading`, `Searching` (Tool Use) | 綠色標籤 + 呼吸燈 |
| **ERROR** | 偵測到 `Error`, `Exception`, `Failed` | 紅色標籤 + 任務列紅點 |
| **WAITING** | 偵測到等待使用者輸入的 Prompt | 藍色標籤 |

## 3. 技能與思維追蹤 (Skill Tracking)

在**專注模式**的右側面板，系統會從雜亂的 Log 中提取關鍵資訊 [3], [2]：
*   **Chain of Thought (思維鏈)**: 記錄 Agent 的思考過程節點。
*   **Skills Used (使用技能)**: 列出 Agent 具體調用了哪些工具 (例如 `run_terminal_cmd`, `read_file`)，方便您快速回溯操作歷史。

## 4. 錯誤警示 (Alerts)

當任何 Agent 進入 **ERROR** 狀態時：
1.  該 Agent 卡片會立即變紅。
2.  工作列 (Taskbar) 上的應用程式圖示會顯示紅色標記 (Badge)，確保您在切換視窗時也能收到通知 [2]。