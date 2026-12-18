---
title: Meeting minutes
---

# Meeting minutes

The Platform project holds regular calls. Each call's minutes record who attended, what was discussed and what was decided.
This page lists the minutes in `minutes/<year>/` automatically, so to publish new minutes, add a file named
`<year>-<month>-<day>.md` there.

{% assign jee_minutes = site.pages | where_exp: "p", "p.path contains 'minutes/20'" | sort: "path" | reverse %}
{% assign jee_years = jee_minutes | map: "dir" | uniq %}

<nav class="jee-year-nav" aria-label="Years">
{% for dir in jee_years %}{% assign jee_year = dir | remove: '/minutes/' | remove: '/' %}
  <a href="#{{ jee_year }}">{{ jee_year }}</a>
{% endfor %}
</nav>

{% for dir in jee_years %}
{% assign jee_year = dir | remove: '/minutes/' | remove: '/' %}
{% assign jee_calls = jee_minutes | where: "dir", dir %}
<section class="jee-year">
  <h2 id="{{ jee_year }}">{{ jee_year }} <small>{{ jee_calls.size }} calls</small></h2>
  <ul class="jee-calls">
  {% for p in jee_calls %}
    {% assign jee_date = p.name | remove: '.md' %}
    <li><a href="{{ p.url | relative_url }}"><span class="jee-call-month">{{ jee_date | date: "%b" }}</span> <span class="jee-call-day">{{ jee_date | date: "%-d" }}</span></a></li>
  {% endfor %}
  </ul>
</section>
{% endfor %}
