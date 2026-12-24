---
title: unknows life
---

<style>
.meta thead{display:none}
</style>

[← Projects]({{ site.baseurl }}/projects/#filter-featured){: .back}

# unknows life
A deep dive into the foundations of shader programming with GLSL and SDFs.

![Description](HERO-IMAGE-LINK)

|   |   |
|---|---|
| **Year**   | 09.2025 – 01.2026 |
| **Medium** | Website |
| **Team**   | Solo project |
| **Role**   | Design & Code |
| **Tools**  | `GLSL` `three.js` `vite` |
{: .meta}

## [Website](https://justraika.github.io/Men5/)  
[Documentation and Snippets](https://github.com/JustRaika/Men5/wiki)  
[Repository](https://github.com/JustRaika/Men5)

## Idea
I wanted to learn the fundamentals of shader programming in plain code, with none of the helpers a game engine provides. I goal was to explore the technical possibilities of shaders, understand how they work under the hood and learn how to keep them fast and efficient.

## Process
1. Drawing with pure math
2. Reusable noise and utility functions
3. Raymarching with signed distance fields (SDFs)

## Learnings
Learnings

## Gallery
![Description](IMAGE-LINK)
*One-line caption*

![Description](IMAGE-LINK)
*One-line caption*

## The Team
The process and reflections shown here are my personal view of my part in this project.

Me (Jan Schwegler):  
Name:

---
[← Projects]({{ site.baseurl }}/projects/#filter-featured){: #back-bottom .back}

<nav id="pn"></nav>

<script>
try{var f=sessionStorage.getItem('projects-filter')||'featured';var all=JSON.parse(sessionStorage.getItem('projects-list')||'[]');var n=function(p){return p.replace(/\.html$|\/$/g,'')};var list=all.filter(function(p){return f==='all'||p.cats.indexOf(f)>-1});var i=list.findIndex(function(p){return n(p.url)===n(location.pathname)});if(i>-1&&list.length>1){var a=list[(i-1+list.length)%list.length],b=list[(i+1)%list.length];document.getElementById('pn').innerHTML='<a href="'+a.url+'">← Previous: '+a.title+'</a> | <a href="'+b.url+'">Next: '+b.title+' →</a>';var t=document.getElementById('back-bottom');if(t)t.remove()}}catch(e){}

try{var f=sessionStorage.getItem('projects-filter');if(f)document.querySelectorAll('a.back').forEach(function(a){a.href='{{ site.baseurl }}/projects#filter-'+f})}catch(e){}
</script>