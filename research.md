---
layout: page
permalink: /research/
title: research
eyebrow: the lab
---

preprints by Daniel Krashen and torsorlab, December 2026.

<ul class="preprints">
{%- for p in site.data.preprints %}
  <li>{% if p.url %}<a href="{{ p.url }}">{{ p.title }}</a>{% else %}{{ p.title }}{% endif %}
  <span class="preprints__meta">hexagon:{{ p.hexagon }} · {{ p.pages }} pp.{% if p.pdf %} · <a href="{{ p.pdf }}">pdf</a>{% endif %}</span></li>
{%- endfor %}
</ul>
