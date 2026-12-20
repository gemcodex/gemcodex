# gemcodex · 股票研究模型與投資監察總入口

集中管理港股／環球資源股估值模型、港交所主板回購監察與雲端開發環境。

---

## 一、線上互動看板（GitHub Pages 即開即用）

| 專案 | 線上看板 | 程式碼庫 | 說明 |
| --- | --- | --- | --- |
| **股票研究模型總控台** | [開啟總控台](https://gemcodex.github.io/stock-research-models/) | [`stock-research-models`](https://github.com/gemcodex/stock-research-models) | 全板塊 44 隻覆蓋股票即時股價、A+H 實算市值矩陣、分板塊估值模型與 Excel 底稿 |
| **全球股市 27 大核心指數即時估值總控台** | [開啟總控台](https://gemcodex.github.io/global-market-valuation/) | [`global-market-valuation`](https://github.com/gemcodex/global-market-valuation) | 全球 5 大板塊 × 27 大核心指數即時 Forward P/E、10 年歷史分位、股權風險溢價 ERP 與均值回歸試算 |
| **港股回購監察 App & PWA** | [開啟 PWA](https://gemcodex.github.io/hkex-buyback-monitor/) | [`hkex-buyback-monitor`](https://github.com/gemcodex/hkex-buyback-monitor) | 港交所主板每日回購監察、即時市值佔比分析與 3 分頁中文 Excel 匯出（含 AutoFilter 篩選排序） |
| **港股回購監察 Excel 線上版** | [開啟線上版](https://gemcodex.github.io/hkex-buyback-excel/) | [`hkex-buyback-excel`](https://github.com/gemcodex/hkex-buyback-excel) | 港交所主板 6 分頁繁體中文回購報表線上版 |
| **港股六大解禁半新股深度監控系統** | [開啟戰情室](https://gemcodex.github.io/hkex-unlock-monitor/) | [`hkex-unlock-monitor`](https://github.com/gemcodex/hkex-unlock-monitor) | 2026-12-30 至 2027-01-08 六大解禁股沽空池（IBKR／PB／認沽輪）、CCASS、觸發引擎、Pre-IPO 成本階梯與 4 分頁活公式 Excel |

### 股票研究分板塊直達入口（`stock-research-models`）

- **石油與天然氣**：[中海油 Research v34 (`00883.HK`)](https://gemcodex.github.io/stock-research-models/oil/index.html) · [六大油企盈利預測引擎](https://gemcodex.github.io/stock-research-models/oil/earnings-lab.html) · [中石油敏感度 (`00857.HK`)](https://gemcodex.github.io/stock-research-models/oil/petrochina/index.html) · [Brent $85 估值](https://gemcodex.github.io/stock-research-models/oil/brent85.html) · [OXY 頁岩油研究](https://gemcodex.github.io/stock-research-models/oil/oxy-2025.html)
- **黃金與礦業**：[全球 16 金礦全 LOM DCF](https://gemcodex.github.io/stock-research-models/gold/global-gold-simple-dcf.html) · [香港 12 家金礦股深度分析 v3](https://gemcodex.github.io/stock-research-models/gold/hk-12-gold-miners-v3.html) · [金礦股研究室 v2 (`02259.HK`)](https://gemcodex.github.io/stock-research-models/gold/index.html) · [紫金礦業 (`02899.HK`)](https://gemcodex.github.io/stock-research-models/mining/zijin-2899.html)
- **煤炭**：[香港煤炭股 IFRS 18 季互動模型 (`01088` · `01171` · `01898`)](https://gemcodex.github.io/stock-research-models/coal/index.html)
- **集運與油運**：[中遠海控 (`01919.HK`) 與集運同業](https://gemcodex.github.io/stock-research-models/shipping/index.html) · [中遠海能 (`01138.HK`) VLCC 回測](https://gemcodex.github.io/stock-research-models/shipping/cosco-energy-1138.html)
- **半導體與記憶體**：[三星電子 & SK 海力士 2027 HBM 情景估值](https://gemcodex.github.io/stock-research-models/value/semiconductor.html)
- **港股高息與嚴格淨現金**：[全港股護城河收息組合模型](https://gemcodex.github.io/stock-research-models/value/moat-dividend.html) · [港股破淨現金收息組合模型](https://gemcodex.github.io/stock-research-models/value/net-cash-dividend.html) · [嚴格淨現金與 PB<1 價值池](https://gemcodex.github.io/stock-research-models/value/net-cash-pb.html) · [高息核心三股 (`00941` · `00883` · `00288`)](https://gemcodex.github.io/stock-research-models/value/hsi-core-three.html) · [恆指高息折讓](https://gemcodex.github.io/stock-research-models/value/hsi-high-dividend.html) · [萬洲國際 (`00288.HK`)](https://gemcodex.github.io/stock-research-models/value/wh-group-0288.html)

---

## 二、開發環境

| 專案 | 儲存庫 / 入口 | 說明 |
| --- | --- | --- |
| **Codex 雲端開發環境** | [`codex-codespace`](https://github.com/gemcodex/codex-codespace) · [一鍵建立 Codespace](https://codespaces.new/gemcodex/codex-codespace) | 預載 Node.js 22 與最新版 Codex CLI 的 GitHub Codespaces 開發容器配置 |
