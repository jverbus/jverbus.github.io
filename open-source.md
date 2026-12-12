---
layout: page
title: Projects
description: "James Verbus’s open-source software, interactive demonstrations and teaching materials from the Brown AI Winter School."
last_modified_at: 2026-12-11
---

{% for section in site.data.projects.sections %}
## {{ section.title }}

<div class="post-list" role="list">
  {% for item in section.items %}
    {% capture description %}{{ item.description | escape }}{% if item.materials %} <a href="{{ item.materials | relative_url }}">Recording, slides and code</a>{% endif %}{% endcapture %}
    {% assign item_class = nil %}
    {% if item.image %}{% assign item_class = 'project-list-item' %}{% endif %}
    {% include site/card.html
      card_class=item_class
      image=item.image
      image_alt=item.image_alt
      image_class='project-list-thumb'
      content_class='project-list-content'
      image_width=item.image_width
      image_height=item.image_height
      title=item.title
      url=item.url
      description=description
    %}
  {% endfor %}
</div>
{% endfor %}
