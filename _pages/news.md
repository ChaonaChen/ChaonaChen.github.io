---
layout: archive
title: "News ✨"
permalink: /news/
author_profile: true
---
<a id="top"></a>

{% assign updates = site.news | sort: "date" | reverse %}
{% assign years = updates | group_by_exp: "item", "item.date | date: '%Y'" %}

{% for year in years %}
<h2>{{ year.name }}</h2>
{% unless forloop.first %}
<details>
<summary>Show {{ year.name }} highlights</summary>
{% endunless %}
<ul>
  {% for item in year.items %}
  <li><strong>[{{ item.category }}]</strong> {{ item.date | date: "%b %Y" }}: {{ item.content | markdownify | strip | remove: '<p>' | remove: '</p>' }}</li>
  {% endfor %}
</ul>
{% unless forloop.first %}
<p><a href="#top">Back to top</a></p>
</details>
{% endunless %}
{% endfor %}
