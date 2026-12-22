---
layout: page
title: Ideas
subtitle: Notes on projects in progress
permalink: /ideas/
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

<p class="lead">This is a collection of ideas and technical challenges I’m exploring across my projects. They range from bringing training data into this site to keeping collaborative content and user feeds in sync. If any of these topics interest you, get in touch—I’d be glad to compare ideas, hear about related work, or learn from your suggestions.</p>

{% for idea in site.data.ideas %}
<div class="card mb-3">
    <div class="card-header">
        <h5 class="card-title py-2 my-2">{{ idea.title }}</h5>
    </div>
    <div class="card-body">
        {% if idea.description %}<p class="m-0"><strong>Description:</strong> {{ idea.description }}</p><br> {% endif %}
        {% if idea.project %}<p class="m-0"><strong>Project:</strong> {{ idea.project }}</p><br> {% endif %}
        {% if idea.url %}<p class="m-0"><strong>URL:</strong> <a nofollow target="_blank" href="{{ idea.url }}">Link</a></p> {% endif %}
    </div>
</div>
{% endfor %}



