---
layout: page
title: Education
permalink: /education/
nav: true
nav_order: 1
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url }}">

{% for entry in site.data.resume.Education %}
<article class="portfolio-card education-entry">
  <img class="university-logo" src="{{ '/assets/img/logos/usc.png' | relative_url }}" alt="">
  <h2>{{ entry.title }}</h2><p>{{ entry.sub_title }}<br>{{ entry.caption }}<br>GPA: {{ entry.gpa }}</p>
</article>
{% endfor %}
