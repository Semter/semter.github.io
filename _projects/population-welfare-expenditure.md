---
layout: single
title: 人口結構與社會福利支出研究
heading: 人口結構與社會福利支出研究
subtitle: 傳播統計課堂專題｜JASP
description: 傳播統計課堂小組研究：以民國 100–110 年縣市與全國資料，用 t 檢定、單因子 ANOVA 與簡單線性迴歸檢視人口結構與社會福利支出指標的差異及線性關聯，並於 2026 年進行方法核對與彙總量重分析。
semester: 大二上；2026 年 10 月方法核對、12 月彙總量重分析
category: 統計課堂研究（小組作品）
status: 已完成；含方法核對與彙總量重分析
role: 報告統整；參與資料蒐集、整理、分析、結果解釋與撰寫
tools:
- JASP
summary: 以民國 100、105、110 年縣市資料與 100–110 年全國資料，檢視人口結構分組、直轄市別與社會福利支出指標的差異及線性關聯。
featured: true
order: 1
lang: zh-Hant
translation_url: /en/projects/population-welfare-expenditure/
published: true
permalink: /projects/population-welfare-expenditure/
author_profile: true
excerpt: 以民國 100、105、110 年縣市資料與 100–110 年全國資料，檢視人口結構分組、直轄市別與社會福利支出指標的差異及線性關聯。
---

## 核心結論

- **直轄市差異**：改用 Welch t 檢定並經 Holm 校正後，民國 105、110 年直轄市與非直轄市的差異達顯著（p = .016）；平均差未逐年增加，不支持差距逐年擴大。
- **人口比例分組**：18 個 Welch ANOVA 經 Holm 校正後，僅民國 110 年身心障礙人口分組仍達顯著（校正後 p = .041）。
- **全國迴歸**：三個全國簡單線性迴歸的關聯反映互補的年齡比例與共同時間趨勢，不是三個獨立效果，也不作因果解釋。
- **方法核對**：2026 年方法核對發現民國 110 年老年分組標籤輪轉錯置，相關跨年升降敘述已撤回。

## 研究動機與資料口徑

傳播統計課堂的三人小組專題，以民國 100、105、110 年縣市資料與民國 100–110 年全國資料，用 t 檢定、單因子 ANOVA 與簡單線性迴歸，檢視直轄市別、人口結構分組與社會福利支出指標的差異及線性關聯。個人負責報告統整，並參與資料蒐集、整理、分析、結果解釋與撰寫。

2026 年 10 月重新核對 t 檢定、ANOVA 與迴歸輸出，整理分組順序、組別標籤、效果量、多重比較與時間趨勢等問題；12 月以截圖保留的平均數、標準差與迴歸彙總量重算 Welch 檢定、Games–Howell 比較與多重比較校正。

應變數在原報告中標為「社福支出比例」與「Welfare rate」，但現有材料未載明分子、分母與單位，以下數值均以原指標尺度呈現。

## 核心分析與圖表

### 1. 直轄市與非直轄市

- **方法**：原分析使用 Student t 檢定；因兩組變異數比為 324、22、7.6，重分析改用 Welch t 檢定並做 Holm 校正。
- **發現**：原檢定三年 p 值為 .222、.088、.055，均未達 .05；Welch t 檢定經 Holm 校正後為 .054、.016、.016。平均差未逐年增加，結果屬探索性。

<figure>
  <img src="{{ '/images/projects/population-welfare-expenditure/fig1-ttest-mean-difference.svg' | relative_url }}" alt="長條圖：民國 100、105、110 年非直轄市減直轄市的社會福利支出指標平均差依序為 1.621、0.806、1.113，原 Student t 檢定 p 值依序為 .222、.088、.055；原指標單位待核對。" width="1280" height="1200" loading="lazy">
  <figcaption class="meta">圖 1｜原課堂 Student t 檢定的平均差與 p 值（彙總數值重繪）。</figcaption>
</figure>

### 2. 人口比例分組 ANOVA

- **方法**：六種人口比例各分四組，重分析以 Welch ANOVA 做整體檢定並經 Holm 校正。
- **發現**：校正後僅民國 110 年身心障礙人口分組仍達顯著（校正後 p = .041）。

<figure>
  <img src="{{ '/images/projects/population-welfare-expenditure/fig2-anova-significance-matrix.svg' | relative_url }}" alt="矩陣圖：六種人口比例分組的單因子 ANOVA 整體檢定，民國 100 年各項未達顯著；105 年身心障礙分組 p=.015、老年分組 p=.005；110 年身心障礙分組 p 小於 .001、老年分組 p=.022。" width="1280" height="1240" loading="lazy">
  <figcaption class="meta">圖 2｜原課堂 ANOVA 整體檢定結果（彙總數值重繪）。</figcaption>
</figure>

### 3. 全國簡單線性迴歸

- **方法**：以全國逐年資料，分別對三個年齡人口比例估計簡單線性迴歸。
- **發現**：0–14 歲、15–64 歲人口比例與指標呈負向關聯，65 歲以上呈正向關聯。三個年齡比例合計約 100%，三個模型不是三個獨立效果；資料無法區分人口組成關聯與共同時間趨勢。

<figure>
  <img src="{{ '/images/projects/population-welfare-expenditure/fig3-regression-r2-direction.svg' | relative_url }}" alt="長條圖：全國民國 100 至 110 年三個分開估計的簡單線性迴歸，0–14 歲與 15–64 歲人口比例斜率為負向、R² 依序為 .727 與 .947，65 歲以上斜率為正向、R² 為 .904，三者 p 均小於 .001。" width="1280" height="1120" loading="lazy">
  <figcaption class="meta">圖 3｜原課堂迴歸結果（彙總數值重繪）。</figcaption>
</figure>

### 4. 資料核對

- 民國 110 年老年分組整理表標籤輪轉錯置，相關跨年升降敘述撤回。
- 民國 105、110 年縣市資料各少 1 個直轄市，缺漏身分未記錄。

## 推論邊界與限制

- 學術課堂小組作品，非政策研究委託案；結果為探索性組間差異與線性關聯，不構成政策效果證據。
- 逐縣市原始值、分組歸屬與全國逐年序列未保留，無法檢查常態性、離群值或自相關；指標公式與單位尚未核對完成。
- 重分析以三位小數彙總量重算，數值為近似值。

後續以主計總處 2011–2021 年公開資料進行的獨立可重現 R 延伸分析，見[人口結構與社會福利支出研究｜可重現 R 延伸版]({{ '/projects/population-welfare-r-extension/' | relative_url }})。
