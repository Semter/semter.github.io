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

課程與競賽專案列表。每個專案都有獨立的專案頁，點選標題即可查看企劃脈絡、關鍵內容與專案界線；未實際執行的企劃均標示為「提案企劃（未實際執行）」。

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
