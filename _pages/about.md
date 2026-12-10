---
layout: about
title: About
permalink: /
subtitle: Backend Developer · Tehran, Iran
profile:
  align: right
  image: profile.jpg
  image_circular: false
social: false
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url }}">

I’m a Computer Engineering student and backend developer focused on Python and Django. I build REST APIs with Django REST Framework, use PostgreSQL to store application data, and run scheduled jobs with Celery and Redis. I’m looking for a backend internship where I can contribute to a team and learn from experienced engineers.

<div class="intro-actions">
  <div class="social"><div class="contact-icons">{% social_links %}</div></div>
  {% include download-cv.html %}
</div>

<h2 class="selected-projects">Selected Projects</h2>

{% include portfolio.html selected=true %}

[View all projects]({{ '/projects/' | relative_url }})

## Languages

{% for entry in site.data.resume["Language Skills"] %}
- **{{ entry.title }}** — {{ entry.description }}
{% endfor %}
