---
layout: page
permalink: /teaching/
title: teaching
description: Teaching philosophy, syllabi, and sample course materials.
nav: true
nav_order: 4

# Each item links to a PDF in assets/pdf/teaching/. Until you upload a file with
# that exact name, the item shows "(coming soon)" instead of a broken link.
syllabi:
  - title: "Introduction to Sociology (SOCI 1101)"
    note: "Georgia State University, Fall 2026 and Spring 2027 (instructor of record)"
    file: intro-sociology-syllabus.pdf
  - title: "Specialty course syllabus"
    note: "Course title to come"
    file: specialty-syllabus.pdf
lectures:
  - title: "Systemic Racism"
    file: lecture-systemic-racism.pdf
  - title: "Applied and Public Sociology"
    file: lecture-applied-sociology.pdf
assignments:
  - title: "Atlanta Student Movement: Documentary and Worksheet"
    file: assignment-atlanta-student-movement.pdf
  - title: "Applied Sociology Activity"
    file: assignment-applied-sociology.pdf
  - title: "Create Your Own Economy Activity"
    file: assignment-create-your-own-economy.pdf
---

I am the instructor of record for **SOCI 1101: Introduction to Sociology** at Georgia State University in **Fall 2026** and **Spring 2027**, with about 48 students in each class. My courses center on active learning, local Atlanta cases, and assignments that build on one another across the semester.

## Teaching Experience

**Instructor of Record**, Georgia State University
- SOCI 1101: Introduction to Sociology (Fall 2026; Spring 2027)

**Graduate Teaching Assistant**, Georgia State University
- SOCI 3010: Social Statistics, Dr. Tomeka Davis (Fall 2025; Spring 2026)
- SOCI 3201: Wealth, Power, and Inequality, Dr. Tomeka Davis (Fall 2025; Spring 2026)
- SOCI 4310/AAS 4000: Issues in the African American Community (online), Dr. Tomeka Davis (Fall 2025)
- SOCI 1101: Introduction to Sociology, Dr. Sarah Friedman (Summer 2025)
- SOCI 3101: Families and Society, Dr. Sarah Friedman (Spring 2025)
- Sociology of HIV and AIDS, Dr. Erin Ruel (Fall 2024)
- Introduction to Social Problems, Dr. Mindy Stombler (Fall 2024)

**Guest Lecture**
- "Work and Labor," Introduction to Sociology, Georgia State University, with Miller Finkelstein (Fall 2024)

## Teaching Philosophy

Read my full [teaching philosophy](/teaching/philosophy/).

{% assign base = "/assets/pdf/teaching/" %}

## Syllabi

<ul>
{% for item in page.syllabi %}
  {% assign path = base | append: item.file %}
  {% assign found = site.static_files | where: "path", path | first %}
  <li>
    {% if found %}<a href="{{ path | relative_url }}" target="_blank"><strong>{{ item.title }}</strong></a>{% else %}<strong>{{ item.title }}</strong> <em>(coming soon)</em>{% endif %}
    {% if item.note %}<br><small>{{ item.note }}</small>{% endif %}
  </li>
{% endfor %}
</ul>

## Sample Lectures

<ul>
{% for item in page.lectures %}
  {% assign path = base | append: item.file %}
  {% assign found = site.static_files | where: "path", path | first %}
  <li>
    {% if found %}<a href="{{ path | relative_url }}" target="_blank"><strong>{{ item.title }}</strong></a>{% else %}<strong>{{ item.title }}</strong> <em>(coming soon)</em>{% endif %}
  </li>
{% endfor %}
</ul>

## Sample Assignments

<ul>
{% for item in page.assignments %}
  {% assign path = base | append: item.file %}
  {% assign found = site.static_files | where: "path", path | first %}
  <li>
    {% if found %}<a href="{{ path | relative_url }}" target="_blank"><strong>{{ item.title }}</strong></a>{% else %}<strong>{{ item.title }}</strong> <em>(coming soon)</em>{% endif %}
  </li>
{% endfor %}
</ul>
