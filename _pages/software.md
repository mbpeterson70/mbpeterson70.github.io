---
layout: archive
title: "Software"
permalink: /software/
author_profile: true
---

{% include base_path %}

{% for item in site.data.software %}
  {% include software-single.html %}
{% endfor %}
