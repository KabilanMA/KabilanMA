---
layout: page
title: Awards
permalink: /awards/
description: Awards, Honors and Grants.
nav: true
nav_order: 4.5
---

{% if site.data.awards %}

<p class="ledger-intro">Fellowships, prizes and travel grants, newest first. Gold marks something won.</p>

<div class="news news-list">
  {% assign awards = site.data.awards | sort: 'date' | reverse %}
  {% assign current_year = '' %}
  {% for item in awards %}
    {% assign item_year = item.date | date: '%Y' %}
    {% if item_year != current_year %}
      <h3 class="news-year">{{ item_year }}</h3>
      {% assign current_year = item_year %}
    {% endif %}
    <div class="news-row">
      <span class="news-icon ic-{{ item.icon | default: 'award' }}{% if item.win %} win{% endif %}">
        <i class="fa-solid fa-{{ item.icon | default: 'award' }}" aria-hidden="true"></i>
      </span>
      <span class="news-date">{{ item.date | date: '%b %-d' }}</span>
      <div class="news-text">
        {% if item.url %}
          <a href="{{ item.url }}" target="_blank" rel="noopener noreferrer"><strong>{{ item.title }}</strong></a>
        {% else %}
          <strong>{{ item.title }}</strong>
        {% endif %}
        {% if item.organization or item.note %}
          <span class="news-sub">
            {%- if item.organization -%}{{ item.organization }}{%- endif -%}
            {%- if item.organization and item.note %} &middot; {% endif -%}
            {%- if item.note -%}{{ item.note | markdownify | remove: '<p>' | remove: '</p>' | strip }}{%- endif -%}
          </span>
        {% endif %}
      </div>
    </div>
  {% endfor %}
</div>
{% endif %}
