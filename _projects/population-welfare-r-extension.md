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

## 研究概述與界線

本專案以行政院主計總處 2011–2021 年 22 縣市公開資料，用 R 獨立重建並延伸一項課堂研究，重點在資料口徑、模型診斷與推論邊界。原課堂的「社福支出比例」定義未載明，因此本專案改用兩個定義明確的官方指標：Y1289 社福支出占歲出結構比，以及 Y843 平均每人社福支出淨額（名目金額，未經 CPI 平減）。2011 年直轄市的 Y1289 平均比非直轄市高約 9.4 個百分點，2016 與 2021 年差距縮小且經 Holm 校正後未達 .05；Y843 三年的組間差距 95% 信賴區間都包含 0。n = 22 的橫斷面迴歸顯示，連江縣槓桿值高達 0.83–0.87，排除臺北市與連江縣後，2021 年 Y843 的調整 R² 由 0.62 降至 0.08。全國 11 年序列的水準值迴歸殘差有強烈正自相關；加入線性趨勢或一階差分後看似顯著的結果，在差分模型再控制線性時間趨勢後全部消失（6 組 p = .585–.963），反映共同的非線性時間走勢。

這是以主計總處官方公開資料進行的**獨立可重現 R 延伸分析**，**不是**原三人小組 JASP 課堂報告的重現，也不宣稱數值與原課堂結果一致。原課堂研究見[人口結構與社會福利支出研究]({{ '/projects/population-welfare-expenditure/' | relative_url }})。

<p><a href="https://github.com/Semter/taiwan-welfare-r-analysis">GitHub 完整可重現程式碼與報告</a></p>

## 資料來源與清洗流程

| 項目 | 內容 |
|---|---|
| 來源 | 行政院主計總處「縣市重要統計指標查詢系統」（改制後縣市別），2011–2021 |
| 範圍 | 10 項指標 × 11 年 × 23 個地區（總計＋22 縣市）＝ 2,530 筆；缺漏 0 筆、重複鍵 0 筆 |
| 原始檔 | 查詢結果原始 HTML，SHA-256 `73083c13…01e4a`，清洗前後相同 |
| Y1289 | 歲出政事別結構比－社會福利支出（%） |
| Y843 | 平均每人政府社會福利支出淨額（元/人），**名目金額，未經 CPI 平減** |

主要清洗步驟：

- 直接解析原始 HTML 中的完整資料表 `table#dataTable`，不以未核對的解析檔作為資料來源；該檔只用於交叉核對，2,530 筆鍵值完全一致。
- 縣市名稱標準化（開頭「台」轉為「臺」）；原始 HTML 全部使用「臺」，實際改寫 0 筆。
- 直轄市依史實定義：2011–2014 年 5 個，2015 年桃園升格後為 6 個；另以「2011 年桃園視為直轄市」作敏感度對照。
- 核對三段年齡比例加總、女性人口比率，以及全國總計與 22 縣市加總。

```r
doc <- xml2::read_html(RAW_HTML, encoding = "UTF-8")
tbl <- rvest::html_element(doc, "table#dataTable")   # 頁面中隱藏的完整資料表（warehouse）
```

```r
muni_flag <- function(place, year) place %in% MUNI5 | (place == "桃園市" & year >= 2015L)
```

## 統計方法與關鍵 R 程式碼

| 分析 | 方法 |
|---|---|
| 直轄市 vs 非直轄市（2011、2016、2021） | Welch t 檢定，附 95% 信賴區間與效果量；跨年 Holm 校正；2011 年桃園敏感度 |
| 人口比例四分位分組 | Welch ANOVA + Games–Howell；同一應變數 15 個 ANOVA 的 Holm/BH 校正 |
| 縣市橫斷面多元迴歸（n = 22） | 以 15–64 歲為年齡組成參照組並檢查 VIF；HC3 穩健標準誤；槓桿值、Cook's distance；排除影響點與排除離島的敏感度 |
| 追蹤資料（22 縣市 × 11 年） | 雙向固定效果 + 縣市群聚穩健標準誤（Arellano HC1），p 值與 95% CI 以 t(G−1) 計算；不納入直轄市變數 |
| 全國 11 年序列 | 水準值 OLS 的 DW、Breusch–Godfrey、ACF；比較加入線性趨勢、一階差分、一階差分＋線性時間趨勢 |

雙向固定效果的縣市群聚標準誤，以及全國序列的「一階差分＋線性時間趨勢」設定：

```r
vc_cl <- plm::vcovHC(fe, type = "HC1", cluster = "group")
G <- length(unique(panel$place)); dfree <- G - 1   # 小群聚數：p 值與 95% CI 都以 t(G − 1) 為準
```

```r
m_d <- lm(dy ~ dx, data = dfd)
## (e) 一階差分 + 線性時間趨勢：差分後若仍有共同的線性時間趨勢（水準值的二次曲率），加入 t 後斜率應明顯改變
m_e <- lm(dy ~ dx + t, data = dfd)
```

## 主要結果與診斷

| 分析 | 結果 |
|---|---|
| Y1289 直轄市 − 非直轄市，2011 | 平均差 +9.43 個百分點（約 9.4），95% CI [6.13, 12.72]，p < .001，Holm p < .001 |
| Y1289 直轄市 − 非直轄市，2016、2021 | +2.01、+2.49 個百分點；Holm 校正後皆為 .107，未達 .05 |
| Y843 直轄市 − 非直轄市，2011、2016、2021 | p = .185、.778、.418；三年差距的 95% CI 都包含 0 |
| 橫斷面迴歸槓桿值 | 連江縣 hᵢᵢ = 0.870（2011）、0.827（2016）、0.855（2021），即 0.83–0.87 |
| Y843 2021 橫斷面迴歸 | 主模型調整 R² = 0.623；排除臺北市與連江縣後降至 0.085（0.62 → 0.08） |
| 雙向固定效果，Y1289 | 65 歲以上比率係數 −1.57（−1.566），縣市群聚 SE 0.544，t(21)，p = .009，95% CI [−2.70, −0.43] |
| 雙向固定效果，Y843 | 主模型各係數在縣市群聚 SE 下均未達 .05 |
| 全國水準值 OLS | DW = 0.41–0.50，殘差 ACF(1) ≈ 0.58–0.60，強烈正自相關 |
| 全國一階差分＋線性時間趨勢 | 6 組設定 p = .585–.963，全部未達 .05 |

## 精選圖表

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig01_county_distribution_outliers.png' | relative_url }}" alt="盒鬚圖：2011、2016、2021 年直轄市與非直轄市的 Y1289 社福支出占歲出結構比與 Y843 平均每人社福支出淨額分布；2011 年直轄市的 Y1289 明顯較高，連江縣在 Y843 為高值離群點，2011 年桃園市標示於非直轄市組。" width="3300" height="2160" loading="lazy">
  <figcaption class="meta">圖 1｜縣市社會福利支出指標的分布：直轄市與非直轄市（2011、2016、2021）。Y843 為名目金額，未經 CPI 平減。</figcaption>
</figure>

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig02_eleven_year_trends.png' | relative_url }}" alt="折線圖：2011–2021 年 22 縣市與全國的 Y1289 社福支出占歲出結構比、Y843 平均每人社福支出淨額與 65 歲以上人口比率走勢，並標示直轄市平均、非直轄市平均與縣市平均；65 歲以上人口比率各縣市皆上升。" width="3600" height="1680" loading="lazy">
  <figcaption class="meta">圖 2｜22 縣市與全國的 11 年軌跡（2011–2021）。全國總計為官方彙總值，不等於縣市平均。</figcaption>
</figure>

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig04_national_ts_spurious_check.png' | relative_url }}" alt="全國總計 11 年序列檢核：水準值中 65 歲以上人口比率單調上升，兩個社福指標呈先降後升的 U 形；一階差分後序列仍隨時間上升；應變數為 65 歲以上比率的簡單 OLS 殘差一階自相關接近 0.6，Y1289 的 DW = 0.48（p &lt; .001）、Y843 的 DW = 0.43（p &lt; .001）。" width="3300" height="2460" loading="lazy">
  <figcaption class="meta">圖 4｜全國總計 11 年序列：共同趨勢與殘差自我相關（n = 11）。</figcaption>
</figure>

<figure>
  <img src="{{ '/images/projects/population-welfare-r-extension/fig05_model_sensitivity_forest.png' | relative_url }}" alt="森林圖：Y1289 與 Y843 的人口結構變數係數與 95% 信賴區間，比較 2021 年橫斷面 OLS（HC3）、排除影響點、排除離島三縣與 2011–2021 雙向固定效果（縣市群聚 SE，t(21)）；僅 Y1289 雙向固定效果的 65 歲以上比率係數為實心點（p &lt; .05）。" width="3600" height="2100" loading="lazy">
  <figcaption class="meta">圖 5｜人口結構變數係數的模型與敏感度比較（95% 信賴區間）。</figcaption>
</figure>

## 方法限制

所有結果都是探索性的縣市層級（生態）關聯，不能推論至個人層級，也不能解讀為因果或政策效果；本專案不是原課堂 JASP 專題的重現。Y843 為未經 CPI 平減的名目金額。橫斷面樣本只有 22 個縣市，結果受少數高槓桿縣市影響；追蹤資料只有 22 個群聚且無法排除橫斷面相依，直轄市身分在研究期間只由桃園 2015 年一個升格事件變動，因此不納入雙向固定效果推論；全國序列只有 11 年，差分後剩 10 年。

<p><a href="https://github.com/Semter/taiwan-welfare-r-analysis">GitHub 完整可重現程式碼與報告</a> · <a href="{{ '/projects/population-welfare-expenditure/' | relative_url }}">原課堂研究：人口結構與社會福利支出研究</a></p>
