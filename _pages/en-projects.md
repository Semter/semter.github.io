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

A list of course and competition projects. Project pages for “Population Structure and Social Welfare Expenditure: Reproducible R Extension” and “Population Structure and Social Welfare Expenditure” are published and list key results, methods, and limitations. The other projects are listed here as summaries, with each personal role and whether the proposal was implemented or adopted.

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

<h3>Other Course and Competition Projects (summaries)</h3>

<ul class="project-list">
  <li class="project-card project-card--plain">
    <div class="project-card__body">
      <h4 class="project-card__title">Tiger Beer Advertising Proposal</h4>
      <p class="project-card__summary">A brand advertising proposal for Tiger Beer, developed from brand brief intake and research design (EICP analysis and in-depth interviews with students aged 18–22) through persona development, audience insights, core messaging, and two-phase campaign strategy.</p>
      <p class="project-card__meta"><span>Advertising strategy and planning course group proposal (proposal only; not implemented)</span><span>Role: Consumer research organization and persona development</span></p>
    </div>
  </li>
  <li class="project-card project-card--plain">
    <div class="project-card__body">
      <h4 class="project-card__title">Good Neighbor Pharmacy Alliance PR Proposal</h4>
      <p class="project-card__summary">A public relations proposal for the Good Neighbor Pharmacy Alliance, developed from the company brief and project framing through audience research based on in-depth interviews with family caregivers and pharmacists, OpView social-listening data, and EICP media-habit data, to a communication strategy positioning pharmacies as entry points for long-term-care information, centered on “The first step in long-term care starts at the pharmacy,” with three communication waves for awareness, trust, and actually asking for advice.</p>
      <p class="project-card__meta"><span>Campus public relations competition group proposal (proposal only; not implemented)</span><span>Role: EICP data organization; contributed to audience research and public relations strategy development</span></p>
    </div>
  </li>
  <li class="project-card project-card--plain">
    <div class="project-card__body">
      <h4 class="project-card__title">Social Listening Analysis for the WildOne Wildlife Conservation Association</h4>
      <p class="project-card__summary">The group project as a whole compared volume distribution, article share, and trends across news and social platforms.</p>
      <p class="project-card__meta"><span>Social big data analysis competition (competition group analysis)</span><span>Role: Responsible only for a small part of the media channel analysis</span></p>
    </div>
  </li>
  <li class="project-card project-card--plain">
    <div class="project-card__body">
      <h4 class="project-card__title">CAFE!N My Rhythm: Brand Awareness and Digital Marketing Plan</h4>
      <p class="project-card__summary">A brand awareness and digital marketing proposal for CAFE!N My Rhythm, developed from interview insights that defined an awareness gap, in which consumers recognized the logo but could not describe the product’s features, through target audience definition, to designing a consumer journey linking a personality quiz, co-creation of a brand song, and a pop-up event, together with advertising funnel estimates of participation and how awareness would be measured.</p>
      <p class="project-card__meta"><span>Course group plan (proposal only; not implemented)</span></p>
    </div>
  </li>
  <li class="project-card project-card--plain">
    <div class="project-card__body">
      <h4 class="project-card__title">Gogoro Luna Public Relations Plan</h4>
      <p class="project-card__summary">A public relations proposal for Gogoro Luna, developed from in-depth interviews with university students and defining the target audience’s perception gap around riding feeling like hard work, through the main message and the three pillars of the Message House, to a two-wave communications plan addressing the attribution problem around scooter fit.</p>
      <p class="project-card__meta"><span>Marketing public relations course group plan (proposal only; not implemented)</span><span>Role: Presentation preparation and presenting</span></p>
    </div>
  </li>
  <li class="project-card project-card--plain">
    <div class="project-card__body">
      <h4 class="project-card__title">International Integrated Marketing Communication Plan for Miaoli</h4>
      <p class="project-card__summary">An international integrated marketing communication plan designed for South Korean Gen Z, with Miaoli as the marketing destination. The work was carried out in an international, English-language setting: it began with English-language in-depth interviews and focus group research, moved through situation analysis and ideation to define problems around awareness, Korean-language travel information, and destination motivation, then into strategy design built around “8 Hours in Miaoli” with KOL and KOC content, positioning Miaoli as an add-on destination within Taiwan trips, and ended with final proposal refinement.</p>
      <p class="project-card__meta"><span>International marketing communication strategy course group plan (proposal only; not implemented)</span></p>
    </div>
  </li>
</ul>
