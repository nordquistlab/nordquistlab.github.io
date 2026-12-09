---
layout: archive
title: "Nordquist Lab Group Photos"
permalink: /group-photos/
author: Nordquist Lab
---

{% include base_path %}

{% assign photos = site.static_files
  | where_exp: "file", "file.path contains '/images/group/'"
  | sort: "name"
  | reverse
%}

{% for photo in photos %}
{% assign year = photo.name | split: "." | first %}

## {{ year }}

![Nordquist Lab group photo, {{ year }}]({{ photo.path | prepend: base_path }})

{% assign names = site.data.group_photos[year] %}

{% if names %}
**In the photo:** {{ names | join: ", " }}
{% else %}
*Names coming soon!*
{% endif %}

{% endfor %}
