---
layout: page
title: Projects
subtitle: Personal and open-source work
permalink: /projects/
category: Links
last_modified_at: 2026-12-22
---
{% contentfor header %}
  {% include helper_breadcrumbs.html %}
  {% include helper_page_header.html %}
{% endcontentfor %}

{% contentfor sidebar %}
  {% include pages_sidebar.html %}
{% endcontentfor %}

<p class="lead">Here is a selection of projects I have built and maintained, from web platforms for sharing notes and photos to event tools and starter kits for game development. They reflect my interests in practical software, thoughtful user experiences, and learning by building. Where available, you can explore each project’s source code and documentation below.</p>

<ul class="list-group list-group-flush">
  {% for entry in site.data.projects %}
      <li class="list-group-item py-4 mb-4">
          <h5>{{ entry.title }}</h5>
          <h6>Core functions:</h6>
          <p>{{ entry.description }}</p>
          <ul>
              {% for item in entry.functions %}
                  <li>{{ item.function }}</li>
              {% endfor %}
          </ul>

          <br/>
          <h6>Project links:</h6>
          <ul>
          {% if entry.production_url %}
              <li><a target="_blank" href="{{ entry.production_url }}">Production</a></li>
          {% endif %}
          {% if entry.source_url %}
              <li><a target="_blank" href="{{ entry.source_url }}">Source</a></li>
          {% endif %}
          {% if entry.wiki_url %}
              <li><a target="_blank" href="{{ entry.wiki_url }}">Wiki</a></li>
          {% endif %}
          </ul>
      </li>
  {% endfor %}
</ul>
