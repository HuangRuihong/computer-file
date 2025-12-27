
# 專案名稱
**Focus Trading Workbench：專注型交易資訊蒐集與策略決策系統**

---

## 一、專案目標與問題定義

### 1. 問題背景
一般交易平台同時呈現大量標的、新聞、指標與即時數據，容易造成：
- 資訊過載（Information Overload）
- 訊息噪音高，影響策略一致性
- 決策依賴主觀判斷，難以回溯與驗證

### 2. 專案目標
本專案目標為設計一套**專注型交易工作台**：
- 僅關注 **1～5 檔股票**
- 自動蒐集「近兩週內」與標的高度相關的資訊
- 透過**規則式降噪機制**，過濾非關鍵訊息
- 整合 **技術面、基本面、新聞**
- 輸出 **Buy / Sell / Hold** 決策與回測驗證結果

---

## 二、系統整體架構

```

使用者輸入關鍵字（例如：台積電）
│
▼
Python 搜尋引擎（Google News RSS / GDELT）
│
▼
事件標準化（Event Schema）
│
▼
規則式降噪與重要度評分
│
▼
資料快取（SQLite）
│
▼
策略決策模組（技術指標 + 規則）
│
▼
回測模組（歷史價格）
│
▼
Dashboard 顯示（查詢 / 決策 / 理由）

```

---

## 三、技術選型（全部免費）

- 語言：Python 3.10+
- 資料來源  
  - 價格資料：`yfinance`（1D / 1H / 15m，分K限近 60 天）  
  - 新聞資料：
    - Google News Atom（中文即時）
    - GDELT DOC API（全球新聞索引）
  - 基本面（選用）：Alpha Vantage（每日更新）
- 後端框架：FastAPI
- 資料庫：SQLite
- 前端顯示：Streamlit（或 FastAPI + HTML）

---

## 四、資料模型設計（核心）

### 1. Watchlist（關注標的）
- symbol
- market（US / TW）
- note（使用者備註）

### 2. News / Event（統一事件模型）
- symbol
- event_type（NEWS / TECH_SIGNAL / PRICE_ALERT）
- title
- source
- url
- published_time
- severity（0–100）
- reason（為何重要）

### 3. Price Data（快取）
- symbol
- timeframe（1D / 1H / 15m）
- datetime
- open / high / low / close / volume

### 4. Signal / Decision
- symbol
- timeframe
- decision（Buy / Sell / Hold）
- confidence
- reasons（JSON）
- created_time

### 5. Backtest Result
- symbol
- strategy_name
- period
- total_return
- max_drawdown
- win_rate
- sharpe_ratio

---

## 五、完整執行步驟（實作流程）

### Step 1：建立專案結構
```

project/
├─ app/
│   ├─ main.py
│   ├─ api/
│   ├─ services/
│   ├─ strategies/
│   ├─ backtest/
│   ├─ db/
│   └─ utils/
├─ data/
├─ requirements.txt
└─ README.md

```

---

### Step 2：實作新聞搜尋引擎（關鍵字查詢）

#### 功能
- 使用者輸入關鍵字（如「台積電」）
- 回傳 **近 14 天內** 所有相關新聞：
  - 標題
  - 發布時間
  - 來源
  - 網址

#### 實作方式
- Google News Atom RSS
- GDELT DOC API
- 結果合併後：
  - 依時間排序
  - 去除重複（title + domain）

---

### Step 3：事件標準化（Event 化）

將不同來源的資料轉成統一格式：
```

NEWS_EVENT = {
symbol: "TSMC",
event_type: "NEWS",
severity: 65,
reason: "24小時內重大公司相關新聞",
source: "Reuters",
url: "...",
timestamp: "..."
}

```

---

### Step 4：規則式降噪機制（核心創新）

#### 降噪原則
- 只保留「會影響交易動作」的事件
- 同類型事件在 X 小時內只保留最新一筆
- 依規則給予重要度分數

#### 範例規則
- 新聞：
  - 24 小時內 + 關鍵字命中 → +40
  - 可信來源 → +20
- 技術面：
  - EMA 交叉 → +50
  - RSI 超買/超賣 → +30

---

### Step 5：技術指標與策略決策

#### 使用指標
- EMA(12), EMA(26)
- RSI(14)

#### 決策邏輯（範例）
- Buy：
  - EMA(12) 上穿 EMA(26)
  - RSI < 70
- Sell：
  - EMA(12) 下穿 EMA(26)
- 其餘情況：Hold

#### 輸出內容
- Decision：Buy / Sell / Hold
- Reasons（文字化解釋）
- Confidence（由規則分數加總）

---

### Step 6：回測模組

#### 回測資料
- 使用 1D 歷史價格（多年）
- 分K（1H / 15m）僅用於近期驗證

#### 指標輸出
- 累積報酬率
- 最大回撤
- 勝率
- Sharpe Ratio
- 交易清單

---

### Step 7：Dashboard 呈現

#### Watchlist 頁
- 最多 5 檔股票
- 每檔顯示：
  - 當前決策
  - 技術面快照
  - 近兩週重點新聞（已降噪）

#### 單檔詳細頁
- K 線（1D / 1H / 15m）
- 指標觸發點
- 回測績效
- 手動事件註記（台股第一手消息補充）

---

## 六、Demo 操作流程（口試用）

1. 輸入「台積電」
2. 系統列出近兩週所有相關新聞來源
3. 顯示降噪後的重要事件
4. 切換到技術面，展示策略訊號
5. 顯示 Buy / Sell / Hold 與理由
6. 展示歷史回測績效

---

## 七、專題可延伸方向
- 加入事件權重學習（非 ML）
- 策略版本管理
- 多標的時間線整合
- 自動產出交易日誌

---

## 八、專案特色總結
- 專注少量標的（≤5）
- 完全免費資料源
- 規則式、可解釋、可回測
- 解決實際交易資訊雜亂問題
- 適合資訊工程專題展示與口試

如果你需要，我可以下一步幫你把這份內容 **轉成老師版專題計畫書**（章節式、學術語氣），或直接補 **系統架構圖 + 資料表 SQL**。
