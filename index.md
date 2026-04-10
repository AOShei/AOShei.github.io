---
layout: default
title: Home
---

# Open Research Lab

<p class="subtitle">Independent research at the intersection of economics, corporate transparency, and cybersecurity.</p>

This site publishes open research combining public datasets — including economic indicators, corporate registry data, and vulnerability disclosures — to surface patterns and relationships that matter.

All findings are published under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) and underlying data is made available where licensing permits.

## Recent Posts

<ul class="post-list">
{% for post in site.posts limit:10 %}
  <li>
    <span class="post-date">{{ post.date | date: "%B %d, %Y" }}</span>
    <a class="post-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
    {% for tag in post.tags %}<span class="tag">{{ tag }}</span>{% endfor %}
  </li>
{% endfor %}
</ul>

{% if site.posts.size == 0 %}
*Research posts coming soon.*
{% endif %}
