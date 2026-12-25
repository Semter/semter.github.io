---
layout: single
title: 人口結構與社會福利支出研究｜可重現 R 延伸版
heading: 人口結構與社會福利支出研究｜可重現 R 延伸版
subtitle: 以主計總處 2011–2021 年公開資料重建的獨立 R 分析
description: 以行政院主計總處 2011–2021 年 22 縣市公開資料，用 R 獨立重建並延伸一項課堂研究，重點在資料口徑、模型診斷與推論邊界。
category: 獨立可重現 R 延伸分析
status: 已完成
tools:
- R
summary: 以主計總處 2011–2021 年 22 縣市公開資料，用 R 獨立重建並延伸課堂研究，檢查資料口徑、高槓桿縣市與全國序列的共同時間趨勢。
badges:
- R
- 可重現分析
- 已完成
repo_url: https://github.com/Semter/taiwan-welfare-r-analysis
featured: true
order: 0
lang: zh-Hant
translation_url: /en/projects/population-welfare-r-extension/
published: true
permalink: /projects/population-welfare-r-extension/
author_profile: true
excerpt: 以主計總處 2011–2021 年 22 縣市公開資料，用 R 獨立重建並延伸課堂研究，檢查資料口徑、高槓桿縣市與全國序列的共同時間趨勢。
---

## 研究動機與資料口徑

原課堂報告沒有載明「社福支出比例」的定義。本專案改用行政院主計總處「縣市重要統計指標查詢系統」2011–2021 年的公開資料，以 R 獨立重建並延伸這項研究，重點是先把資料口徑講清楚，再檢查模型診斷與推論邊界。資料涵蓋 10 項指標 × 11 年 × 23 個地區（全國總計＋22 縣市），共 2,530 筆，缺漏 0 筆、重複鍵 0 筆。兩個應變數是：

- **Y1289**：歲出政事別結構比－社會福利支出（%），看社福支出占歲出的比重。
- **Y843**：平均每人政府社會福利支出淨額（元/人），**名目金額，未經 CPI 平減**。

這是以主計總處官方公開資料進行的**獨立可重現 R 延伸分析**，**不是**原三人小組 JASP 課堂報告的重現，也不宣稱數值與原課堂結果一致。原課堂研究見[人口結構與社會福利支出研究]({{ '/projects/population-welfare-expenditure/' | relative_url }})；完整程式碼與報告見 [GitHub](https://github.com/Semter/taiwan-welfare-r-analysis)。

## 四項核心分析與診斷發現

### 1. 直轄市 vs. 非直轄市比較（2011、2016、2021）

**問題：** 直轄市與非直轄市的社福支出指標是否不同？這個差距在 11 年間是否維持？

**方法與診斷：** 對 2011、2016、2021 年分別做 Welch t 檢定，附 95% 信賴區間，並跨年做 Holm 校正。直轄市依史實定義：2011–2014 年為 5 個，2015 年桃園升格後為 6 個；另以「2011 年桃園視為直轄市」作敏感度對照。

**發現：** 2011 年直轄市的 Y1289 平均比非直轄市高 **9.43 個百分點**（95% CI [6.13, 12.72]，Holm p < .001）。到 2016 與 2021 年，差距縮小為 +2.01 與 +2.49 個百分點，Holm 校正後皆為 p = .107，未達 .05。Y843 三年的組間差距 95% 信賴區間都包含 0（p = .185、.778、.418）。

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig01_county_distribution_outliers.png' | relative_url }}" alt="盒鬚圖：2011、2016、2021 年直轄市與非直轄市的 Y1289 社福支出占歲出結構比與 Y843 平均每人社福支出淨額分布；2011 年直轄市的 Y1289 明顯較高，連江縣在 Y843 為高值離群點，2011 年桃園市標示於非直轄市組。" width="3300" height="2160" loading="lazy">
  <figcaption class="meta">圖 1｜縣市社會福利支出指標的分布：直轄市與非直轄市（2011、2016、2021）。Y843 為名目金額，未經 CPI 平減。</figcaption>
</figure>

### 2. 22 縣市橫斷面迴歸與高槓桿縣市診斷（n = 22）

**問題：** 各縣市的人口結構，能不能解釋社福支出的縣市差異？

**方法與診斷：** 以 22 縣市做橫斷面多元迴歸，年齡組成以 15–64 歲為參照組並檢查 VIF；標準誤採 HC3 穩健標準誤。接著檢查槓桿值與 Cook's distance，並做排除影響點、排除離島的敏感度分析。

**發現：** 2021 年 Y843 的主模型乍看解釋力不低，調整 R² = 0.623。但診斷顯示連江縣的槓桿值極高：hᵢᵢ = 0.870（2011）、0.827（2016）、0.855（2021），即 0.83–0.87。排除臺北市與連江縣後，2021 年 Y843 的調整 R² 由 **0.623 降至 0.085**。樣本只有 22 個縣市時，橫斷面迴歸的結果可能被少數極端縣市主導。

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig02_eleven_year_trends.png' | relative_url }}" alt="折線圖：2011–2021 年 22 縣市與全國的 Y1289 社福支出占歲出結構比、Y843 平均每人社福支出淨額與 65 歲以上人口比率走勢，並標示直轄市平均、非直轄市平均與縣市平均；65 歲以上人口比率各縣市皆上升。" width="3600" height="1680" loading="lazy">
  <figcaption class="meta">圖 2｜22 縣市與全國的 11 年軌跡（2011–2021）。全國總計為官方彙總值，不等於縣市平均。</figcaption>
</figure>

### 3. 22 縣市 × 11 年追蹤資料（雙向固定效果）

**問題：** 同時控制縣市本身不隨時間改變的差異，以及每年全國共同的波動之後，人口結構與社福支出還有沒有關聯？

**方法與診斷：** 以 22 縣市 × 11 年的追蹤資料估計雙向固定效果模型，標準誤為縣市群聚穩健標準誤（Arellano HC1）。群聚只有 22 個，因此 p 值與 95% 信賴區間都以 t(G − 1)、即 t(21) 計算。直轄市身分在研究期間只因桃園 2015 年升格而變動，所以不納入這個模型。

```r
vc_cl <- plm::vcovHC(fe, type = "HC1", cluster = "group")
G <- length(unique(panel$place)); dfree <- G - 1   # 小群聚數：p 值與 95% CI 都以 t(G − 1) 為準
```

**發現：** 只有 Y1289 對 65 歲以上人口比率呈顯著負相關：係數 −1.57（−1.566），縣市群聚 SE 0.544，t(21)，p = .009，95% CI [−2.70, −0.43]。Y843 主模型的各係數在縣市群聚標準誤下都未達 .05。

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig05_model_sensitivity_forest.png' | relative_url }}" alt="森林圖：Y1289 與 Y843 的人口結構變數係數與 95% 信賴區間，比較 2021 年橫斷面 OLS（HC3）、排除影響點、排除離島三縣與 2011–2021 雙向固定效果（縣市群聚 SE，t(21)）；僅 Y1289 雙向固定效果的 65 歲以上比率係數為實心點（p &lt; .05）。" width="3600" height="2100" loading="lazy">
  <figcaption class="meta">圖 5｜人口結構變數係數的模型與敏感度比較（95% 信賴區間）。僅 Y1289 雙向固定效果的 65 歲以上比率係數達到 p &lt; .05。</figcaption>
</figure>

### 4. 全國 11 年序列「假迴歸」檢核

**問題：** 全國總計 11 年的序列若直接跑迴歸，看起來顯著的關聯是真的，還是共同時間走勢造成的？

**方法與診斷：** 先檢查水準值 OLS 的殘差（DW、Breusch–Godfrey、ACF），再比較加入線性趨勢、一階差分，以及一階差分＋線性時間趨勢三種設定。

```r
m_d <- lm(dy ~ dx, data = dfd)
## (e) 一階差分 + 線性時間趨勢：差分後若仍有共同的線性時間趨勢（水準值的二次曲率），加入 t 後斜率應明顯改變
m_e <- lm(dy ~ dx + t, data = dfd)
```

**發現：** 水準值迴歸的殘差有強烈正自相關：DW = 0.41–0.50，殘差 ACF(1) ≈ 0.58–0.60。加入線性趨勢或一階差分後看似顯著的結果，在差分模型再控制線性時間趨勢後全部消失：6 組設定的 p = .585–.963，全部未達 .05。原本看似的關聯，來自共同的非線性時間走勢。

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig04_national_ts_spurious_check.png' | relative_url }}" alt="全國總計 11 年序列檢核：水準值中 65 歲以上人口比率單調上升，兩個社福指標呈先降後升的 U 形；一階差分後序列仍隨時間上升；應變數為 65 歲以上比率的簡單 OLS 殘差一階自相關接近 0.6，Y1289 的 DW = 0.48（p &lt; .001）、Y843 的 DW = 0.43（p &lt; .001）。" width="3300" height="2460" loading="lazy">
  <figcaption class="meta">圖 4｜全國總計 11 年序列：共同趨勢與殘差自我相關（n = 11）。</figcaption>
</figure>

## 推論邊界與研究限制

所有結果都是探索性的縣市層級（生態）關聯，不能推論至個人層級，也不能解讀為因果或政策效果；本專案不是原課堂 JASP 專題的重現。Y843 為未經 CPI 平減的名目金額。橫斷面樣本只有 22 個縣市，結果受少數高槓桿縣市影響；追蹤資料只有 22 個群聚且無法排除橫斷面相依；全國序列只有 11 年，差分後剩 10 年。

<p><a href="https://github.com/Semter/taiwan-welfare-r-analysis">GitHub 完整可重現程式碼與報告</a> · <a href="{{ '/projects/population-welfare-expenditure/' | relative_url }}">原課堂研究：人口結構與社會福利支出研究</a></p>
