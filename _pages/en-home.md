---
layout: single
title: "Si-Chen Lu"
heading: Si-Chen Lu
subtitle: Senior, Department of Advertising, National Chengchi University (NCCU)
description: "Website of Si-Chen Lu: a senior in the Department of Advertising with research interests in data analysis, statistical methods, and their applications, and a gateway to featured projects."
permalink: /en/
lang: en
translation_url: /
author_profile: true
excerpt: "Website of Si-Chen Lu: a senior in the Department of Advertising with research interests in data analysis, statistical methods, and their applications, and a gateway to featured projects."
---

<p class="lead">Senior in the Department of Advertising (Strategy and Creative Communication track) at National Chengchi University (NCCU); expected to graduate in June 2027. Research interests include data analysis, statistical methods, and their applications; currently preparing for the 2027 entrance examinations for statistics graduate programs.</p>

## Focus Areas

<ul class="interest-list">
  <li><strong>Statistical Analysis &amp; Diagnostics</strong>: Statistical tests, regression analysis, and model diagnostics.</li>
  <li><strong>Data Organization &amp; Visualization</strong>: Data cleaning, organization, and chart presentation.</li>
  <li><strong>Consumer &amp; Social Listening Research</strong>: Organizing in-depth interview, EICP, and OpView social listening data.</li>
  <li><strong>Integrated Marketing &amp; PR Planning</strong>: Advertising, public relations, and integrated marketing communication strategy.</li>
</ul>

## Featured Projects

{% assign listed_projects = site.projects_en | where: "featured", true | sort: "order" %}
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
        {% if project.role %}<span>Role: {{ project.role }}</span>{% endif %}
        {% if project.status %}<span>Status: {{ project.status }}</span>{% endif %}
      </p>
      {% endif %}
      {% if project.repo_url %}<p class="project-card__links"><a href="{{ project.repo_url }}">Full reproducible code and report on GitHub</a></p>{% endif %}
    </div>
  </li>
  {% endfor %}
</ul>
{% endif %}

<p><a href="{{ '/en/projects/' | relative_url }}">View all projects (including other course and competition proposals) →</a></p>

<p><a href="{{ '/en/about/' | relative_url }}">About (cross-disciplinary path and research direction)</a> · <a href="{{ '/en/cv/' | relative_url }}">CV (full education, coursework, experience, and skills)</a> · <a href="{{ '/en/contact/' | relative_url }}">Contact</a></p>
