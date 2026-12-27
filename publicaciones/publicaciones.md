---
title: Publicaciones
description: Listado de publicaciones sobre SEO, IA aplicada y transformación digital
lang: es_ES
layout: emirodgar_post
author: Emirodgar
image: https://emirodgar.com/cdn/images/og/marketing-digital.png
permalink: publicaciones

---

Listado de publicaciones sobre SEO, IA aplicada y transformación digital


<nav class="pub-categorias" aria-label="Categorías de publicaciones">
  <span class="pub-categorias__label"><b>Explora por tema</b>:</span>
  <ul class="pub-categorias__lista">
    <li><a href="https://emirodgar.com/publicaciones-seo">SEO Técnico</a></li>
    <li><a href="https://emirodgar.com/publicaciones-analitica">Analítica &amp; Datos</a></li>
    <li><a href="https://emirodgar.com/publicaciones-ia">IA &amp; Agentes</a></li>
    <li><a href="https://emirodgar.com/publicaciones-geo">GEO &amp; Búsqueda con IA</a></li>
    <li><a href="https://emirodgar.com/publicaciones-programacion">Recursos Técnicos</a></li>
	  <li><a href="https://emirodgar.com/publicaciones-marketing">Marketing</a></li>
	  <li><a href="https://emirodgar.com/publicaciones-estrategicas">Estratégicos</a></li>
	  <li><a href="https://emirodgar.com/publicaciones-offtopic">Archivo personal</a></li>
  </ul>
</nav>

<h2 id="todas-las-publicaciones">Todas las publicaciones</h2>

Busca por título o categoría, o consulta la lista completa ordenada por fecha, de más reciente a más antigua.

<div class="pl-search-wrap">
  <input type="search" id="pl-search-input" class="pl-search-input" placeholder="Buscar por título o categoría..." aria-label="Buscar publicaciones" autocomplete="off">
  <div id="pl-count" class="pl-count"></div>
</div>

<div class="pl-table-wrap">
<table class="pl-table">
  <thead>
    <tr><th>Categoría</th><th>Título</th><th>Fecha</th></tr>
  </thead>
  <tbody id="pl-table-body">
{% for page in site.pages %}{% if page.title != null and page.date != null and page.folder == "seo" %}    <tr data-cat="SEO" data-date="{{ page.date }}" data-modified="{{ page.date_modified }}"><td class="pl-col-cat"><span class="pl-badge-cat">SEO</span></td><td class="pl-col-title"><a href="{{ page.url }}">{{ page.title }}</a></td><td class="pl-col-date">{{ page.date }}</td></tr>
{% endif %}{% endfor %}
{% for page in site.pages %}{% if page.title != null and page.date != null and page.folder == "analitica" %}    <tr data-cat="Analítica" data-date="{{ page.date }}" data-modified="{{ page.date_modified }}"><td class="pl-col-cat"><span class="pl-badge-cat">Analítica</span></td><td class="pl-col-title"><a href="{{ page.url }}">{{ page.title }}</a></td><td class="pl-col-date">{{ page.date }}</td></tr>
{% endif %}{% endfor %}
{% for page in site.pages %}{% if page.title != null and page.date != null and page.folder == "ia" %}    <tr data-cat="IA" data-date="{{ page.date }}" data-modified="{{ page.date_modified }}"><td class="pl-col-cat"><span class="pl-badge-cat">IA</span></td><td class="pl-col-title"><a href="{{ page.url }}">{{ page.title }}</a></td><td class="pl-col-date">{{ page.date }}</td></tr>
{% endif %}{% endfor %}
{% for page in site.pages %}{% if page.title != null and page.date != null and page.folder == "geo" %}    <tr data-cat="GEO" data-date="{{ page.date }}" data-modified="{{ page.date_modified }}"><td class="pl-col-cat"><span class="pl-badge-cat">GEO</span></td><td class="pl-col-title"><a href="{{ page.url }}">{{ page.title }}</a></td><td class="pl-col-date">{{ page.date }}</td></tr>
{% endif %}{% endfor %}
{% for page in site.pages %}{% if page.title != null and page.date != null and page.folder == "programacion" %}    <tr data-cat="Programación" data-date="{{ page.date }}" data-modified="{{ page.date_modified }}"><td class="pl-col-cat"><span class="pl-badge-cat">Programación</span></td><td class="pl-col-title"><a href="{{ page.url }}">{{ page.title }}</a></td><td class="pl-col-date">{{ page.date }}</td></tr>
{% endif %}{% endfor %}
{% for page in site.pages %}{% if page.title != null and page.date != null and page.folder == "marketing" %}    <tr data-cat="Marketing" data-date="{{ page.date }}" data-modified="{{ page.date_modified }}"><td class="pl-col-cat"><span class="pl-badge-cat">Marketing</span></td><td class="pl-col-title"><a href="{{ page.url }}">{{ page.title }}</a></td><td class="pl-col-date">{{ page.date }}</td></tr>
{% endif %}{% endfor %}
{% for page in site.pages %}{% if page.title != null and page.date != null and page.folder == "estrategicos" %}    <tr data-cat="Estratégicos" data-date="{{ page.date }}" data-modified="{{ page.date_modified }}"><td class="pl-col-cat"><span class="pl-badge-cat">Estratégicos</span></td><td class="pl-col-title"><a href="{{ page.url }}">{{ page.title }}</a></td><td class="pl-col-date">{{ page.date }}</td></tr>
{% endif %}{% endfor %}
  </tbody>
</table>
</div>

<p id="pl-no-results" class="pl-no-results" style="display:none;">No se han encontrado publicaciones con ese criterio de búsqueda.</p>

<style>
.pub-categorias { margin: 0 0 40px; }
.pub-categorias__label { display: block; margin-bottom: 12px; }
.texto .pub-categorias__lista { display: flex; flex-wrap: wrap; gap: 8px; margin: 0; }
.texto .pub-categorias__lista li { margin: 0; padding: 0; }
.texto .pub-categorias__lista li::before { content: none; }
.texto .pub-categorias__lista a { display: inline-block; padding: 9px 18px; border-radius: 60px; background: var(--gris); font-size: 16px; line-height: 1.4; text-decoration: none; transition: background .2s; }
.texto .pub-categorias__lista a:hover { background: var(--gris-2); color: var(--tinta); }

.pl-search-wrap { position: sticky; top: 72px; z-index: 5; padding: 14px 0 12px; background: var(--fondo); }
.pl-search-input { width: 100%; padding: 16px 22px; border: 1px solid transparent; border-radius: 12px; background: var(--gris); color: var(--tinta); font: inherit; font-size: 16px; }
.pl-search-input::placeholder { color: var(--suave); opacity: 1; }
.pl-search-input:focus { outline: none; border-color: var(--tinta); background: var(--fondo); }
.pl-count { margin-top: 10px; color: var(--suave); font-size: 14px; }

.texto .pl-table { display: table; margin: 8px 0 0; }
.texto .pl-table th, .texto .pl-table td { min-width: 0; padding: 14px 12px 14px 0; border: 0; border-bottom: 1px solid var(--linea); background: none; }
.texto .pl-table th { color: var(--suave); font-size: 14px; font-weight: 500; }
.texto .pl-table .pl-col-date { width: 150px; padding-right: 0; color: var(--suave); font-size: 14px; text-align: right; white-space: nowrap; }
.pl-table th:last-child { text-align: right; }
.pl-col-cat { width: 150px; }
.texto .pl-col-title a { font-weight: 500; text-decoration-color: transparent; }
.texto .pl-col-title a:hover { color: var(--tinta); text-decoration-color: var(--rosa); }
.pl-badge-cat { display: inline-block; padding: 4px 12px; border-radius: 60px; background: var(--gris); color: var(--tinta); font-size: 13px; font-weight: 500; white-space: nowrap; }
.pl-no-results { padding: 24px 0; color: var(--suave); }

@media (max-width: 700px) {
  .pl-table thead { display: none; }
  .texto .pl-table, .pl-table tbody, .pl-table tr, .texto .pl-table td { display: block; width: auto; }
  .pl-table tr { padding: 16px 0; border-bottom: 1px solid var(--linea); }
  .texto .pl-table td { padding: 3px 0; border: 0; }
  .texto .pl-table .pl-col-date { width: auto; text-align: left; }
}
</style>

<script>
(function () {
  var MESES = ['ene', 'feb', 'mar', 'abr', 'may', 'jun', 'jul', 'ago', 'sep', 'oct', 'nov', 'dic'];

  function parseDate(str) {
    if (!str) { return null; }
    var parts = str.split(/[-\/]/);
    if (parts.length !== 3) { return null; }
    var d = parseInt(parts[0], 10), m = parseInt(parts[1], 10), y = parseInt(parts[2], 10);
    if (!d || !m || !y) { return null; }
    var date = new Date(y, m - 1, d);
    return isNaN(date.getTime()) ? null : date;
  }

  function formatDate(date) {
    return date.getDate() + ' ' + MESES[date.getMonth()] + ' ' + date.getFullYear();
  }

  function normalize(str) {
    return (str || '').toLowerCase().normalize('NFD').replace(/[̀-ͯ]/g, '');
  }

  var tbody = document.getElementById('pl-table-body');
  var rows = tbody ? Array.prototype.slice.call(tbody.querySelectorAll('tr')) : [];
  if (!rows.length) { return; }

  var items = rows.map(function (tr) {
    var published = parseDate(tr.getAttribute('data-date'));
    var modified = parseDate(tr.getAttribute('data-modified'));
    var updated = !!(modified && published && modified.getTime() > published.getTime());
    return {
      tr: tr,
      cat: tr.getAttribute('data-cat'),
      published: published,
      latestDate: updated ? modified : published,
      updated: updated
    };
  }).filter(function (it) { return it.published; });

  // Reordena las filas ya renderizadas por fecha descendente (última publicación o modificación primero)
  var ordered = items.slice().sort(function (a, b) { return b.latestDate - a.latestDate; });
  ordered.forEach(function (it) {
    it.tr.querySelector('.pl-col-date').textContent = formatDate(it.latestDate) + (it.updated ? ' (act.)' : '');
    tbody.appendChild(it.tr);
  });

  // Buscador en vivo
  var input = document.getElementById('pl-search-input');
  var counter = document.getElementById('pl-count');
  var noResults = document.getElementById('pl-no-results');
  var total = ordered.length;

  function updateCount(n) {
    if (counter) { counter.textContent = n + ' de ' + total + ' publicaciones'; }
  }
  updateCount(total);

  if (input) {
    input.addEventListener('input', function () {
      var q = normalize(input.value.trim());
      var visible = 0;
      ordered.forEach(function (it) {
        var match = !q || normalize(it.tr.textContent).indexOf(q) !== -1;
        it.tr.style.display = match ? '' : 'none';
        if (match) { visible++; }
      });
      updateCount(visible);
      if (noResults) { noResults.style.display = visible === 0 ? '' : 'none'; }
    });
  }
})();
</script>



<!--stackedit_data:
eyJoaXN0b3J5IjpbMjA1MzgxMDQ3OCwtMjk1MDM4NTQzLDIwOD
M3NzE3NTcsMTE0OTE5ODMxLC02NDMxNzkxMThdfQ==
-->
