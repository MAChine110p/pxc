---
layout: default
title: 学习笔记
description: 按课程整理的编程、数学和人工智能学习笔记
permalink: /blog/study-notes/
---
<section class="page study-index">
  <a class="back" href="{{ '/blog/' | relative_url }}">← 返回 Writing</a>
  <header class="page-head">
    <h1>学习笔记</h1>
  </header>

  <nav class="study-topics" aria-label="学习笔记主题">
    <ul>
      {% for topic in site.data.study_notes %}
      <li><a href="#{{ topic.id }}">{{ topic.title | escape }}</a></li>
      {% endfor %}
    </ul>
  </nav>

  {% for topic in site.data.study_notes %}
  <section class="study-topic" aria-labelledby="{{ topic.id }}">
    <h2 id="{{ topic.id }}">{{ topic.title | escape }}</h2>
    {% for course in topic.courses %}
    <details class="study-course"{% if topic.courses.size == 1 %} open{% endif %}>
      <summary>{{ course.title | escape }}</summary>
      <ul>
        {% for note in course.notes %}
        <li>
          {% if note.external %}
          <a href="{{ note.url | escape }}">{{ note.title | escape }}</a>
          <span class="study-reference">原文 ↗</span>
          {% else %}
          <a href="{{ note.url | relative_url }}">{{ note.title | escape }}</a>
          {% endif %}
        </li>
        {% endfor %}
      </ul>
    </details>
    {% endfor %}
  </section>
  {% endfor %}
</section>
