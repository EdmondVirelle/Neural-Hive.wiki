# 開發環境設置 (Development Setup)

本指南將協助您在本地端建置 Neural Hive 並啟動開發模式。

## 1. 環境需求 (Prerequisites)

在開始之前，請確保您的系統已安裝以下工具 [5]：

- **Node.js**: 18.x 或更高版本
- **npm**: 9.x 或更高版本
- **Python**: 3.x (選用，僅執行特定腳本需要)
- **OS**: Windows 10+, macOS 10.15+, 或 Linux

## 2. 安裝步驟 (Installation)

```bash
# 1. Clone 專案庫
git clone https://github.com/EdmondVirelle/Neural-Hive.git
cd neural-hive

# 2. 安裝 Node.js 依賴套件
npm install

# 3. (選用) 安裝 Python 依賴
# pip install -r execution/requirements.txt
```

## 3. 啟動開發模式 (Running in Dev Mode)

由於 Electron 與 Vite 分別運行，您需要開啟 **兩個終端機視窗**：

### Terminal A (前端伺服器)

啟動 Vite Server，支援 Hot-reloading。

```bash
npm run dev
```

### Terminal B (Electron 主程式)

等待 Vite Server 啟動後，執行此指令開啟應用程式視窗。

```bash
npm run dev:electron
```

## 4. 建置生產版本 (Build for Production)

若要打包為可執行檔（如 `.exe` 或 `.dmg`），請依序執行：

```bash
# 1. 編譯前端 Vue 應用
npm run build

# 2. 打包 Electron 應用程式
npm run build:electron
```
