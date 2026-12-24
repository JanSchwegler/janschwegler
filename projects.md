---
title: Projects
---

<style>
.cols{display:flex;flex-wrap:wrap;gap:1rem 2rem}
.col{flex:0 0 calc(50% - 1rem);min-width:0;box-sizing:border-box}
.col[hidden]{display:none}
.col h2 a{color:inherit;text-decoration:none}
.col h2 a:hover{text-decoration:underline}
.col h2 p{color:inherit;text-decoration:none}
.col img{max-width:100%;height:auto}
.filter{display:flex;flex-wrap:wrap;gap:.5rem;margin:1rem 0 1.5rem}
.filter a{padding:.25rem .8rem;border:1px solid #888;border-radius:999px;text-decoration:none}
.filter a.active{background:#444;border-color:#444;color:#fff}
@media (max-width:700px){.col{flex-basis:100%}}
</style>

# Projects

These are some of the things I've been building and exploring. Have a look around and follow the links to dive deeper.

<nav class="filter" id="filter"></nav>

<div class="cols" markdown="1">

<div class="col" data-category="websites explorations" markdown="1">

## [The Shader Planetarium]({{ site.baseurl }}/projects/the-shader-planetarium)
[![The Shader Planetarium](https://raw.githubusercontent.com/JustRaika/Men5/refs/heads/main/abgabe/Bilder/Screenshot_01.png?raw=true)Description](https://justraika.github.io/Men5/dist/index.html)

</div>

<div class="col" data-category="websites explorations" markdown="1">

## [unknown life]({{ site.baseurl }}/projects/unknown-life)
[![unknown life](https://github.com/JanSchwegler/di-compp/blob/main/assets/images/image_001.png?raw=true)Description](https://janschwegler.github.io/di-compp/)

</div>

<div class="col" data-category="websites experiences" markdown="1">

## [Gattaca]({{ site.baseurl }}/projects/unknown)
[![Gattaca](https://github.com/JanSchwegler/di-dides-gattaca/blob/main/assets/files/stillframe-gattaca-02.png?raw=true)Description](https://janschwegler.github.io/di-dides-gattaca/)

</div>

<div class="col" data-category="experiences" markdown="1">

## [icebreaker]({{ site.baseurl }}/projects/icebreaker)
[![icebreaker](https://github.com/JanSchwegler/di-CO_128/blob/main/kurzdokumentation/Bilder/installation_07.jpg?raw=true)Description](https://janschwegler.github.io/di-CO_128/)

</div>

<div class="col" data-category="websites experiences" markdown="1">

## [Radiohead]({{ site.baseurl }}/projects/radiohead)
[![Radiohead](https://github.com/JanSchwegler/kiweb/blob/main/dokumentation/screenshots/sprint_2_02.png?raw=true)Description](https://janschwegler.github.io/kiweb/v2.2.2_radiohead/)

</div>

<div class="col" data-category="games" markdown="1">

## [Diamond Dive](https://redbasecap.itch.io/diamond-dive)
[Diamond Dive](https://redbasecap.itch.io/diamond-dive)

</div>

<div class="col" data-category="games" markdown="1">

## [Patched up](https://celestial-insomniac.itch.io/patched-up)
[![Patched up](https://img.itch.zone/aW1hZ2UvMzM0MDk1MC8yMDAyNTY1Ny5wbmc=/original/YuEJS0.png)Description](https://celestial-insomniac.itch.io/patched-up)

</div>

<div class="col" data-category="explorations websites" markdown="1">

## [Three.js](https://janschwegler.github.io/di-men3-three.js/dist/)
[![Three.js](https://github.com/JanSchwegler/di-men3-three.js/blob/main/_abgabe/bilder/screenshot_1.png?raw=true)Description](https://janschwegler.github.io/di-men3-three.js/dist/)

</div>

<div class="col" data-category="websites" markdown="1">

## [ECTS-Counter for HSLU](https://chromewebstore.google.com/detail/ects-counter-for-hslu/lejgamkhamgmfngdkighonmafpgemjeg)
[![Patched up](https://lh3.googleusercontent.com/ORgaOblkkhJnKr6Lfvergn7N2E0fiFi8nezFZBcBF43iLQtPFAyQ1gcZj8OqpGM9MQBId3KxQVimy1bFZdaKkAyYzQ=s800-w800-h500)Description](https://chromewebstore.google.com/detail/ects-counter-for-hslu/lejgamkhamgmfngdkighonmafpgemjeg)

</div>

<div class="col" data-category="websites" markdown="1">

## [3D Renders](#)
[MEN1 C4D Character / comgd / COMGX / VICOM](#)

</div>

<div class="col" data-category="websites" markdown="1">

## [Stupx (Rhino und so)](#)
[Stupx](#)

</div>

<div class="col" data-category="websites" markdown="1">

## [GGJ 2025](#)
[GGJ](#)

</div>

<div class="col" data-category="websites" markdown="1">

## [IUX](#)
[IUX](#)

</div>

<div class="col" data-category="websites" markdown="1">

## [Wearable Futures](#)
[Wearable Futures](#)

</div>

<div class="col" data-category="websites" markdown="1">

## [Project Babel](#)
[Project Babel](#)

</div>

<div class="col" data-category="featured games" markdown="1">

## [Fourcast]({{ site.baseurl }}/projects/fourcast)
[Fourcast](#)

</div>

</div>

<script>
const FILTERS = [
  {id: 'all',           label: 'All'},
  {id: 'featured',      label: 'Featured'},
  {id: 'games',         label: 'Games'},
  {id: 'experiences',   label: 'Experiences'},
  {id: 'websites',      label: 'Websites'},
  {id: 'explorations',  label: 'Explorations'}
];
const DEFAULT = 'featured';
const PREFIX = 'filter-';
const nav = document.getElementById('filter');
nav.innerHTML = FILTERS.map(f => '<a href="#' + PREFIX + f.id + '" data-id="' + f.id + '">' + f.label + '</a>').join('');
function apply() {
  const h = location.hash.replace('#' + PREFIX, '');
  const id = FILTERS.some(f => f.id === h) ? h : DEFAULT;
  try{sessionStorage.setItem('projects-filter', id)}catch(e){}
  document.querySelectorAll('.col').forEach(c => {
    const cats = (c.dataset.category || '').split(' ');
    c.hidden = !(id === 'all' || cats.includes(id));
  });
  nav.querySelectorAll('a').forEach(a => a.classList.toggle('active', a.dataset.id === id));
  try{sessionStorage.setItem('projects-list',JSON.stringify([...document.querySelectorAll('.col')].map(function(c){var a=c.querySelector('h2 a');return{url:a.pathname,title:a.textContent,cats:(c.dataset.category||'').split(' ')}})))}catch(e){}
}
window.addEventListener('hashchange', apply);
apply();
</script>