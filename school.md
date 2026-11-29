---
layout: default
title: "What I Learned at School"
permalink: /school/
---

<style>
  .school-intro { margin-bottom: 22px; }
  .school-today {
    border: 1px solid rgba(34, 197, 94, .55);
    margin-bottom: 24px;
    padding: 22px;
    border-radius: 18px;
    background: rgba(7, 24, 43, .72);
  }
  .school-today h2 { margin-top: 0; }
  .school-today p { color: #cbd5e1; }
  .post-link { display: block; color: inherit; text-decoration: none; margin: 14px 0; }
  .school-post-card {
    padding: 18px;
    border: 1px solid rgba(56, 189, 248, .22);
    border-radius: 16px;
    background: rgba(2, 10, 20, .45);
  }
  .school-post-card h3 { margin: 0 0 8px; }
  .school-post-meta { color: #7dd3fc; font-size: .9rem; }
</style>

<div class="school-intro">
  <h1>What I Learned at School</h1>
  <p>Things I understood or discovered in school.</p>
</div>

<section class="school-today" aria-live="polite">
  <h2 id="school-day-heading">Checking the day…</h2>
  <p id="school-day-message">Loading today’s school status.</p>
</section>

<h2>Previous School Posts</h2>
<div id="school-post-list">
  {% assign items = site.posts | where: "category", "school" | sort: "date" | reverse %}
  {% for post in items %}
    <a class="post-link" href="{{ post.url | relative_url }}">
      <article class="school-post-card">
        <h3>{{ post.title }}</h3>
        <div class="school-post-meta">{{ post.date | date: "%B %d, %Y" }}</div>
        <p>{{ post.excerpt | strip_html | truncate: 120 }}</p>
      </article>
    </a>
  {% else %}
    <p>No school posts have been added yet.</p>
  {% endfor %}
</div>

<script>
(function () {
  const heading = document.getElementById('school-day-heading');
  const message = document.getElementById('school-day-message');
  const today = new Date();
  const dayName = new Intl.DateTimeFormat('en', { weekday: 'long' }).format(today);
  const dateKey = [
    today.getFullYear(),
    String(today.getMonth() + 1).padStart(2, '0'),
    String(today.getDate()).padStart(2, '0')
  ].join('-');

  heading.textContent = '📅 Today is ' + dayName + '.';

  if (dateKey >= '2026-11-30' && dateKey <= '2026-12-05') {
    message.textContent = 'I’m currently out somewhere and have a few things to do. 💙';
  } else if (today.getDay() === 0) {
    message.textContent = 'It’s Sunday, so I’m not going to school today. Enjoy the weekend! 💙';
  } else {
    message.textContent = 'Here’s what I’ve been learning at school. 💚';
  }
})();
</script>
