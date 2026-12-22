---
layout: page
title: Resume
subtitle: Experience, education, and certifications
permalink: /resume/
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

<p class="lead">An overview of my professional experience in software engineering and team leadership, along with my education, licenses, and certifications. It highlights the roles and skills I have developed across the projects and organizations I have worked with.</p>

<script>
  function JobDateDiff (start, end) {
      var daysDiff = (new Date(end).getTime() -  new Date(start).getTime()) / 86400000;

      var years = Math.floor(daysDiff / 365.25);
      var months = Math.ceil(daysDiff % 365.25 / 30.4375);
      if (months == 12) { months = 0; years++; }

      var returnText = "";
      if (years == 1) { returnText += `${years} year ` }
      if (years > 1) { returnText += `${years} years ` }
      if (months == 1) { returnText += `${months} month ` }
      if (months > 1) { returnText += `${months} months ` }
      returnText = returnText.trim();

      document.write(returnText);
  }
</script>

<h1 class="fs-3 fw-bold">Experience</h1>
<hr>

<ul class="list-group list-group-flush">
    {% for entry in site.data.cv %}
      <li class="list-group-item d-flex align-items-start mb-4 pt-4">
        <div class="me-4">
        <img width="48" src="/assets/img/{{ entry.logo }}">
        </div>
        <div>
            <h1 class="fs-5 fw-bold">{{ entry.title }}</h1>
            <h1 class="fs-6 fw-bold">{{ entry.company }}</h1>

            {%- assign jobStartDate = entry.start | date: "%F" -%}
            {%- assign jobEndDate = entry.end | default: 'now' | date: "%F" -%}

            <p>
                <span>{{ entry.start | date: "%b, %Y" }}</span>
                <span> &ndash; </span>
                <span>{{ entry.end | date: "%b, %Y" | default: "Present" }}</span>
                <span> &bull; </span>
                <span><script>JobDateDiff("{{ jobStartDate }}","{{ jobEndDate }}")</script></span>
            </p>
            <p>{{ entry.description }}</p>
        </div>
      </li>
    {% endfor %}
</ul>

##### Licenses and certificates
<hr>

<ul class="list-group list-group-flush">
    {% for entry in site.data.certificate %}
      <li class="list-group-item d-flex align-items-start mb-4 pt-4">
        <div class="me-4">
        <img width="48" src="/assets/img/{{ entry.logo }}">
        {%- assign issued_date = entry.issued | date: "%b, %Y" -%}
        </div>
        <div>
            <h5>{{ entry.certificate}}</h5>
            <h6>{{ entry.issuer  }}</h6>
            <h6>{{ issued_date }}</h6>
        </div>
      </li>
    {% endfor %}
</ul>


##### Education
<hr>

<ul class="list-group list-group-flush">
    {% for entry in site.data.education %}
      <li class="list-group-item d-flex align-items-start mb-4 pt-4">
        <div class="me-4">
        <img width="48" src="/assets/img/{{ entry.logo }}">
        </div>
        <div>
            <h5>{{ entry.degree }}</h5>
            <h6>{{ entry.uni }}</h6>
            <h6>{{ entry.year }}</h6>
            <p>{{ entry.summary }}</p>
        </div>
      </li>
    {% endfor %}
</ul>

