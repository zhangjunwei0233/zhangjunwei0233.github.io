---
layout: page
title: Projects
permalink: /projects/
description: Research projects, technical writing, and things I build.
nav: true
nav_order: 3
---

<div class="projects project-groups">
  <section class="project-group" aria-labelledby="research-projects-heading">
    <h2 id="research-projects-heading">Research</h2>
    {% assign research_projects = site.data.projects | sort: "importance" %}
    <div class="row row-cols-1 row-cols-md-2">
      {% for project in research_projects %}
        {% include projects.liquid %}
      {% endfor %}
    </div>
  </section>
  {% assign building_writing = site.data.building_writing | sort: "importance" %}
  {% if building_writing.size > 0 %}
    <section class="project-group" aria-labelledby="building-writing-heading">
      <h2 id="building-writing-heading">Building &amp; Writing</h2>
      <div class="row row-cols-1 row-cols-md-2">
        {% for project in building_writing %}
          {% include projects.liquid %}
        {% endfor %}
      </div>
    </section>
  {% endif %}
</div>
