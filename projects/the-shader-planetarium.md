---
title: The Shader Planetarium
---

[← Projects]({{ site.baseurl }}/projects/#filter-featured){: .back}

# The Shader Planetarium
A deep dive into the foundations of shader programming with GLSL and SDFs.

![Description](HERO-IMAGE-LINK)  
09.2025 – 01.2026 / Solo-Project / Design & Code  
`GLSL` `three.js` `vite`


## [Website](https://justraika.github.io/Men5/)  
[Documentation and Snippets](https://github.com/JustRaika/Men5/wiki)  
[Repository](https://github.com/JustRaika/Men5)

## Idea
I wanted to learn the fundamentals of shader programming in plain code, with none of the helpers a game engine provides. I goal was to explore the technical possibilities of shaders, understand how they work under the hood and learn how to keep them fast and efficient.

## Highlights
- Drawing with pure math
- Reusable noise and utility functions
- Raymarching with signed distance fields (SDFs)

## Process
**Challenge:** What was difficult?
**Approach:** How did you solve it?
**Learning:** What do you take away?

## Gallery
![Description](IMAGE-LINK)
*One-line caption*

![Description](IMAGE-LINK)
*One-line caption*

## Credits
Music: Name · Assets: Name

---
[← Projects]({{ site.baseurl }}/projects/#filter-featured){: .back}

<nav id="pn">Titel</nav>
<script>
try{var f=sessionStorage.getItem('projects-filter')||'featured';var all=JSON.parse(sessionStorage.getItem('projects-list')||'[]');var n=function(p){return p.replace(/\.html$|\/$/g,'')};var list=all.filter(function(p){return f==='all'||p.cats.indexOf(f)>-1});var i=list.findIndex(function(p){return n(p.url)===n(location.pathname)});if(i>-1&&list.length>1){var a=list[(i-1+list.length)%list.length],b=list[(i+1)%list.length];document.getElementById('pn').innerHTML='<a href="'+a.url+'">← '+a.title+'</a> | <a href="'+b.url+'">'+b.title+' →</a>'}}catch(e){}
console.log(all);
</script>

<script>
try{var f=sessionStorage.getItem('projects-filter');if(f)document.querySelectorAll('a.back').forEach(function(a){a.href='{{ site.baseurl }}/projects/#filter-'+f})}catch(e){}
</script>