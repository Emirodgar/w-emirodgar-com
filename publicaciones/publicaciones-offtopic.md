---
title: Archivo personal
description: Textos personales de Emilio Rodríguez. Libros, viajes, opinión y tecnología de consumo, fuera de mi trabajo en SEO e IA.
lang: es_ES
layout: emirodgar_post
author: Emirodgar
image: https://emirodgar.com/cdn/images/og/marketing-digital.png
permalink: publicaciones-offtopic

---

Aquí guardo lo que he escrito fuera del trabajo: libros, viajes, opiniones y algún problema con el móvil. Si buscas SEO, IA o analítica, ve a [publicaciones](https://emirodgar.com/publicaciones).

Hay textos con bastantes años. Los conservo como los escribí, así que mira la fecha antes de fiarte de un precio o de un programa.

## Sobre mí

* [Por qué estudié Ingeniería Informática](https://emirodgar.com/ingeniero-informatico)
* [Libros que recomiendo](https://emirodgar.com/libros-recomendados). Con nota y la frase que me guardé de cada uno
* [Mi currículum en versión Star Wars](https://emirodgar.com/cv-starwars/)
* [CrossFit en Salamanca](https://emirodgar.com/crossfit-salamanca)

## Opinión

* [Todo son bulos](https://emirodgar.com/todo-son-bulos)
* [¿Coche eléctrico o de combustión?](https://emirodgar.com/coches-electricos-combustion). Escrito en 2023
* [Frases cortantes para que no te molesten](https://emirodgar.com/frases-cortantes-para-que-no-te-molesten)

## Viajes y curiosidades

* [Valle del Jerte y Garganta de los Infiernos](https://emirodgar.com/valle-del-jerte)
* [Predecir el impacto de un asteroide](https://emirodgar.com/predecir-impacto-de-asteroide-en-la-tierra)

## Tecnología de andar por casa

* [Las mejores newsletters en Substack](https://emirodgar.com/mejores-newsletter-substack)
* [Quitar la publicidad en Forocoches](https://emirodgar.com/quitar-publicidad-web)
* [Privacidad en Windows con Blackbird](https://emirodgar.com/controla-la-privacidad-en-windows-con-blackbird)
* [Guía para comprar un móvil](https://emirodgar.com/telefono-movil). De 2020
* [Problemas de batería del Xiaomi Mi 9T](https://emirodgar.com/xiaomi-mi-9t-problemas). De 2021
* [Encontrar trabajo por Internet](https://emirodgar.com/encontrar-trabajo)

## De otro momento

* [Coronavirus en Salamanca, marzo de 2020](https://emirodgar.com/coronavirus-salamanca). Información sin vigencia

## Listado completo

<ul>
{% for page in site.pages %}{% if page.title != null and page.folder == "offtopic" %}<li><a href="{{ page.url }}">{{ page.title }}</a></li>
{% endif %}{% endfor %}
</ul>
