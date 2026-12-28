---
permalink: /
author_profile: true
redirect_from:
  - /about/
  - /about.html
---
I am a graduating computer science PhD student at [Carnegie Mellon University](https://cs.cmu.edu), advised by [Vipul Goyal](https://vipulgoyal.org/). I am funded in part by a [CyLab Presidential Fellowship](https://www.cylab.cmu.edu/).

My research interest is in **(quantum) cryptography** and related questions in **(quantum) complexity**. I am also interested in **theoretical computer science** more generally. I am always happy to discuss any of these topics, or talk about my work. Please feel free to contact me at [alpercakan98@gmail.com](mailto:alpercakan98@gmail.com).

<section class="paper-news" aria-labelledby="news">
  <h2 id="news">News</h2>
  {%- assign months = site.data.papers | map: "news_month" | compact | uniq -%}
  {%- for month in months -%}
    {%- assign items = site.data.papers | where: "news_month", month -%}
    <div class="news-month">
      <h3>{{ month | escape }}</h3>
      <ul>
        {%- for paper in items -%}
          <li>
            <a href="{{ paper.url | relative_url | escape }}" title="{{ paper.title | escape }}">{{ paper.news_title | default: paper.title | escape }}</a>{% if paper.hexagon %} ·&nbsp;<a href="{{ paper.hexagon | escape }}">Hexagon</a>{% endif %}
          </li>
        {%- endfor -%}
      </ul>
    </div>
  {%- endfor -%}
</section>
