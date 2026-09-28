---
layout: archive
title: "Software"
permalink: /software/
author_profile: true
---

{% include base_path %}

<style>
  .gh-stats { text-align: left; margin: 1.5em 0 0.5em; }
  .gh-stats .gh-overall { display: block; width: min(644px, 100%); }
  .gh-stats img { width: 100%; height: auto; display: block; }
</style>

{% for item in site.data.software %}
  {% include software-single.html %}
{% endfor %}

<div class="gh-stats" markdown="0">
  <a class="gh-overall" href="https://github.com/mbpeterson70" target="_blank" rel="noopener">
    <img src="https://github-readme-stats-rrak.vercel.app/api?username=mbpeterson70&include_all_commits=true&show_icons=true&hide_border=true&hide_title=false&disable_animations=true" alt="Mason Peterson's GitHub stats" loading="lazy" />
  </a>
</div>

<script>
  (function () {
    document.querySelectorAll(".repo-stats[data-repo]").forEach(function (el) {
      fetch("https://api.github.com/repos/" + el.getAttribute("data-repo"))
        .then(function (r) { return r.ok ? r.json() : null; })
        .then(function (data) {
          if (!data) return;
          var star = el.querySelector(".repo-stars");
          if (star) {
            star.querySelector(".repo-stat-count").textContent = data.stargazers_count;
            star.style.display = "inline-flex";
          }
          var fork = el.querySelector(".repo-forks");
          if (fork && data.forks_count > 0) {
            fork.querySelector(".repo-stat-count").textContent = data.forks_count;
            fork.style.display = "inline-flex";
          }
        })
        .catch(function () {});
    });
  })();
</script>
