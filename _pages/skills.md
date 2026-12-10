---
layout: page
title: Skills
permalink: /skills/
nav: true
nav_order: 3
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url }}">

<div class="portfolio-grid">
{% for entry in site.data.resume["Technical Skills"] %}
  <article class="portfolio-card">
    <h2>{{ entry.title }}</h2>
    <ul class="stack">{% for tech in entry.technologies %}<li>{{ tech }}</li>{% endfor %}</ul>
  </article>
{% endfor %}
</div>
