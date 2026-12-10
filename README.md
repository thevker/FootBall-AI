# ⚽ 專屬預測器 · 雙選特化版

> 🎯 **基於 Poisson 分佈的足球比分預測工具**
> 
> 專為「首選 + 次選」雙選策略與戰力分析打造

[![Live Demo](https://img.shields.io/badge/🌐_線上使用-thevker.github.io-3ddc97?style=for-the-badge)](https://thevker.github.io/FootBall-AI)
[![Version](https://img.shields.io/badge/版本-v1.0.3-4da3ff?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/授權-MIT-ffb347?style=for-the-badge)](#)
[![Made with](https://img.shields.io/badge/Made_with-HTML_·_CSS_·_JS-a78bfa?style=for-the-badge)](#)

---

## 🚀 立即使用

👉 工具網址：

[https://thevker.github.io/FootBall-AI](https://thevker.github.io/FootBall-AI)

無需安裝、無需註冊，打開瀏覽器即可使用。支援手機、平板、電腦。

---

## 📖 專案簡介

**專屬預測器 · 雙選特化版** 是一款基於 **Poisson 分佈** 的足球比分預測工具。

有別於傳統預測器只給出「單一最可能比分」，本工具專注於提供**精準的機率分佈與期望入球數**，幫助你制定「首選 + 次選」的雙選策略。

系統會直接列出機率最高的前兩名比分、各項賽果機率，以及主客隊的期望進球數，讓你完全基於數據進行判斷，不受任何人為設定的門檻限制。

---

## ✨ 功能特色

### 🎲 核心預測引擎
- 🧮 **Poisson 分佈比分矩陣**：主客隊各自進球數以 Poisson 分佈建模，展開成 16×16 的比分機率矩陣
- 🔧 **市場賠率校準**：可選填 1X2 賠率，系統用 `√(和賠 / 該隊賠率)` 校準 λ（期望入球），讓模型與市場對齊
- ⚖️ **固定和賠基準**：統一以「和局賠率」作為放大基準，並顯示各隊 λ 的放大／縮小倍數（x1.xx）
- 📈 **三項期望值顯示**：主隊期望入球、客隊期望入球、期望總入球（主 + 客）

### 🎯 進階分析
- ⚽ **雙選球隊入球數**：主客隊各自最可能的前兩個進球數
- 📉 **大細盤參考**：結合預期總入球數，輔助判斷大小球趨勢
- 🌟 **比分星級標記**：金★（≥20%）／銀★（≥15%）／銅★（≥10%）

### 🕸️ 戰力雷達圖
- 📡 **五維雷達**：進攻（ATK）、防守（DEF）、狀態（STA）、賠率（ODD）、排名（RNK）
- 🏅 **戰力評級**：整合五維得出總體戰力等級（S/A/B/C/D/E）
- 🎖️ **排名徽章**：第 1/2/3 名自動金/銀/銅發光
- 📊 **上盤/下盤標記**：依賠率自動標示主客隊是上盤還是下盤
- 💪 **球隊風格判定**：進攻型／防守型／平衡型

### 📸 一鍵截圖分享
- 📷 **三段式截圖**：分別保存「預測」、「分佈」、「戰力」三個區塊
- 🖼️ **PNG 高畫質輸出**：2 倍解析度
- 📱 **長按即存**：手機長按圖片即可存到相簿
- ⚡ **截圖友善**：截圖時自動停用動畫、展開表格、取消 sticky，避免裁切

### 🎛️ 兩種操作模式
- 🔬 **標準模式**：完整功能（場均得分/失球 + 狀態 + 排名 + 賠率）
- ⚡ **簡易模式**：只要輸入場均得分/失球，快速出結果（隱藏狀態與排名）

---

## 🖥️ 使用介面導覽

### 📝 第一步：輸入數據

| 欄位 | 說明 | 必填 |
|---|---|:---:|
| 🏠 主隊場均得分 | 主隊平均每場進球數 | ✅ |
| 🏠 主隊場均失球 | 主隊平均每場失球數 | ✅ |
| ✈️ 客隊場均得分 | 客隊平均每場進球數 | ✅ |
| ✈️ 客隊場均失球 | 客隊平均每場失球數 | ✅ |
| 📊 主隊狀態 (0–3) | 近期狀態評分（可留空） | ❌ |
| 📊 客隊狀態 (0–3) | 近期狀態評分（可留空） | ❌ |
| 🏅 主隊排名 | 聯賽排名（可留空） | ❌ |
| 🏅 客隊排名 | 聯賽排名（可留空） | ❌ |
| 💰 主勝賠率 | 市場主勝賠率（可留空） | ❌ |
| 💰 和局賠率 | 市場和局賠率（可留空） | ❌ |
| 💰 客勝賠率 | 市場客勝賠率（可留空） | ❌ |

> 💡 **貼心設計**：所有數字欄位都會自動正規化（例如輸入 `1` 賠率會變 `1.00`、輸入 `35` 會變 `0.35`），並即時攔截非法字元。

### 🎯 第二步：點擊「開始預測」

結果會分為三個可獨立截圖的區塊：

#### 📸 區塊一：預測摘要
- 🎲 首選 / 次選比分卡（含星級標記）
- ⚽ 雙選球隊入球數（主首選/主次選/總首選/總次選/客首選/客次選）
- 📊 期望入球（主隊期望入球 / 客隊期望入球 / 期望總入球）

#### 📸 區塊二：機率分佈
- 📊 1X2 最終賽果機率條（含預測標記）
- 📋 Top 10 比分機率表（含星級標記）

#### 📸 區塊三：戰力分析（需標準模式）
- 🕸️ 主客隊雙雷達圖（ATK/DEF/STA/ODD/RNK）
- 📈 五維進度條 + 評級
- 🎖️ 排名徽章（金/銀/銅發光）
- 💪 球隊風格（進攻型/防守型/平衡型）
- 🔥 狀態標籤（狀態極差～狀態極好）

---

## ⚙️ 演算法說明

### 🔢 核心公式

**1. 基礎 λ 計算**
```text
主隊基礎 λ = (主隊場均得分 + 客隊場均失球) / 2
客隊基礎 λ = (客隊場均得分 + 主隊場均失球) / 2
```

**2. 賠率校準（可選）**
```text
主隊 λ = 基礎 λ × √(和局賠率 / 主勝賠率)
客隊 λ = 基礎 λ × √(和局賠率 / 客勝賠率)
```
> 固定以「和局賠率」作為放大基準，並顯示各隊的放大倍數（x1.xx）。若賠率未填完整，自動退回純數據模式。

**3. Poisson 比分矩陣**
```text
P(主進 i 球) = e^(-λ主) × λ主^i / i!
P(客進 j 球) = e^(-λ客) × λ客^j / j!
P(比分 i-j) = P(主進 i) × P(客進 j)
```
矩陣展開至 **16×16**（0-0 到 15-15），再正規化。

**4. 期望入球**
```text
主隊期望入球 = Σ i × P(主進 i)
客隊期望入球 = Σ j × P(客進 j)
期望總入球   = 主隊期望入球 + 客隊期望入球
```

**5. 排序規則**
- 主要：按機率降序
- 次要：若機率相同，依 λ 判斷熱門方（主隊 λ ≥ 客隊 λ 視為主隊熱門），優先顯示熱門方勝出比分
- 保證首選、次選符合策略方向

---

## 📱 支援環境

| 平台 | 狀態 | 備註 |
|---|:---:|---|
| 🖥️ Chrome / Edge | ✅ | 完整支援 |
| 🦊 Firefox | ✅ | 完整支援 |
| 🧭 Safari (macOS) | ✅ | 完整支援 |
| 📱 iOS Safari | ✅ | 支援長按存圖 |
| 📱 Android Chrome | ✅ | 支援長按存圖 |
| 📱 微信內建瀏覽器 | ⚠️ | 截圖功能可能受限 |

> 📌 **建議**：使用手機原生瀏覽器開啟，截圖存檔體驗最佳。

---

## 🛠️ 技術棧

| 技術 | 用途 |
|---|---|
| 🧱 **HTML5** | 頁面結構 |
| 🎨 **CSS3** | 深色主題、動畫、響應式佈局 |
| ⚙️ **Vanilla JavaScript** | 預測引擎、即時計算、UI 渲染 |
| 📸 **html2canvas** | 客戶端截圖（CDN） |
| 🕸️ **SVG** | 動態雷達圖繪製 |

> 🎉 **零依賴、零建置**：單一 HTML 檔即可運行，無需 npm、無需打包工具。

---

## 📂 專案結構

```text
FootBall-AI/
└── index.html    # 🎯 完整單檔應用（HTML + CSS + JS）
```

> 整個應用壓縮在一個 HTML 檔中，便於部署與備份。

---

## 🎓 使用技巧

### 💡 提升準確度
1. **填寫更多數據**：狀態、排名、賠率越完整，模型越精準
2. **賠率校準很有用**：市場賠率濃縮了大量資訊，強烈建議填寫
3. **場均數據取近期**：用近 5-10 場的平均值比整季平均更能反映現況

### 💡 數據判讀建議
- **首選比分**：模型認為最有可能發生的結果。
- **次選比分**：作為保險牌，如果首選被打破，次選通常能補上。
- **期望入球**：直接反映了比賽的開放程度，數值越高代表越容易出現大比分。
- **雙選入球數**：若主/客隊的進球數高度集中在 1 和 2，可考慮投注該隊的進球數區間。

---

## ❓ 常見問題

<details>
<summary><b>🤔 Q1：賠率沒填會怎樣？</b></summary>

系統會使用「純數據模式」，僅依場均得分/失球計算 λ。若有部分賠率沒填（例如只填主勝），系統會忽略賠率，退回純數據模式。
</details>

<details>
<summary><b>🤔 Q2：為什麼只用「和局賠率」作放大基準？</b></summary>

和局賠率通常最能反映比賽的整體均衡程度，用它作基準可讓主客隊 λ 校準方向一致、避免極端偏移。若想改用固定值，可在程式碼中調整 `AMP_MODE` 常數。
</details>

<details>
<summary><b>🤔 Q3：截圖失敗怎麼辦？</b></summary>

- 確認網路可連到 `cdnjs.cloudflare.com`（html2canvas CDN）
- 換用 Chrome 或 Safari 試試
- 若是微信內建瀏覽器，建議「在瀏覽器開啟」後再截圖
</details>

<details>
<summary><b>🤔 Q4：這個工具的預測一定準嗎？</b></summary>

**絕對不是。** 足球比賽充滿變數（紅牌、傷病、天氣、裁判……），本工具只是基於歷史數據與 Poisson 分佈的**機率參考**，無法保證任何結果。請理性投注，量力而為。
</details>

---

## ⚠️ 免責聲明

> 🚨 **本工具僅供娛樂與學術研究使用。**
>
> 1. 所有預測結果**不構成任何投資或投注建議**
> 2. 足球比賽具有高度不確定性，任何預測都有可能失準
> 3. 使用者應**自行承擔**使用本工具產生的所有後果
> 4. 請遵守當地法律法規，**未成年人請勿參與任何形式的賭博**
> 5. 賭博有風險，**理性投注，量力而為，切勿沉迷**

作者不對任何因使用本工具造成的財務損失負責。

---

## 🤝 貢獻指南

歡迎提交 Issue 或 Pull Request！

### 🐛 回報 Bug
請在 Issue 中附上：
- 使用的裝置與瀏覽器版本
- 重現步驟
- 預期結果與實際結果
- 截圖（若有）

### 💡 建議新功能
歡迎提出想法，尤其是：
- 🎯 新的預測指標
- 🎨 UI/UX 優化
- 🌍 多語言支援
- 📊 更多統計圖表

---

## 📝 更新日誌

### 📌 v1.0.3 (目前版本)
- 🗑️ **完全移除評分系統**：刪除信心評分卡、集中度指數（倍數）、S/A/B/C/D/E 評級與投注方向建議
- 🎨 **UI 優化**：移除頂部的評分開關，結果頁面回歸純粹的機率與數據呈現
- 🌐 **網址更新**：預設網址變更為 `https://thevker.github.io/FootBall-AI`

### 📌 v1.0.2
- ⚙️ 測試連續集中度指數與均衡基準倍數

### 📌 v1.0.0 / v2.1
- 🏆 雙選特化版初版
- 📊 新增期望總入球顯示、雙選球隊入球數、雷達圖等功能

---

## 👨‍💻 作者

**thevker**

- 🐙 GitHub: [@thevker](https://github.com/thevker)
- 🌐 專案主頁: [FootBall-AI](https://github.com/thevker/FootBall-AI)
- 🎯 線上使用: [https://thevker.github.io/FootBall-AI](https://thevker.github.io/FootBall-AI)

---

## 📄 授權

本專案採用 **MIT License** 授權。

```text
MIT License

Copyright (c) 2024 thevker

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

<div align="center">

### ⚽ 祝你預測神準，理性投注！ 🎯

**[🚀 立即開始使用](https://thevker.github.io/FootBall-AI)**

⭐ 如果這個工具對你有幫助，歡迎給個 Star ⭐

</div>
