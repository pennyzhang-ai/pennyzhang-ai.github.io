---
layout: page
title: Projects
permalink: /projects/
description: Selected machine learning and applied AI projects.
nav: true
nav_order: 4
display_categories: [featured]
horizontal: false
---

<!-- pages/projects.md -->
<div class="projects">
{% assign categorized_projects = site.projects | where: "category", "featured" %}
{% assign sorted_projects = categorized_projects | sort: "importance" %}
<div class="row row-cols-1 row-cols-md-3">
{% for project in sorted_projects %}
  {% include projects.liquid %}
{% endfor %}
</div>
</div>
