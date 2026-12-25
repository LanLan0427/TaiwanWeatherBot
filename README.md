# TaiwanWeatherBot (Discord/Line 氣象 & 天文機器人)

這個專案包含兩個自動化機器人：**每日氣象廣播**與**NASA 天文每日一圖 (APOD)**。它們會定時抓取資料，並透過 **Google Gemini AI** 生成生動有趣的解說，最後發送到 **Discord/Line** 頻道。

> **最新功能 (v2.0)**：
> 1. 全面升級 **Line Flex Message**，提供精美圖文卡片介面！
> 2. 支援 **Google Apps Script 全自動訂閱**，機器人加入群組即自動生效。

## ✨ 功能特色

### 🌤️ 台灣氣象機器人 (`weather_bot.py`)
- **資料來源**：中央氣象署 (CWA) 開放資料平台。
- **功能**：
  - 抓取全台各縣市未來 12 小時的天氣預報（氣溫、降雨機率、天氣現象）。
  - 將縣市分為北、中、南、東、外島五大區塊整理顯示。
  - **AI 點評**：使用 Gemini AI 扮演「幽默氣象播報員」，提供今日重點、天氣觀察與穿搭建議。
- **發送方式**：
  - **Line**：精美 Flex Message 卡片，依降雨機率顯示不同顏色圖示。
  - **Discord**：Rich Embed 格式。

### 🌌 NASA 天文機器人 (`nasa_bot.py`)
- **資料來源**：NASA APOD API (若 API 失敗會自動切換為網頁爬蟲模式)。
- **功能**：
  - 抓取每日一張天文精選圖片 (Image of the Day)。
  - **AI 解說**：使用 Gemini AI 生成兩段內容：
    - **📖 宇宙日記**：感性的第一人稱短文。
    - **🔭 天文科普**：白話文解釋天文現象。
  - 具備強大的容錯機制 (API 重試、爬蟲備援)。
- **發送方式**：
  - **Line**：沉浸式宇宙風格卡片，支援一鍵下載高清大圖。
  - **Discord**：Rich Embed 格式。

---

## 🛠️ 安裝與設定

### 1. 環境需求
- Python 3.11 或以上
- 建議使用虛擬環境

### 2. 安裝套件
請執行以下指令安裝所需套件：
```bash
pip install -r requirements.txt
```

### 3. 設定環境變數 (Secrets)
本專案依賴環境變數來管理金鑰。

#### 🔹 GitHub Actions
請在 **Settings -> Secrets and variables -> Actions** 中設定 Repository Secrets。

#### 🔹 本機開發 (.env)
本專案支援 `.env` 檔案。請複製 `.env.example` 並重新命名為 `.env`，然後填入您的金鑰 (此檔案已忽略，不會上傳)。
```bash
cp .env.example .env
```

| 變數名稱 | 說明 | 必填 | 取得方式 |
| :--- | :--- | :--- | :--- |
| `WEBHOOK_URL` | Discord Webhook 網址 | ✅ | Discord 頻道設定 -> 整合 -> Webhook |
| `GEMINI_API_KEY` | Google Gemini API Key | ✅ | [Google AI Studio](https://aistudio.google.com/) |
| `GEMINI_MODEL` | Gemini 模型名稱 (GitHub Actions 請設在 Variables 分頁) | 🟡 | 選填，預設 `gemini-3.5-flash-lite` |
| `CWA_API_KEY` | 中央氣象署 API Key | ✅ | [氣象資料開放平台](https://opendata.cwa.gov.tw/) |
| `NASA_API_KEY` | NASA API Key | 🟡 | [NASA APIs](https://api.nasa.gov/) (建議申請，雖有 DEMO_KEY 但限制多) |
| `LINE_TOKEN` | Line Channel Access Token | 🟡 | [Line Developers Console](https://developers.line.biz/) (啟用 Line 通知必填) |
| `SUBSCRIBER_API_URL` | 自動訂閱 API (GAS) | ✅ | **必填**，透過 Google Apps Script 實作自動訂閱功能 (詳見 `walkthrough_gas.md`) |

> **⚠️ 注意**：本專案已移除手動設定 `LINE_USER_ID` 的方式，請務必部署 GAS 腳本來啟用自動訂閱功能。

---

## 🤖 自動訂閱系統 (Auto-Subscribe)

本專案採用 **Google Apps Script (GAS)** 作為中介層，實現「隨加隨用」的體驗：
1. 參考 `walkthrough_gas.md` 部署 GAS 腳本。
2. 將生成的 Webhook URL 填入 Line Developers Console。
3. 將 GAS 應用程式網址填入 `.env` 的 `SUBSCRIBER_API_URL`。
4. **完成！** 之後只要把機器人加入任何群組，該群組就會自動收到隔天的廣播。

---

## 🚀 使用方法

### 本機執行
確保環境變數已設定後，可直接執行 Python 腳本：

**執行氣象機器人：**
```bash
python weather_bot.py
```

**執行 NASA 機器人：**
```bash
python nasa_bot.py
```

### GitHub Actions 自動化
本專案已包含 GitHub Actions 設定檔：
- **氣象廣播** (`WeatherBot.yml`)：預設為**每天台灣時間 06:00 (UTC 22:00)** 自動執行。
- **NASA 宇宙日記** (`nasa.yml`)：預設為**每天台灣時間 22:00 (UTC 14:00)** 自動執行。

> [!TIP]
> **預設為停用狀態**：為了避免與您的私有專案重複執行，此儲存庫的自動排程預設為**註解 (Disabled)** 狀態。
> 若您 Fork 本專案並希望啟用自動廣播，請編輯 `.github/workflows/*.yml` 檔案，將 `schedule` 區塊的註解 (`#`) 移除即可。

---

## 📂 專案結構
```
TaiwanWeatherBot/
├── .github/workflows/
│   ├── WeatherBot.yml    # 台灣氣象廣播排程
│   └── nasa.yml          # NASA 宇宙日記排程
├── weather_bot.py        # 氣象機器人主程式 (含 Flex Message 生成)
├── nasa_bot.py           # NASA 機器人主程式 (含 Flex Message 生成)
├── walkthrough_gas.md    # GAS 自動訂閱部署教學
├── requirements.txt      # Python 套件清單
├── .gitignore            # Git 忽略清單
├── LICENSE               # 授權文件
└── README.md             # 專案說明文件

```

---

## 🤝 如何貢獻 (Contributing)
歡迎提交 Issue 或 Pull Request 來改進這個專案！

1. Fork 這個專案
2. 建立您的 Feature Branch (`git checkout -b feature/AmazingFeature`)
3. 提交您的變更 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到 Branch (`git push origin feature/AmazingFeature`)
5. 開啟 Pull Request

## 📝 授權 (License)
本專案採用 [MIT License](LICENSE) 授權。
