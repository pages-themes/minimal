---
title: Home
---

I trade rates and macro, and in my spare time I build tools for working with rates and macro data. This site holds that work and my writing about it. [More about me](about.html).

{% if site.posts.size > 0 %}
## Writing

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) <small>{{ post.date | date: "%-d %B %Y" }}</small>
{% endfor %}
{% endif %}

## Archive

[Earlier projects from 2020](archive/): a market-making and microstructure article series and Q-Book, a limit order book simulator.
