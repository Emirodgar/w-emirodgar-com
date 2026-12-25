---
title: Artículos sobre GEO y búsqueda con IA
description: Índice de todos mis artículos sobre GEO, AEO y búsqueda con IA, ordenados por tema. Fundamentos, citabilidad, plataformas, medición y marca.
lang: es_ES
layout: emirodgar_post
author: Emirodgar
image: https://emirodgar.com/cdn/images/og/marketing-digital.png
permalink: publicaciones-geo

---

Este es el índice de todo lo que he publicado sobre visibilidad en buscadores y asistentes de IA. Si quieres entender el concepto desde cero, empieza por la guía [qué es GEO](https://emirodgar.com/que-es-geo). Si buscas ayuda para tu empresa, aquí tienes mi trabajo como [consultor GEO](https://emirodgar.com/consultor-geo).

## Fundamentos

* [Qué es GEO, guía de referencia](https://emirodgar.com/que-es-geo)
* [El SEO en la era de la IA](https://emirodgar.com/seo-inteligencia-artificial)
* [Cómo optimizar para AEO y aparecer en ChatGPT](https://emirodgar.com/como-optimizar-para-aeo-y-aparecer-en-chatgpt)
* [Qué es una entidad](https://emirodgar.com/entidades-seo-geo)

## Recuperación y citabilidad

* [Ingeniería de relevancia](https://emirodgar.com/ingenieria-relevancia)
* [Contenido citable y query fan-out](https://emirodgar.com/contenido-citable-query-fan-out)
* [Embeddings y SEO](https://emirodgar.com/embeddings-seo)
* [Auditoría de citabilidad](https://emirodgar.com/auditoria-citabilidad)

## Plataformas

* [Google AI Mode](https://emirodgar.com/google-ai-mode-seo)
* [AI Overviews](https://emirodgar.com/ai-overviews-google-publishers)
* [De dónde saca ChatGPT la información](https://emirodgar.com/de-donde-saca-chatgpt-la-informacion)
* [Perplexity](https://emirodgar.com/seo-perplexity)

## Medir y probar

* [Medir la visibilidad en IA](https://emirodgar.com/medir-visibilidad-ia)
* [GEO deja de adivinar y empieza a probar](https://emirodgar.com/geo-empieza-a-probar)
* [Informe de IA en Search Console](https://emirodgar.com/informe-ia-generativa-search-console)

## Marca y sectores

* [Proteger tu marca en la IA](https://emirodgar.com/proteccion-marca-ia)
* [GEO para hoteles](https://emirodgar.com/geo-hoteles-turismo)
* [GEO para ecommerce](https://emirodgar.com/geo-ecommerce)

## Todos los artículos

<ul>
{% for page in site.pages %}
{% if page.title != null  %}
	{% if page.folder== "geo" %}
	  <li><a href="{{ page.url }}">{{ page.title }}</a></li>
	{% endif %}
{% endif %}
{% endfor %}
</ul>
