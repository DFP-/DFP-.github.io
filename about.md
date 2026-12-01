---
layout: page
title: About
permalink: /about/
---
<p class="role">temporarily embarrassed director of engineering</p>

<p>I am an engineering manager in Cambridge, Massachusetts. Before that I was a
software engineer, and before that I was a software engineer somewhere else.
Everything here is mine and none of it is my employer's.</p>

{% comment %}
TODO(you): a sentence or two on what you actually work on, if you want it here.
{% endcomment %}

<h2>Work</h2>

<ol class="timeline">
  {% for job in site.data.career %}
  <li>
    <span class="years">{{ job.start }}&ndash;{{ job.end }}</span>
    <span class="job-title">{{ job.title }}</span>
    {% if job.org %}<span class="job-org">{{ job.org }}</span>{% endif %}
    {% if job.summary %}<span class="job-summary">{{ job.summary }}</span>{% endif %}
  </li>
  {% endfor %}
</ol>
