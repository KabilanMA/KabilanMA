---
layout: page
title: Services
permalink: /services/
description: Professional service to the research community.
nav: true
nav_order: 4
---

{% for category in site.data.services %}
{% if category.entries.size > 0 %}

<h2 class="category">{{ category.title }}</h2>
<div class="table-responsive">
  <table class="table table-sm table-borderless">
    {% comment %}
      Repeat service at the same conference series in the same role shares one
      row, newest first: "PPoPP'28, '27", each year linking to its own page.
      The series is the venue before the apostrophe (PPoPP'27 -> PPoPP).
    {% endcomment %}
    {% assign entries = category.entries | sort: 'year' | reverse %}
    {% assign seen = '' %}
    {% for item in entries %}
      {% assign series = item.venue | split: "'" | first | strip %}
      {% capture key %}#{{ series }}|{{ item.role }}#{% endcapture %}
      {% if seen contains key %}{% continue %}{% endif %}
      {% assign seen = seen | append: key %}
      {% assign repeats = 0 %}
      {% capture venues %}
        {%- for other in entries -%}
          {%- assign other_series = other.venue | split: "'" | first | strip -%}
          {%- if other_series == series and other.role == item.role -%}
            {%- assign repeats = repeats | plus: 1 -%}
            {%- assign label = other.venue -%}
            {%- if repeats > 1 and other.venue contains "'" -%}
              {%- assign label = other.venue | split: "'" | last | prepend: "'" -%}
            {%- endif -%}
            {%- if repeats > 1 %}, {% endif -%}
            {%- if other.url -%}<a href="{{ other.url }}">{{ label }}</a>{%- else -%}{{ label }}{%- endif -%}
          {%- endif -%}
        {%- endfor -%}
      {% endcapture %}
      {% assign name = item.name %}
      {% if repeats > 1 %}
        {% comment %} Drop the edition number and year, which differ between years. {% endcomment %}
        {% assign name = name | regex_replace: '^\d+(st|nd|rd|th) ', '' | regex_replace: ' (19|20)\d\d$', '' %}
      {% endif %}
      <tr>
        <th scope="row" style="width: 20%">{{ venues | strip }}</th>
        <td>
          {{ item.role }}<br>
          <span class="text-muted">{{ name }}</span>
        </td>
      </tr>
    {% endfor %}
  </table>
</div>
{% endif %}
{% endfor %}
