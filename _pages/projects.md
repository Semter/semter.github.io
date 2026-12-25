---
layout: archive
title: 專案
heading: 專案
subtitle: 數據與統計分析為主軸，另收錄市場研究與品牌公關企劃
description: 呂思辰的課程與競賽專案列表，依數據與統計分析、市場與受眾研究、品牌與公關企劃三類整理。
excerpt: 呂思辰的課程與競賽專案列表，依數據與統計分析、市場與受眾研究、品牌與公關企劃三類整理。
permalink: /projects/
lang: zh-Hant
translation_url: /en/projects/
author_profile: true
---

## 數據與統計分析

<ul class="project-list">
  {% assign data_slugs = "population-welfare-r-extension|population-welfare-expenditure" | split: "|" %}
  {% for slug in data_slugs %}
  {% assign project = site.projects | where: "slug", slug | first %}
  {% if project %}
  <li class="project-card project-card--plain project-card--featured">
    <div class="project-card__body">
      <h3 class="project-card__title"><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h3>
      {% if project.summary %}<p class="project-card__summary">{{ project.summary }}</p>{% endif %}
      {% if project.badges %}
      <p class="project-card__meta">{% for badge in project.badges %}<span class="project-pill">{{ badge }}</span>{% endfor %}</p>
      {% else %}
      <p class="project-card__meta">
        {% if project.category %}<span>{{ project.category }}</span>{% endif %}
        {% if project.role %}<span>負責範圍：{{ project.role }}</span>{% endif %}
        {% if project.status %}<span>狀態：{{ project.status }}</span>{% endif %}
      </p>
      {% endif %}
      {% if project.repo_url %}<p class="project-card__links"><a href="{{ project.repo_url }}">GitHub 完整可重現程式碼與報告</a></p>{% endif %}
    </div>
  </li>
  {% endif %}
  {% endfor %}
</ul>

## 市場與受眾研究

<ul class="project-compact-grid">
  <li class="project-compact-card">
    <h3 class="project-compact-card__title"><a href="{{ '/projects/cafein-peso-analysis/' | relative_url }}">CAFE!N 品牌認知與數位行銷企劃</a></h3>
    <p class="project-card__meta"><span class="project-pill">提案企劃（未實際執行）</span></p>
    <p class="project-compact-card__summary">從訪談洞察界定品牌認知斷層，設計串連測驗、歌曲共創與快閃活動的消費者旅程。</p>
  </li>
  <li class="project-compact-card">
    <h3 class="project-compact-card__title"><a href="{{ '/projects/wildone-social-listening/' | relative_url }}">野灣野生動物保育協會輿情分析</a></h3>
    <p class="project-card__meta"><span class="project-pill">競賽小組分析</span></p>
    <p class="project-compact-card__summary">以 OpView 比較新聞與社群平台的聲量分布與變化趨勢；個人僅負責媒體渠道分析一小部分。</p>
  </li>
  <li class="project-compact-card">
    <h3 class="project-compact-card__title"><a href="{{ '/projects/pet-equipment-rental-research/' | relative_url }}">消費者行為研究：寵物高單價器材租賃服務</a></h3>
    <p class="project-card__meta"><span class="project-pill">課程研究提案（未實際執行）</span></p>
    <p class="project-compact-card__summary">以寵兒經濟市場為研究範圍，用網路資料與深度訪談探討高單價寵物器材的閒置風險，提出租賃與租轉買服務構想。</p>
  </li>
</ul>

## 品牌與公關企劃

<ul class="project-compact-grid">
  <li class="project-compact-card">
    <h3 class="project-compact-card__title"><a href="{{ '/projects/tiger-beer-advertising/' | relative_url }}">虎牌啤酒廣告企劃</a></h3>
    <p class="project-card__meta"><span class="project-pill">提案企劃（未實際執行）</span></p>
    <p class="project-compact-card__summary">從品牌需求、市場調研與 TA 定調出發，提出核心訊息與兩波導流設計。</p>
  </li>
  <li class="project-compact-card">
    <h3 class="project-compact-card__title"><a href="{{ '/projects/miaoli-international-marketing/' | relative_url }}">苗栗國際整合行銷傳播企劃</a></h3>
    <p class="project-card__meta"><span class="project-pill">提案企劃（未實際執行）</span></p>
    <p class="project-compact-card__summary">針對韓國 Z 世代，以「8 Hours in Miaoli」規劃結合 KOL 與 KOC 內容的國際行銷策略。</p>
  </li>
  <li class="project-compact-card">
    <h3 class="project-compact-card__title"><a href="{{ '/projects/good-neighbor-pharmacy-pr/' | relative_url }}">好鄰居藥業聯盟公關企劃</a></h3>
    <p class="project-card__meta"><span class="project-pill">提案企劃（未實際執行）</span></p>
    <p class="project-compact-card__summary">以深訪、OpView 與 EICP 進行受眾研究，以「長照的第一步，從藥局開始」設計溝通波段。</p>
  </li>
  <li class="project-compact-card">
    <h3 class="project-compact-card__title"><a href="{{ '/projects/gogoro-luna-pr/' | relative_url }}">Gogoro Luna 公關企劃</a></h3>
    <p class="project-card__meta"><span class="project-pill">提案企劃（未實際執行）</span></p>
    <p class="project-compact-card__summary">以深度訪談定義騎乘認知落差，提出主訊息與 Message House，並規劃兩波傳播策略。</p>
  </li>
</ul>

<p class="meta project-list-note">點選標題可查看各專案的脈絡、關鍵內容與專案界線；未實際執行的企劃均標示為提案或研究提案。</p>

## 近期研究與開發方向

<p class="meta">2027 年統計研究所入學考試後，預計進行的應用統計與資料工作涵蓋迴歸分析、SQL 資料管線與多變量／統計學習。</p>
