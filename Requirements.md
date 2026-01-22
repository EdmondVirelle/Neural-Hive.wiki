--------------------------------------------------------------------------------
# 系統需求 (System Requirements)

在開始安裝與運行 **Neural Hive** 之前，請確保您的開發環境符合以下軟體與作業系統需求。

## 1. 核心軟體需求 (Prerequisites)

為了編譯與運行 Electron 及 Vue 應用程式，您必須安裝以下工具 [1]：

| 軟體 | 版本要求 | 必要性 | 說明 |
| :--- | :--- | :--- | :--- |
| **Node.js** | **18.x** 或更高 | ✅ 必要 | 專案的核心運行環境 (Electron/Vue)。 |
| **npm** | **9.x** 或更高 | ✅ 必要 | 用於安裝依賴套件與執行腳本。 |
| **Python** | **3.x** | ⚪ 選用 | 僅在需要運行 `execution/` 目錄下的特定腳本時需要。 |

> 💡 **建議**：若您的電腦中有多個專案，建議使用 `nvm` (Node Version Manager) 來切換至 Node.js 18+ 版本以確保相容性。

## 2. 作業系統支援 (Operating Systems)

Neural Hive 可以在以下主流作業系統上運行 [1]：

*   **Windows**: Windows 10 或更高版本
*   **macOS**: macOS 10.15 (Catalina) 或更高版本
*   **Linux**: 支援大多數現代發行版

## 3. 開發環境變數 (Environment Variables)

若您是開發者，可以透過設定以下環境變數來調整開發伺服器的行為。這些變數通常在啟動開發模式時使用 [2]：

| 變數名稱 (Variable) | 描述 | 預設值 (Default) |
| :--- | :--- | :--- |
| `NODE_ENV` | 環境模式 (Development / Production) | `development` |
| `VITE_PORT` | Vite 開發伺服器的連接埠 | `5173` |

## 4. 硬體資源說明

Neural Hive 設計上支援同時運行 **20 個以上的 Agent** [3]。

然而，由於每個 Agent 都會模擬一個獨立的終端機進程 (node-pty) 並可能佔用記憶體，**實際可流暢運行的數量取決於您的系統資源 (System Resources)** [3]。建議在記憶體充足的環境下使用以獲得最佳體驗。

---