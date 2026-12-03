# gemcodex · 股票研究模型與投資監察總入口

集中管理港股／環球資源股估值模型、港交所主板回購監察、財經資訊自動採集與雲端開發環境。

---

## 一、線上互動看板（GitHub Pages 即開即用）

| 專案 | 線上看板 | 程式碼庫 | 說明 |
| --- | --- | --- | --- |
| **股票研究模型總控台** | [開啟總控台](https://gemcodex.github.io/stock-research-models/) | [`stock-research-models`](https://github.com/gemcodex/stock-research-models) | 全板塊 27 隻覆蓋股票即時股價、A+H 實算市值矩陣與分板塊估值模型 |
| **港股回購監察 App & PWA** | [開啟 PWA](https://gemcodex.github.io/hkex-buyback-monitor/) | [`hkex-buyback-monitor`](https://github.com/gemcodex/hkex-buyback-monitor) | 港交所主板每日回購監察、即時市值佔比分析與 6 分頁中文 Excel 匯出 |
| **中海油每日盈利與股息計算器** | [開啟計算器](https://gemcodex.github.io/cnooc-calculator/) | [`cnooc-calculator`](https://github.com/gemcodex/cnooc-calculator) | 中海油（`00883.HK`）Brent 油價掛鉤持股每日盈利與股息互動試算 |

### 股票研究分板塊直達入口（`stock-research-models`）

- **石油與天然氣**：[中海油 Research v34 (`00883.HK`)](https://gemcodex.github.io/stock-research-models/oil/index.html) · [六大油企盈利預測引擎](https://gemcodex.github.io/stock-research-models/oil/earnings-lab.html) · [中石油敏感度 (`00857.HK`)](https://gemcodex.github.io/stock-research-models/oil/petrochina/index.html) · [Brent $85 估值](https://gemcodex.github.io/stock-research-models/oil/brent85.html)
- **黃金與礦業**：[金礦股研究室 v2](https://gemcodex.github.io/stock-research-models/gold/index.html) · [紫金礦業 (`02899.HK`)](https://gemcodex.github.io/stock-research-models/mining/zijin-2899.html)
- **煤炭**：[香港煤炭股 IFRS 18 季互動模型 (`01088` · `01171` · `01898`)](https://gemcodex.github.io/stock-research-models/coal/index.html)
- **集運與油運**：[中遠海控 (`01919.HK`) 與集運同業](https://gemcodex.github.io/stock-research-models/shipping/index.html) · [中遠海能 (`01138.HK`) VLCC 回測](https://gemcodex.github.io/stock-research-models/shipping/cosco-energy-1138.html)
- **半導體與記憶體**：[三星電子 & SK 海力士 2027 HBM 情景估值](https://gemcodex.github.io/stock-research-models/value/semiconductor.html)
- **港股高息與嚴格淨現金**：[嚴格淨現金與 PB<1 價值池](https://gemcodex.github.io/stock-research-models/value/net-cash-pb.html) · [高息核心三股 (`00941` · `00883` · `00288`)](https://gemcodex.github.io/stock-research-models/value/hsi-core-three.html) · [恆指高息折讓](https://gemcodex.github.io/stock-research-models/value/hsi-high-dividend.html) · [萬洲國際 (`00288.HK`)](https://gemcodex.github.io/stock-research-models/value/wh-group-0288.html)

---

## 二、自動化監察與開發環境

| 專案 | 儲存庫 / 入口 | 說明 |
| --- | --- | --- |
| **信報公開新聞監察** | [`hkej-news-monitor`](https://github.com/gemcodex/hkej-news-monitor) | 每日香港時間 06:30 透過 GitHub Actions 自動採集信報公開標題與摘要，輸出 `latest.json`、`latest.csv` 與 `summary.md` |
| **Codex 雲端開發環境** | [`codex-codespace`](https://github.com/gemcodex/codex-codespace) · [一鍵建立 Codespace](https://codespaces.new/gemcodex/codex-codespace) | 預載 Node.js 22 與最新版 Codex CLI 的 GitHub Codespaces 開發容器配置 |

---

## 三、歷史儲存庫歸併說明

- [`oil-research`](https://github.com/gemcodex/oil-research)：石油研究頁面已整合至 [`stock-research-models`](https://github.com/gemcodex/stock-research-models)，舊網址 [`https://gemcodex.github.io/oil-research/`](https://gemcodex.github.io/oil-research/) 已設定自動跳轉至 [中海油 CNOOC Research v34](https://gemcodex.github.io/stock-research-models/oil/index.html)。
- [`codex-codespaces`](https://github.com/gemcodex/codex-codespaces)：已歸併至 [`codex-codespace`](https://github.com/gemcodex/codex-codespace) 並封存（Archived）。
