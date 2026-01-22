--------------------------------------------------------------------------------
# 安裝與啟動 (Installation & Setup)

本指南將協助您取得 Neural Hive 的原始碼，並在本地環境中啟動開發模式或建置生產版本。

## 1. 取得專案程式碼 (Clone Repository)

首先，請將專案複製到您的本地電腦，並進入專案目錄 [1]：

```bash
# 複製專案
git clone https://github.com/your-org/neural-hive.git

# 進入專案資料夾
cd neural-hive
注意：請將 URL 中的 your-org 替換為實際的 GitHub 使用者名稱或組織名稱 (例如 EdmondVirelle)。
2. 安裝依賴套件 (Install Dependencies)
在開始之前，必須安裝 Node.js 相關的依賴套件。如果您需要運行 execution/ 目錄下的 Python 腳本，也建議一併安裝 Python 依賴。
# 安裝 Node.js 依賴 (必要)
npm install

# (選用) 安裝 Python 依賴
# 如果 execution/parse_lint.py 需要額外套件，建議建立並安裝 requirements.txt
# pip install -r execution/requirements.txt
3. 啟動開發模式 (Development Mode)
開發模式支援 Hot-reloading (熱重載)，這意味著當您修改程式碼時，應用程式會自動更新，無需重啟。
您通常需要開啟 兩個終端機視窗 (Terminal Tabs) 來分別運行以下指令：
終端機 1：啟動前端伺服器
此指令會啟動 Vite 開發伺服器，負責處理 Vue 前端頁面的即時編譯。
npm run dev
終端機 2：啟動 Electron 主程式
此指令會啟動 Electron 視窗並載入上述的 Vite 伺服器內容。
npm run dev:electron
4. 建置生產版本 (Production Build)
當您準備發布應用程式或生成可執行檔時，請依序執行以下指令：
# 步驟 1: 建置前端資源
# 將 Vue 應用程式編譯為靜態檔案
npm run build

# 步驟 2: 打包 Electron 應用程式
# 將主進程與前端資源打包為可執行檔 (如 .exe, .dmg, .AppImage)
npm run build:electron
常見問題
• 連接埠衝突：預設開發伺服器使用 5173 連接埠。若需更改，請設定 VITE_PORT 環境變數。
• 平台差異：建置生產版本時，通常會根據您當前的作業系統生成對應的安裝檔。

--------------------------------------------------------------------------------
上一步：[[系統需求 | Requirements]] 下一步：[[快速上手 | Quick Start]]