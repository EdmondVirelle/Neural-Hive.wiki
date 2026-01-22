# 設定檔說明 (Configuration)

Neural Hive 的強大之處在於其**設定驅動 (Config-Driven)** 的架構。您不需要修改任何程式碼，只需編輯設定檔，即可新增對新 AI CLI 工具的支援，或調整現有工具的狀態判斷邏輯 [1]。

所有解析規則都定義在 `config/parsers.json` 檔案中。

## 1. 檔案位置

- **路徑**: `neural-hive/config/parsers.json`
- **用途**: 定義系統如何識別 CLI 工具的輸出，並將其轉換為 UI 上的狀態（如 `THINKING`、`WORKING`、`ERROR`）。

## 2. 結構說明 (Structure)

該 JSON 檔案包含一個主要的 `parsers` 物件，其中每個鍵 (Key) 代表一個 Agent 的識別代碼。

### 參數詳解

| 欄位 (Key) | 類型 | 說明 |
| :--- | :--- | :--- |
| `name` | String | 在 UI 卡片標題上顯示的名稱 (例如 "Claude Code")。 |
| `command` | String | 實際執行的終端機指令 (例如 `claude`, `gemini`, `aider`)。 |
| `patterns` | Object | 包含用於解析輸出的 **正規表達式 (Regex)** 字串。 |

### Patterns (解析模式)

這是最核心的部分，系統會根據這裡定義的規則來判斷 Agent 目前在做什麼 [2]：

- **`thinking`**: 當輸出文字符合此規則時，狀態切換為 🟡 **Thinking**。通常用於捕捉 "Thinking", "Analyzing", "Planning" 等關鍵字。
- **`tool_use`**: 當輸出文字符合此規則時，狀態切換為 🟢 **Working**。用於捕捉檔案讀寫、搜尋或執行指令的動作 (如 "Reading", "Writing")。
- **`error`**: 當輸出文字符合此規則時，狀態切換為 🔴 **Error**。用於捕捉 "Error", "Exception", "Failed" 等關鍵字。

## 3. 設定範例 (Example)

以下是 `parsers.json` 中針對 **Claude** 工具的預設設定範例 [2]：

```json
{
  "parsers": {
    "claude": {
      "name": "Claude Code",
      "command": "claude",
      "patterns": {
        "thinking": "Thinking|Analyzing|Considering",
        "tool_use": "\\[Tool Use\\]|Reading|Writing|Searching",
        "error": "Error|Exception|Failed"
      }
    }
  }
}
```

## 4. 如何新增自定義工具 (Customization)

如果您想支援一個新的 AI 工具（例如 "SuperAI"），請依照以下步驟操作：

1. 開啟 `config/parsers.json`。
2. 在 `parsers` 物件中新增一個新的區塊。
3. 觀察該工具在終端機中的輸出文字特徵。
4. 編寫對應的 Regex 規則。

**範例：**

```json
"superai": {
  "name": "Super AI CLI",
  "command": "super-ai",
  "patterns": {
    "thinking": "DeepThought|Processing",
    "tool_use": "Executing|FileIO",
    "error": "Fatal Error|Crash"
  }
}
```

## 5. 常見問題與除錯

**Q: 為什麼我的 Agent 一直顯示 "Unknown Status" 或狀態不準確？**

A: 這通常是因為 CLI 工具的輸出格式與 `parsers.json` 中的正規表達式不匹配。

- 請進入 **專注模式 (Focus Mode)** 觀察終端機的實際輸出。
- 檢查輸出的關鍵字（大小寫敏感）是否包含在您的 Regex patterns 中。
- 修改 `parsers.json` 後，建議重新啟動 Neural Hive 以確保設定生效。

---

上一步：[[核心功能介紹 | Core Features]] | 返回：[[Home]]
