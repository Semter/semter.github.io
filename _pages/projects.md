---
layout: archive
title: 專案
heading: 專案
subtitle: 技術專案與傳播行銷分析專案
description: 呂思辰的課程與競賽專案列表，涵蓋統計研究、消費者研究、廣告企劃、公關企劃與社群輿情分析。
excerpt: 呂思辰的課程與競賽專案列表，涵蓋統計研究、消費者研究、廣告企劃、公關企劃與社群輿情分析。
permalink: /projects/
lang: zh-Hant
translation_url: /en/projects/
author_profile: true
---

## 近期研究與開發方向

2027 年統計研究所入學考試後，預計進行的應用統計與資料工作涵蓋迴歸分析、SQL 資料管線與多變量／統計學習。

## 傳播與行銷分析專案

課程與競賽專案列表。「人口結構與社會福利支出研究｜可重現 R 延伸版」與「人口結構與社會福利支出研究」已公開專案頁，列出關鍵成果、方法與限制；其餘專案目前以摘要列出，並標示個人負責範圍，以及企劃是否實際執行或採用。

{% assign listed_projects = site.projects | sort: "order" %}
{% if listed_projects.size > 0 %}
<ul class="project-list">
  {% for project in listed_projects %}
  <li class="project-card project-card--plain{% if project.featured %} project-card--featured{% endif %}">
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
  {% endfor %}
</ul>
{% endif %}

<h3>其他課程與競賽專案（摘要）</h3>

<ul class="project-list">
  <li class="project-card project-card--plain">
    <div class="project-card__body">
      <h4 class="project-card__title">虎牌啤酒廣告企劃</h4>
      <p class="project-card__summary">與小組完整協作完成一份品牌廣告企劃：從品牌需求聽取、受眾調查設計與 13 位 18–22 歲學生深訪，結合 EICP 資料建立人物側寫與受眾洞察，進一步發展核心訊息與兩波段行銷策略。</p>
      <p class="project-card__meta"><span>廣告策略與企劃課程小組提案企劃（未實際執行）</span><span>負責範圍：消費者調查整理、人物側寫建構</span></p>
    </div>
  </li>
  <li class="project-card project-card--plain">
    <div class="project-card__body">
      <h4 class="project-card__title">好鄰居藥業聯盟公關企劃</h4>
      <p class="project-card__summary">與小組完整協作完成一份公關企劃：從廠商提案需求與主題界定出發，以家庭照護者與藥師深度訪談、OpView 輿情整理及 EICP 媒體習慣資料進行受眾研究，規劃藥局作為長照資訊入口的溝通策略，並以「長照的第一步，從藥局開始」為核心主張，規劃認知、信任與實際詢問三個溝通波段。</p>
      <p class="project-card__meta"><span>校園公關競賽小組提案企劃（未實際執行）</span><span>負責範圍：EICP 資料整理；參與受眾研究與公關策略發想</span></p>
    </div>
  </li>
  <li class="project-card project-card--plain">
    <div class="project-card__body">
      <h4 class="project-card__title">野灣野生動物保育協會輿情分析</h4>
      <p class="project-card__summary">小組專案整體比較新聞與社群平台的聲量分布、文章占比與變化趨勢。</p>
      <p class="project-card__meta"><span>社群大數據分析競賽（競賽小組分析）</span><span>負責範圍：僅媒體渠道分析一小部分</span></p>
    </div>
  </li>
  <li class="project-card project-card--plain">
    <div class="project-card__body">
      <h4 class="project-card__title">CAFE!N My Rhythm 品牌認知與數位行銷企劃</h4>
      <p class="project-card__summary">與小組完整協作完成一份品牌認知與數位行銷企劃：從訪談洞察界定消費者認得標誌卻說不出產品特色的認知斷層，設定目標族群，設計串連人格測驗、品牌歌曲共創與快閃活動的消費者旅程，並以廣告漏斗假設推估參與量與認知量測方式。</p>
      <p class="project-card__meta"><span>課程小組提案企劃（未實際執行）</span></p>
    </div>
  </li>
  <li class="project-card project-card--plain">
    <div class="project-card__body">
      <h4 class="project-card__title">Gogoro Luna 公關企劃</h4>
      <p class="project-card__summary">與小組完整協作完成一份公關企劃：以 7 位大學生深度訪談為基礎，定義目標族群對騎乘費力的認知落差，提出主訊息與 Message House 三支柱，並規劃兩波傳播策略，處理車款適配與騎乘費力的歸因問題。</p>
      <p class="project-card__meta"><span>行銷公關課程小組提案企劃（未實際執行）</span><span>負責範圍：簡報整理與報告</span></p>
    </div>
  </li>
  <li class="project-card project-card--plain">
    <div class="project-card__body">
      <h4 class="project-card__title">苗栗國際整合行銷傳播企劃「Live in the Remains」</h4>
      <p class="project-card__summary">與小組完整協作完成一份國際整合行銷傳播企劃：以苗栗為提案城市、韓國 Z 世代為目標族群，從情境分析，到以 6 位受訪者（含國際學生）進行 18 題深度訪談的焦點團體研究，界定知名度、韓文旅遊資訊與目的地動機等問題，提出核心訊息「Live in the Remains」，並規劃以「8 Hours in Miaoli」為主軸、結合 KOL 與 KOC 內容的策略，將苗栗定位為台灣旅程中的加點目的地。</p>
      <p class="project-card__meta"><span>國際行銷傳播策略課程小組企劃（未實際執行）</span></p>
    </div>
  </li>
</ul>
