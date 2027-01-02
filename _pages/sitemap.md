---
layout: single
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

<ul>
  {% for item in site.data.navigation.main %}
    <li><a href="{{ item.url | relative_url }}">{{ item.title | escape }}</a></li>
  {% endfor %}
  <li><a href="{{ '/terms/' | relative_url }}">Terms and Privacy Policy</a></li>
  <li><a href="{{ '/sitemap.xml' | relative_url }}">XML sitemap</a></li>
</ul>
