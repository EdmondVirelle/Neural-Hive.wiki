# 歡迎來到 Neural Hive 維基 (Wiki) 🐝

**Neural Hive** 是一個 AI 代理叢集指揮中心（AI Agent Cluster Command Center），這是一個基於 Electron 的桌面應用程式，旨在同時管理多個 AI 程式設計助手 [1]。

本 Wiki 旨在提供專案的詳細文檔、安裝指南、架構說明與開發規範。

---

## 📚 目錄導覽 (Table of Contents)

### 🚀 入門指南 (Getting Started)
*   **[[系統需求 | Requirements]]**: 了解運行 Neural Hive 所需的 Node.js 與環境設定 [2]。
*   **[[安裝與啟動 | Installation]]**: 如何 Clone 專案並啟動開發模式 (`npm run dev`) 或建置生產版本 [2][3]。
*   **[[快速上手 | Quick Start]]**: 第一次啟動後的基礎操作教學。

### 📖 使用者手冊 (User Guide)
*   **[[核心功能介紹 | Core Features]]**:
    *   **狀態監控**: 一眼掌握誰在思考 (Thinking)、誰在工作 (Working)、誰閒置 (Idle) [4][5]。
    *   **專注模式 (Focus Mode)**: 點擊卡片進入全螢幕終端機操作 [6]。
    *   **指令廣播 (Broadcasting)**: 一次向多個 Agent 發送相同指令 [7]。
*   **[[設定檔說明 | Configuration]]**: 如何透過 `parsers.json` 自定義 AI 工具的解析規則 [8]。

### 🛠️ 開發者專區 (Developer Zone)
*   **[[系統架構 | Architecture]]**: 深入了解 Electron 主進程、渲染進程與 `node-pty` 的整合方式 [9]。
*   **[[程式碼結構 | Code Structure]]**: `electron/` 與 `src/` 目錄下的檔案組織說明 [3]。
*   **[[如何新增 Agent | Adding New Agents]]**: 修改 Regex 解析規則與 TypeScript 定義的完整流程 [10]。
*   **[[測試與貢獻 | Testing]]**: 執行測試指令 (`npm test`) 與貢獻指南 [10][11]。

---

## 關於 Neural Hive

### 解決什麼問題？
當開發者需要針對不同任務使用多個 AI 助手（如 Claude Code, Gemini CLI, Aider）時，開啟多個終端機視窗容易造成混亂。Neural Hive 解決了「難以追蹤狀態」與「視窗切換繁瑣」的痛點，將所有 Agent 集中在單一介面管理 [1]。

### 核心技術堆疊
*   **前端**: Vue 3, TypeScript, Tailwind CSS, Shadcn/ui
*   **核心**: Electron, node-pty (TTY 模擬)
*   **狀態管理**: Pinia
*   **建置工具**: Vite [9][12]

### 安全性設計
專案嚴格遵循 Electron 安全模型，啟用沙箱模式 (Sandbox) 與上下文隔離 (Context Isolation)，並停用 Node Integration 以確保安全性 [11]。

---

## 常見問題 (FAQ)

**Q: 我可以支援新的 AI CLI 工具嗎？**
A: 可以。只需在 `config/parsers.json` 中新增解析設定，定義該工具的輸出模式 (Patterns) 即可，無需修改核心程式碼 [7][13]。

**Q: 支援多少 Agent 同時運行？**
A: 設計上支援 20+ 個並發 Agent，實際數量取決於您的系統資源 [6][11]。

**Q: 為什麼 Agent 卡片顯示 "Unknown Status"？**
A: 請檢查 `config/parsers.json` 中的正規表達式是否符合該 CLI 工具當前的輸出格式 [13]。

---

*Neural Hive 採用 [MIT License](LICENSE) 開源授權 [14][11]。*

--------------------------------------------------------------------------------