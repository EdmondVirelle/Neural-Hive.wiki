# 🤝 貢獻指南 (Contributing Guide)

我們歡迎任何形式的貢獻！無論是回報 Bug、提交新功能或是改善文件。

## 程式碼規範 (Code Standards)

- **語言**: 全專案強制使用 **TypeScript** [6]。
- **框架**: 前端使用 Vue 3 (Composition API)，後端使用 Node.js。
- **樣式**: 使用 Tailwind CSS 與 Shadcn/ui。
- **安全性**: 嚴格遵守 Electron 安全模型，禁止在 Renderer 開啟 `nodeIntegration` [4]。

## 常見開發流程

### A. 新增新的 Agent 支援

若您想提交對新 CLI 工具的支援，請遵循以下步驟 [7]：

1. 修改 `config/parsers.json`，新增 Regex 解析規則。
2. 更新 `src/types/shared.ts` 中的 `AgentType` 定義。
3. 更新 `src/stores/agentStore.ts` 中的 `generateName` 邏輯。

### B. 新增 IPC 通訊頻道

若功能涉及前後端溝通 [8]：

1. 在 `src/types/shared.ts` 定義新的 Channel 名稱。
2. 在 `electron/main.ts` 實作 Handler。
3. 在 `electron/preload.ts` 暴露 API。
4. 在前端透過 `window.electronAPI` 呼叫。

## 測試規範 (Testing)

在提交 Pull Request 之前，請務必確保所有測試通過。專案包含針對 Parser、Store 與 Manager 的單元測試 [7]。

```bash
# 執行所有測試
npm test

# 執行測試並產生覆蓋率報告
npm run test:coverage
```

> 目前主要測試模組包括 `parser.ts`, `agentStore.ts`, `output-throttler.ts` 等，總測試案例約 112+ 個。

## 提交 Pull Request (PR)

1. Fork 本專案。
2. 建立您的 Feature Branch (`git checkout -b feature/AmazingFeature`)。
3. 提交您的變更 (`git commit -m 'Add some AmazingFeature'`)。
4. 推送到 Branch (`git push origin feature/AmazingFeature`)。
5. 開啟 Pull Request。

感謝您的貢獻！❤️
