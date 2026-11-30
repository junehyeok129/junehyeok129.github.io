---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* B.S. in Artificial Intelligence, Chung-Ang University, Seoul, Republic of Korea, 2023–2026

Experience
======
* Visiting Research Scientist, KIST Europe (Korea Institute of Science and Technology), November–December 2026

Projects
======
* LLM-based Agent Modeling (with ThingsFlow, a subsidiary of Krafton)
* 2025–2026 Mentor, Hyundai Motor Group AI Bootcamp (with Hyundai)
* Interactive language model agent for autonomous operation of exascale memory-cell fabrication in synthetic reactors (National R&D project funded by the Ministry of Education)

Publications
======
*\* indicates equal contribution.*

{% assign cv_publications = site.publications | sort: "date" | reverse %}
<ol>
{% for post in cv_publications %}
  <li style="margin-bottom: 1em;">
    {{ post.authors | replace: '\*', '*' }}.
    {% if post.paperurl %}<a href="{{ post.paperurl }}">{{ post.title | escape }}</a>{% else %}{{ post.title | escape }}{% endif %}.
    <em>{{ post.venue }}</em>{% if post.presentation %}, <strong>{{ post.presentation }}</strong>{% endif %}.
  </li>
{% endfor %}
</ol>

Teaching
======
Teaching Assistant, Department of Artificial Intelligence, Chung-Ang University
* Spring 2026, Basic Programming
* Fall 2025, Mobile Programming
* Spring 2025, Heuristic Algorithms

Service
======
* Reviewer, ICML 2026
* Program Committee/Reviewer, AAAI 2026
* Reviewer, ACL 2025 Student Research Workshop
