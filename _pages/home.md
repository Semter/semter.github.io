---
layout: single
title: 首頁
heading: 呂思辰
subtitle: Si-Chen Lu｜國立政治大學廣告學系四年級
description: 呂思辰（Si-Chen Lu）的個人網站：廣告學系四年級，研究興趣為數據分析、統計方法與應用，整理精選專案入口。
excerpt: 呂思辰（Si-Chen Lu）的個人網站：廣告學系四年級，研究興趣為數據分析、統計方法與應用，整理精選專案入口。
permalink: /
lang: zh-Hant
translation_url: /en/
author_profile: true
---

<p class="lead">國立政治大學廣告學系（策略與創意溝通組）四年級，預計 2027 年 6 月畢業。研究興趣為數據分析、統計方法與應用，目前準備 2027 年統計研究所入學考試。</p>

## 核心領域

<ul class="interest-list">
  <li><strong>統計分析與診斷</strong>：統計檢定、迴歸分析與模型診斷。</li>
  <li><strong>資料整理與視覺化</strong>：資料清洗、整理與圖表呈現。</li>
  <li><strong>消費者與輿情研究</strong>：深訪資料、EICP 與 OpView 輿情資料整理。</li>
  <li><strong>整合行銷與公關企劃</strong>：廣告、公關與整合行銷傳播策略規劃。</li>
</ul>

## 精選專案

{% assign listed_projects = site.projects | where: "featured", true | sort: "order" %}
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

<p><a href="{{ '/projects/' | relative_url }}">查看全部專案（含其他課程與競賽企劃）→</a></p>

<p><a href="{{ '/about/' | relative_url }}">關於（跨領域脈絡與研究方向）</a> · <a href="{{ '/cv/' | relative_url }}">履歷（完整學經歷、修課與技能）</a> · <a href="{{ '/contact/' | relative_url }}">聯絡</a></p>
