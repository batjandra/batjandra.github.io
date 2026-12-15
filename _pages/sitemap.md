---
layout: research
title: "Sitemap"
permalink: /sitemap/
---

<article class="paper">
  <h1>Sitemap</h1>
  <ul>
    <li><a href="{{ '/' | relative_url }}">About</a></li>
    {% for item in site.data.navigation.main %}
      <li><a href="{{ item.url | relative_url }}">{{ item.title }}</a></li>
    {% endfor %}
    <li><a href="{{ '/terms/' | relative_url }}">Terms and Privacy Policy</a></li>
  </ul>
  <h2>Publications</h2>
  <ul>
    {% for paper in site.publications reversed %}
      <li><a href="{{ paper.url | relative_url }}">{{ paper.title | escape }}</a></li>
    {% endfor %}
  </ul>
</article>
