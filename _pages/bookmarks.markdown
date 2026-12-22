---
layout: page
title: Bookmarks
subtitle: Useful references, tools, and inspiration
permalink: /bookmarks/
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


<p class="lead">A collection of useful links I’ve gathered while building projects and exploring my interests. The bookmarks are grouped by topic and include programming references, development tools, Jekyll and Ruby resources, and guides for Vim and retro computing. Each link has a short note to explain why it may be useful.</p>

{% for category in site.data.bookmarks %}
{% assign items = category[1] | sort_natural: "name" %}
<h5>{{ category[0] | capitalize }}</h5>
<hr/>
<ul>
{% for item in items %}
    <li><a target="_blank" href="{{ item.link }}">{{ item.name }}</a></li>
    <ul><li>{{ item.description }}</li></ul>
{% endfor %}
</ul>
{% endfor %}


