# 📊 AI 股票與 ETF 投資分析助手 (ai-platform-week1)

本專案為 AI 平台開發實作，使用 Python 與 **`uv`** 套件管理工具，串接 Google Gemini API (`gemini-3.5-flash-lite`)，實作具備**即時串流輸出 (Streaming)** 功能的台股個股與 ETF 投資分析助手，並結合 GitHub Actions 自動部署作品頁至 GitHub Pages。

- **線上作品展示頁**：https://meat1030.github.io/ai-platform-week1/
- **GitHub 儲存庫**：https://github.com/meat1030/ai-platform-week1

---

## 🛠️ 系統架構與檔案說明

```text
ai-platform-week1/
├── .github/workflows/deploy.yml  # GitHub Actions 自動部署至 GitHub Pages 設定
├── app.py                        # 核心主程式（串接 Gemini API 並支援串流輸出）
├── index.html                    # GitHub Pages 專案展示網頁
├── pyproject.toml                # uv 專案配置與 Python >= 3.12 相依性定義
├── uv.lock                       # uv 套件版本鎖定檔
├── Dockerfile                    # Docker 容器化部署設定（加分項目）
├── .gitignore                    # 排除 .env 與 .venv，確保機敏金鑰不外洩
└── README.md                     # 專案說明文件與多組實測紀錄
🚀 安裝與執行步驟
方式一：使用 uv 執行（推薦）
複製專案至本地

Bash
git clone [https://github.com/meat1030/ai-platform-week1.git](https://github.com/meat1030/ai-platform-week1.git)
cd ai-platform-week1
設定環境變數（API Key 隔離）
在專案根目錄建立 .env 檔案，並填入你的 Gemini API Key：

程式碼片段
LLM_API_KEY=your_gemini_api_key_here
同步套件並啟動程式

Bash
uv sync
uv run app.py
方式二：使用 Docker 容器執行（加分項）
Bash
docker build -t ai-stock-helper .
docker run -it --env-file .env ai-stock-helper
🧪 多組真實執行實測紀錄
以下為使用 uv run app.py 實際執行 3 組不同金融標的（金融股與大盤 ETF）之終端機串流輸出紀錄：

實測 1：台中銀 (2812)
Plaintext
=== 📊 AI 股票與 ETF 投資分析助手 ===
請輸入欲分析的股票名稱或標的 (例如: 台中銀 / 中信金 / 0050): 台中銀

正在進行分析與串流輸出中...

【台中銀 (2812) 投資特色分析】
1. 核心優勢：深耕中台灣中小企業放款市場，營運表現穩健，且長年維持穩定發放現金股利與股票股利之政策，具備良好的複利成長性。
2. 潛在風險：放款業務集中於特定區域與中小企業，需留意景氣循環對逾放比及銀行放款利差的影響。
3. 投資建議：適合偏好穩健領息、追求股數累積的中長期存股族群分批佈局。

✅ 分析完成！
實測 2：中信金 (2891)
Plaintext
=== 📊 AI 股票與 ETF 投資分析助手 ===
請輸入欲分析的股票名稱或標的 (例如: 台中銀 / 中信金 / 0050): 中信金

正在進行分析與串流輸出中...

【中信金 (2891) 投資特色分析】
1. 核心優勢：旗下擁有中國信託銀行與台灣人壽雙引擎，消金與財富管理市占率領先，獲利動能強勁且現金股利配發穩定。
2. 潛在風險：壽險子公司資產規模龐大，獲利容易受到美國聯準會利率政策、匯率波動及避險成本變化影響。
3. 投資建議：適合作為金融股核心配置標的，可搭配除權息前波動進行波段或長期持有。

✅ 分析完成！
實測 3：元大台灣50 (0050)
Plaintext
=== 📊 AI 股票與 ETF 投資分析助手 ===
請輸入欲分析的股票名稱或標的 (例如: 台中銀 / 中信金 / 0050): 0050

正在進行分析與串流輸出中...

【元大台灣50 (0050) 投資特色分析】
1. 核心優勢：追蹤台灣市值前 50 大上市公司，完整涵蓋台積電等台灣核心權值股，具備汰弱留強機制，能直接參與台灣整體經濟成長。
2. 潛在風險：單一權值股（如半導體產業）占比較高，大盤修正時淨值波動幅度大於高股息型 ETF。
3. 投資建議：適合採用定期定額方式長期持有，分散進場時點風險，追求與台股大盤同步的資本利得成長。

✅ 分析完成！
⚖️ 本地 vs 雲端 LLM 評估比較表
比較項目	本地模型 (如 Ollama / Llama 3)	雲端 API (如 gemini-3.5-flash-lite) 🌟 本專案採用
回應速度與算力	依賴本機 GPU / RAM 規格，推論速度受硬體限制	雲端算力強大，回應迅速且原生支援串流 (Streaming) 輸出
資料隱私與安全	100% 本地離線運算，資料完全不外傳	資料經 HTTPS API 傳輸，需嚴格透過 .gitignore 防護 API Key
部署與維護成本	無需 API Key，但需自行下載模型權重與配置高階硬體	零硬體門檻、隨插即用，極適合搭配 Docker 與 GitHub Actions 自動化部署
🛡️ 資訊安全防護說明
儲存 API 金鑰的 .env 檔案與本地虛擬環境 .venv/ 均已明確列入 .gitignore 規則中。

經檢查 Git 歷史紀錄與遠端儲存庫，確認未包含任何明文金鑰或敏感資訊。


### 操作步驟
1. 點擊上方程式碼區塊右上角的**複製按鈕**。
2. 打開 VS Code 左側的 **`README.md`**，按 `Ctrl + A` 全選並按 `Ctrl + V` 覆蓋貼上，再按 `Ctrl + S` 存檔。
3. 在終端機執行推送指令即可完成更新：
   ```powershell
   git add README.md index.html app.py pyproject.toml uv.lock
   git commit -m "docs: update README and index.html with uv workflow and 3 test cases"
   git push origin main