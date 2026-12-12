---
layout: page
title: Publications
description: "Selected papers, patents, and the Ph.D. thesis of James Verbus."
og_image: "/assets/images/social/james-verbus.jpg"
og_image_alt: "James Verbus working on the LUX detector"
og_image_width: 1200
og_image_height: 630
last_modified_at: 2026-12-11
---

[Google Scholar](https://scholar.google.com/citations?user=_ksEziAAAAAJ&sortby=pubdate) (>30 papers, >10k citations) · [Curriculum vitae]({{ '/cv/' | relative_url }})

{% for section in site.data.publications.sections %}
{% if section.id == 'selected-publications' %}<div id="posters" aria-hidden="true"></div>{% endif %}
<h2 id="{{ section.id }}">{{ section.title }}</h2>

<div class="post-list publication-list" role="list">
  {% for item in section.items %}
    {% include site/card.html
      card_class='publication-list-item'
      date=item.date
      title=item.title
      url=item.url
      description=item.description
      summary=item.summary
      authors=item.authors
      venue=item.venue
      meta=item.meta
      links=item.links
    %}
  {% endfor %}
</div>
{% endfor %}
