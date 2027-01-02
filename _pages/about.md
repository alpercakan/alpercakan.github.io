---
permalink: /
lang: en
homepage: true
author_profile: true
redirect_from:
  - /about/
  - /about.html
---
I am a graduating computer science PhD student at [Carnegie Mellon University](https://cs.cmu.edu), advised by [Vipul Goyal](https://vipulgoyal.org/). I am funded in part by a [CyLab Presidential Fellowship](https://www.cylab.cmu.edu/).

My research interest is in **(quantum) cryptography** and related questions in **(quantum) complexity theory**. I am also interested in **theoretical computer science** more generally. I am always happy to discuss any of these topics, or talk about my work. Please feel free to contact me at <span class="contact-email">{{ site.author.email | escape }}</span>.

You can find [my publications here]({{ '/publications/' | relative_url }}).

<section class="paper-news" aria-labelledby="news">
  <h2 id="news">Some Recent Results</h2>
  <ul>
    {%- for paper in site.data.papers %}
      {%- if paper.news_month %}
        {%- if paper.section == "ai-assisted" or paper.section == "upcoming" %}
          {%- assign paper_page = "/ai-assisted-manuscripts/" %}
        {%- else %}
          {%- assign paper_page = "/publications/" %}
        {%- endif %}
        <li>
          <strong>{{ paper.news_month | escape }}:</strong>
          <a href="{{ paper_page | relative_url | escape }}#{{ paper.id | escape }}" title="{{ paper.title | escape }}">{{ paper.news_title | default: paper.title | escape }}</a>
        </li>
      {%- endif %}
    {%- endfor %}
  </ul>
</section>
