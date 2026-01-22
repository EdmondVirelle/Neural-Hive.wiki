# 🏛️ 系統架構設計 (Architecture Design)

Neural Hive 採用基於 **Electron** 的多進程架構，將核心業務邏輯（Main Process）與使用者介面（Renderer Process）嚴格分離，並透過 `node-pty` 實現與外部 CLI 工具的互動。

## 系統架構圖 (System Overview)

系統主要分為三層：Electron 應用層、IPC 通訊層與外部 CLI 進程層。

```mermaid
graph TD
    subgraph "Electron Application"
        subgraph "Main Process - Node.js"
            A["Process Manager"] --> B["node-pty / TTY Simulation"]
            C["Regex Parser"] --> A
            D["IPC Handler"]
        end

        subgraph "Renderer Process - Vue 3"
            E["Vue 3 UI"] --> F["Pinia Store"]
            E --> G["xterm.js / Terminal View"]
            F --> H["IPC Invoker"]
        end
    end

    B <--> I["External CLI Processes"]
    subgraph "Agent Cluster"
        I --> J["Claude Code"]
        I --> K["Gemini CLI"]
        I --> L["Aider / Others"]
    end

    H <--> D
```

> **註：** 上圖概念源自專案架構文件。

## 核心模組說明 (Core Modules)

### 1. Main Process (主進程)

位於 `electron/` 目錄，負責底層操作：

- **main.ts**: 應用程式入口，負責視窗建立與生命週期管理。
- **config-loader.ts**: 負責讀取與解析 `config/parsers.json` 設定檔。
- **broadcast-manager.ts**: 處理指令廣播邏輯，將單一指令分發給多個 Agent。
- **output-throttler.ts**: 為了防止大量文字輸出凍結 UI，實作了 100ms 的輸出節流機制。

### 2. Renderer Process (渲染進程)

位於 `src/` 目錄，負責 UI 呈現：

- **Vue 3 + TypeScript**: 建構響應式介面。
- **Pinia (agentStore.ts)**: 集中管理所有 Agent 的狀態（Thinking/Working/Idle）。
- **xterm.js**: 前端終端機模擬器，負責呈現帶有顏色高亮的 CLI 輸出。
- **Parser Utility (parser.ts)**: 前端的解析邏輯，用於即時識別狀態。

### 3. IPC Bridge (通訊橋樑)

- **preload.ts**: 作為安全橋樑，透過 `contextBridge` 僅暴露必要的 API 給前端，確保 `nodeIntegration: false` 的安全性。

## 目錄結構 (Directory Structure)

```
neural-hive/
├── electron/          # 後端邏輯 (Main Process)
├── src/               # 前端源碼 (Renderer Process)
│   ├── components/    # UI 元件 (AgentCard, TerminalView)
│   ├── stores/        # Pinia 狀態管理
│   └── utils/         # 工具函式 (Parser)
├── config/            # 設定檔 (parsers.json)
└── execution/         # 外部 Python 腳本 (選用)
```
