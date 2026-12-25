---
layout: archive
title: "Projects"
heading: Projects
subtitle: Technical projects and communication/marketing analysis projects
description: Course and competition projects by Si-Chen Lu, covering statistical research, consumer research, advertising planning, public relations planning, and social listening analysis.
permalink: /en/projects/
lang: en
translation_url: /projects/
author_profile: true
excerpt: "Course and competition projects by Si-Chen Lu, covering statistical research, consumer research, advertising planning, public relations planning, and social listening analysis."
---

## Current Focus & Upcoming Technical Work

After the 2027 statistics graduate entrance examinations, upcoming applied statistics and data work is planned to cover regression analysis, SQL data pipelines, and multivariate / statistical learning.

## Communication and Marketing Analysis Projects

A list of course and competition projects. Each project has its own project page; select a title to see the project overview, key content, and scope. Proposals that were not carried out are marked “Proposal only; not implemented.”

{% assign listed_projects = site.projects_en | sort: "order" %}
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
