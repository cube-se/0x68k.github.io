---
layout: default
title: Home
---

{% assign current_year = '' %}
<ul class="posts">
{% for post in site.posts %}
  {% assign post_year = post.date | date: '%Y' %}
  {% if post_year != current_year %}
    <li class="list-unstyled my-3"><h2 class="fs-5">{{ post_year }}</h2></li>
    {% assign current_year = post_year %}
  {% endif %}
  <li class="list-unstyled">
    <time class="me-2" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%d %b' }}</time>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </li>
{% endfor %}
</ul>

<h1 class="fs-5 pt-4">Things I've Learned</h1>
<ul class="posts">
  <li>Life is short. Live with urgency!</li>
  <li>There is almost always more than one way to accomplish something!</li>
  <li>Get over it. Just drop it and move on!</li>
  <li>Deeply focus on areas you're interested in.</li>
  <li>Do things that scare you. You will be surprised.</li>
  <li>Say yes more often than no. It will make you grow.</li>
  <li>Nobody asks “why” enough.</li>
</ul>

<h1 class="fs-5 pt-4">Noteworthy Open Source Projects</h1>
<ul class="posts">
  <li><a href="https://github.com/cube-se/dotfiles">My current settings for Vim and Bash</a></li>
  <li><a href="https://github.com/cube-se/SDL2Bootstrap">SDL Bootstrap</a></li>
</ul>

<h1 class="fs-5 pt-4">Selected Personal Projects</h1>
<ul class="posts">
  <li><a href="https://github.com/cube-se/68000asm">Learning assembler on the Amiga</a></li>
  <li><a href="https://github.com/cube-se/6510asm">Learning assembler on the Commodre 64</a></li>
</ul>
