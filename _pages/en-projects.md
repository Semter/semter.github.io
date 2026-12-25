---
layout: archive
title: "Projects"
heading: Projects
subtitle: Data and statistical analysis as the main focus, with market research and brand and PR proposals
description: "Course and competition projects by Si-Chen Lu, organized into data and statistical analysis, market and audience research, and brand and PR proposals."
permalink: /en/projects/
lang: en
translation_url: /projects/
author_profile: true
excerpt: "Course and competition projects by Si-Chen Lu, organized into data and statistical analysis, market and audience research, and brand and PR proposals."
---

## Data & Statistical Analysis

<ul class="project-list">
  {% assign data_slugs = "population-welfare-r-extension|population-welfare-expenditure" | split: "|" %}
  {% for slug in data_slugs %}
  {% assign project = site.projects_en | where: "slug", slug | first %}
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
        {% if project.role %}<span>Role: {{ project.role }}</span>{% endif %}
        {% if project.status %}<span>Status: {{ project.status }}</span>{% endif %}
      </p>
      {% endif %}
      {% if project.repo_url %}<p class="project-card__links"><a href="{{ project.repo_url }}">Full reproducible code and report on GitHub</a></p>{% endif %}
    </div>
  </li>
  {% endif %}
  {% endfor %}
</ul>

## Market & Audience Research

<ul class="project-compact-grid">
  <li class="project-compact-card">
    <h3 class="project-compact-card__title"><a href="{{ '/en/projects/cafein-peso-analysis/' | relative_url }}">CAFE!N Brand Awareness and Digital Marketing Proposal</a></h3>
    <p class="project-card__meta"><span class="project-pill">Proposal only; not implemented</span></p>
    <p class="project-compact-card__summary">Defined the brand awareness gap from interview insights and designed a consumer journey linking a quiz, brand song co-creation, and a pop-up event.</p>
  </li>
  <li class="project-compact-card">
    <h3 class="project-compact-card__title"><a href="{{ '/en/projects/wildone-social-listening/' | relative_url }}">Social Listening Analysis for the WildOne Wildlife Conservation Association</a></h3>
    <p class="project-card__meta"><span class="project-pill">Competition group analysis</span></p>
    <p class="project-compact-card__summary">Used OpView to compare volume distribution and trends across news and social platforms; responsible only for a small part of the media channel analysis.</p>
  </li>
  <li class="project-compact-card">
    <h3 class="project-compact-card__title"><a href="{{ '/en/projects/pet-equipment-rental-research/' | relative_url }}">Consumer Behavior Study: High-Priced Pet Equipment Rental Service</a></h3>
    <p class="project-card__meta"><span class="project-pill">Course research proposal; not implemented</span></p>
    <p class="project-compact-card__summary">Studying the pet economy market, this proposal used online sources and in-depth interviews to examine the risk of high-priced pet equipment sitting unused, and proposed a rental and rent-to-own service.</p>
  </li>
</ul>

## Brand & PR Proposals

<ul class="project-compact-grid">
  <li class="project-compact-card">
    <h3 class="project-compact-card__title"><a href="{{ '/en/projects/tiger-beer-advertising/' | relative_url }}">Tiger Beer Advertising Proposal</a></h3>
    <p class="project-card__meta"><span class="project-pill">Proposal only; not implemented</span></p>
    <p class="project-compact-card__summary">Moved from the brand brief, market research, and target audience definition to the core message and a two-wave funnel design.</p>
  </li>
  <li class="project-compact-card">
    <h3 class="project-compact-card__title"><a href="{{ '/en/projects/miaoli-international-marketing/' | relative_url }}">International Integrated Marketing Communication Plan for Miaoli</a></h3>
    <p class="project-card__meta"><span class="project-pill">Proposal only; not implemented</span></p>
    <p class="project-compact-card__summary">Designed for South Korean Gen Z, built around "8 Hours in Miaoli" with KOL and KOC content.</p>
  </li>
  <li class="project-compact-card">
    <h3 class="project-compact-card__title"><a href="{{ '/en/projects/good-neighbor-pharmacy-pr/' | relative_url }}">Good Neighbor Pharmacy Alliance PR Proposal</a></h3>
    <p class="project-card__meta"><span class="project-pill">Proposal only; not implemented</span></p>
    <p class="project-compact-card__summary">Used in-depth interviews, OpView, and EICP data for audience research, with communication waves built around "The first step in long-term care starts at the pharmacy."</p>
  </li>
  <li class="project-compact-card">
    <h3 class="project-compact-card__title"><a href="{{ '/en/projects/gogoro-luna-pr/' | relative_url }}">Gogoro Luna Public Relations Proposal</a></h3>
    <p class="project-card__meta"><span class="project-pill">Proposal only; not implemented</span></p>
    <p class="project-compact-card__summary">Defined the riding perception gap from in-depth interviews, proposed the key message and Message House, and planned a two-wave communications strategy.</p>
  </li>
</ul>

<p class="meta project-list-note">Select a title to see each project's overview, key content, and scope. Proposals that were not carried out are marked as proposals or research proposals.</p>

## Current Focus & Upcoming Technical Work

<p class="meta">After the 2027 statistics graduate entrance examinations, upcoming applied statistics and data work is planned to cover regression analysis, SQL data pipelines, and multivariate / statistical learning.</p>
