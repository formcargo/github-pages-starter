---
layout: default
title: Without the script
---

# Without the script

The same form as plain HTML. Sending it opens a short "Sending…" page.

{% comment %} The same include as the home page, up to its script, so the two can't drift apart. {% endcomment %}
{% capture form %}{% include contact-form.html %}{% endcapture %}
{{ form | split: "<script" | first }}
