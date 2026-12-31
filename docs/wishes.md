---
layout: default
title: List 100
section: Journey
---

[← Back to Journey](journey.html)

100 things I hope to experience, build, learn, and become over a lifetime. A list that will grow and change with me, inspired by [Chip Huyen's List 100](https://huyenchip.com/list-100/).

{% assign wishes = site.data.wishes %}
{% assign completed = wishes | where: "completed", true %}
<p class="wish-progress"><strong>{{ completed.size }} / 100 completed</strong> · {{ wishes.size }} wishes listed</p>

<ol class="wish-list">
{% for wish in wishes %}
  <li{% if wish.completed %} class="wish-done"{% endif %}><span class="wish-check" role="img" aria-label="{% if wish.completed %}Completed{% else %}Not completed{% endif %}">{% if wish.completed %}☑{% else %}☐{% endif %}</span><span>{{ wish.text | markdownify | remove: '<p>' | remove: '</p>' | strip }}</span>{% if wish.completed and wish.date %}<small class="wish-date">{{ wish.date | escape }}</small>{% endif %}</li>
{% endfor %}
</ol>
