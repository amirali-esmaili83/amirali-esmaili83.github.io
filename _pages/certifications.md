---
layout: page
title: Certifications
permalink: /certifications/
nav: true
nav_order: 4
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url }}">

<div class="certificate-grid">
{% for entry in site.data.resume.Certifications %}
  <article class="portfolio-card">
    <div class="issuer-logos">{% for logo in entry.logos %}<img src="{{ logo | prepend: '/assets/img/logos/' | relative_url }}" alt="">{% endfor %}</div>
    <h2>{{ entry.title }}</h2>
    <p>{{ entry.sub_title }}</p>
    <a class="credential-link" href="{{ entry.link }}" aria-label="View Credential for {{ entry.title | escape }}">View Credential</a>
  </article>
{% endfor %}
</div>
