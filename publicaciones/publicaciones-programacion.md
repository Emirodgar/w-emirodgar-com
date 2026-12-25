---
title: Programación y recursos técnicos
description: Artículos de programación, DevTools, agentes de IA, Jekyll, JavaScript, CSS y Python, con lo que uso en SEO técnico.
lang: es_ES
layout: emirodgar_post
author: Emirodgar
image: https://emirodgar.com/cdn/images/og/marketing-digital.png
permalink: publicaciones-programacion

---

Aquí reúno los artículos de programación, automatización y desarrollo web, agrupados por lo que resuelven.

Si llegas por algo de posicionamiento, empieza por la guía de [SEO técnico](https://emirodgar.com/seo-tecnico).

## Rastreo, rendimiento y SEO técnico

* [Automatizar Lighthouse para muchas páginas](https://emirodgar.com/automatizar-analisis-lighthouse)
* [Cargar imágenes bajo demanda](https://emirodgar.com/lazy-load-carga-bajo-demanda-imagenes)
* [Usar WebP cuando el navegador no lo admite](https://emirodgar.com/webp-compatibilidad)
* [Error de formato en el sitemap XML](https://emirodgar.com/error-formato-sitemap-xml)
* [Bloquear el acceso por país](https://emirodgar.com/bloquear-acceso-pais)
* [Rastrear e indexar JavaScript](https://emirodgar.com/rastrear-javascript)
* [CSR o SSR, qué rastreadores ven tu JavaScript](https://emirodgar.com/csr-vs-ssr-rastreadores-javascript)
* [Software que uso como consultor SEO](https://emirodgar.com/software-recomendado-seo)

## Chrome y DevTools

* [Trucos para la consola de Chrome](https://emirodgar.com/consola-devtools-chrome)
* [Qué se aprende en la pestaña Network](https://emirodgar.com/network-devtools-google-chatgpt)
* [Cambiar el User Agent](https://emirodgar.com/cambiar-user-agent-chrome)
* [Comprobar desde la consola si hay GA4](https://emirodgar.com/comprobar-ga4-instalado-consola)
* [Cookies SameSite](https://emirodgar.com/cookies-samesite)

## IA, agentes y automatización

* [Crear un asistente de conocimiento con RAG](https://emirodgar.com/crear-asistente-conocimiento-ia-rag/)
* [Montar un agente de IA para SEO](https://emirodgar.com/agente-seo-claude)
* [Qué es el protocolo MCP](https://emirodgar.com/que-es-mcp)
* [El servidor MCP de Safari](https://emirodgar.com/safari-servidor-mcp-seo-cwv)
* [Kiro, el IDE de Amazon](https://emirodgar.com/kiro-ide-amazon-revolucion-programacion)
* [Similitud semántica, con código en Python](https://emirodgar.com/similitud-semantica-seo)

## Jekyll

El generador con el que está hecha esta web.

* [Optimización SEO en Jekyll](https://emirodgar.com/optimizacion-seo-jekyll)
* [Redirecciones](https://emirodgar.com/redirecciones-seo-jekyll)
* [Fecha de publicación y actualización](https://emirodgar.com/fecha-publicacion-jekyll)
* [Colorear el código](https://emirodgar.com/colorear-codigo-jekyll)

## JavaScript

* [Validadores](https://emirodgar.com/validadores-javascript)
* [Validar fechas](https://emirodgar.com/funcion-javascript-para-validar-fechas)
* [Obtener el año actual](https://emirodgar.com/funcion-fecha-ano-javascript)
* [Pasar un texto a minúsculas con inicial mayúscula](https://emirodgar.com/funcion-javascript-cadena-minusculas)
* [Detectar AMP](https://emirodgar.com/javascript-detectar-amp)
* [Crear una Progressive Web App](https://emirodgar.com/como-crear-una-progressive-web-app)

## CSS

* [Modo oscuro](https://emirodgar.com/crear-modo-oscuro-web)
* [Centrar una imagen](https://emirodgar.com/centrar-imagen-css)
* [Imágenes del mismo tamaño](https://emirodgar.com/imagenes-tamano-css)
* [Desplazar un enlace interno](https://emirodgar.com/anchor-links-desplazado-css)
* [Descomprimir CSS](https://emirodgar.com/descomprimir-css-comprimido)

## Python, Java y bases de datos

* [Instalar Python 3](https://emirodgar.com/instalar-python)
* [Script para dejar de seguir en Twitter](https://emirodgar.com/script-python-twitter-unfollow). De 2022
* [De int a String en Java](https://emirodgar.com/pasar-de-int-a-string-y-de-string-a-int-en-java)
* [Conectar a MySQL en remoto](https://emirodgar.com/conectar-a-una-base-de-datos-mysql-en-remoto)

## Listado completo

<ul>
{% for page in site.pages %}{% if page.title != null and page.folder == "programacion" %}<li><a href="{{ page.url }}">{{ page.title }}</a></li>
{% endif %}{% endfor %}
</ul>
