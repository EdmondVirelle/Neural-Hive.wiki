任務調度 (Task Orchestration)
檔案名稱: Task-Orchestration.md
# 任務調度 (Task Orchestration)

當您擁有一個 AI 代理叢集時，逐一輸入指令是非常低效的。Neural Hive 提供了**指令廣播 (Command Broadcasting)** 功能來解決這個問題。

## 1. 指令廣播 (Broadcasting)

廣播功能允許您將同一條 Prompt 同時發送給多個 Agent [5]。

### 操作步驟
1.  在主介面的 **Broadcast Input** (廣播輸入框) 中輸入指令。
2.  使用 **Tagging System (標籤系統)** 選擇目標 (例如 `All`, `Thinking`, 或特定選取的卡片) [5]。
3.  按下 Enter 發送。
4.  所有被選中的 Agent 會同時收到指令並開始工作。

## 2. 變數注入 (Variable Injection)

為了讓廣播指令更具彈性，系統支援變數注入功能。您可以在指令中插入變數，讓不同情境下的操作更自動化 [5]。

**語法範例:**
```text
Analyze {file_path} and fix the bugs found.
```
{file_path}: 系統會嘗試根據上下文或您預先設定的變數值，將其替換為實際的檔案路徑。

這讓您可以對一組 Agent 下達結構相同的指令，但應用於不同的檔案或參數。
## 3. 協同工作場景 (Use Cases)

大規模重構: 讓 5 個 Agent 同時對不同模組進行相同的 API 遷移操作。

交叉驗證: 廣播 "Review this code" 給 3 個不同的模型，獲取多樣化的審查意見。