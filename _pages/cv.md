---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 5
description: Curriculum vitae of Lauren B. Leeder
---

{% assign cv = site.static_files | where: "path", "/assets/pdf/Leeder_CV.pdf" | first %}
{% if cv %}
<p><a href="{{ '/assets/pdf/Leeder_CV.pdf' | relative_url }}" target="_blank"><i class="fa-solid fa-file-pdf"></i> Download my CV (PDF)</a></p>

<iframe src="{{ '/assets/pdf/Leeder_CV.pdf' | relative_url }}" title="Curriculum vitae of Lauren B. Leeder" width="100%" height="1000px" style="border: 1px solid #ccc;"></iframe>
{% else %}
<p>My updated CV is coming soon. In the meantime, please contact me at <a href="mailto:lleeder1@student.gsu.edu">lleeder1@student.gsu.edu</a>.</p>
{% endif %}
