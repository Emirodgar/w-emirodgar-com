---
title: Google rastrea mi página con mucha frecuencia
description: 
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
date: 19/05/2021
date_modified: 25/12/2026
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
folder: seo
permalink: google-rastreo
primary_cluster: technical-seo

--- 

Uno de los aspectos cruciales para poder trabajar el SEO técnico es saber [identificar a GoogleBot](https://emirodgar.com/detectar-googlebot) y conocer en detalle cómo se comporta el robot de búsqueda de Google dentro de nuestra página.

Es importante conocer cuándo nos visitan los robots y qué rutas siguen dentro de nuestra web de tal forma que podamos optimizar sus caminos para favorecer la indexación de páginas/secciones con alto valor.

> También podemos [bloquear el acceso a robots](https://emirodgar.com/listado-robots-bloquear) que no nos interesen y que puedan consumir recursos en exceso.

## Rutas que siguen los robots de búsqueda

Como [ha confirmado Google](https://webmasters.googleblog.com/2017/01/what-crawl-budget-means-for-googlebot.html), el criterio principal de rastreo de sus robots se basa en la popularidad de las URLs:

> Las URL que son más populares en Internet tienden a rastrearse con mayor frecuencia para mantenerlas más frescas en nuestro índice.

Básicamente si tenemos un mejor enlazado interno y externo y se trata de contenido dinámico y actualizado, tendremos más posibilidades de que los robots nos rastreen con una mayor frecuencia.

## Si Google no lo visita con frecuencia, quizá no aporte valor

John Mueller hizo un comentario bastante interesante en Twitter. Si detectamos un contenido que no es visitado con frecuencia por Google, quizá es que no tiene suficiente valor y tendríamos que replantearnos optimizarlo o eliminarlo.

<blockquote class="twitter-tweet"><p lang="en" dir="ltr">Sure, that can happen. If we don&#39;t crawl then that often, usually that&#39;s a sign that we didn&#39;t think they were that important, which might help confirm that they were ok to remove.</p>&mdash; 🍌 John 🍌 (@JohnMu) <a href="https://twitter.com/JohnMu/status/1029701659335839744?ref_src=twsrc%5Etfw">August 15, 2018</a></blockquote> <script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>

Para páginas grandes con millones de páginas indexadas, optimizar el rastreo por parte de los robots de búsqueda -conocido como *crawl budget*- es crucial para garantizar que se rastrea e indexa el contenido que realmente aporta valor.

## Cómo descrubre Googlebot nuevas páginas

Hay varias formas de que Googlebot identifique y rastree las páginas de nuestro sitio:

 - Sigue un enlace interno o externo
 - Sigue un enlace desde un fichero Sitemap XML
 - Se envía a través de Google Search Console

## Qué hacer si Googlebot sobrecarga tu servidor

Que Google te rastree mucho suele ser buena señal, pero a veces se convierte en un problema de carga. Google lo trata en su guía para [solucionar problemas de rastreo](https://developers.google.com/search/docs/crawling-indexing/troubleshoot-crawling-errors?hl=es), y el procedimiento de emergencia es este:

1. **Confirma en los logs del servidor** que las peticiones vienen de verdad de Googlebot. Muchos bots se hacen pasar por él, así que [compruébalo antes de nada](https://emirodgar.com/detectar-googlebot).
2. **Devuelve temporalmente un 503 o un 429** a sus peticiones mientras el servidor está saturado. Google vuelve a probar esas URLs durante unos dos días.
3. **Deja de hacerlo en cuanto baje la frecuencia.** Este es el paso que más se olvida: si una URL devuelve 503 o 429 durante más de dos días, Google la quita del índice, y si dura varios días en todo el sitio puede reducir el rastreo de forma permanente.
4. **Vigila la capacidad del servidor** en las semanas siguientes.

Si el rastreador que te satura es AdsBot y no Googlebot, lo más probable es que tengas campañas de anuncios dinámicos de búsqueda: ese rastreo se repite cada tres semanas, y la solución pasa por acotar la segmentación de los anuncios o ampliar el servidor, no por tocar el SEO.

## Y si lo que pasa es que rastrea poco lo importante

El problema contrario es más habitual. Lo que recomienda Google, y lo que yo miraría en este orden:

- **El informe de Estadísticas de rastreo** de Search Console. Si los gráficos de disponibilidad del host superan la línea roja, Google quiere rastrear más de lo que tu servidor aguanta. La inspección de URLs lo indica con el aviso de "Carga de host superada".
- **Velocidad de respuesta y de renderizado.** Un servidor rápido permite rastrear más páginas, pero Google avisa de que no va a rastrear más si lo que aceleras es contenido de poca calidad. La velocidad ayuda al contenido que ya le interesa.
- **Cadenas de redirecciones largas**, que gastan rastreo.
- **Recursos grandes y prescindibles**, como imágenes decorativas, que puedes bloquear en `robots.txt`. Solo esos: si bloqueas lo que hace falta para entender la página, el remedio es peor, como explico en [bloquear JavaScript y CSS](https://emirodgar.com/bloquear-indexacion-js-css).
- **Las cabeceras `If-Modified-Since` e `If-None-Match`.** Google las admite, aunque no las envía en todos los rastreos. Responder un `304` cuando la página no ha cambiado ahorra trabajo a los dos.

Y si el servidor va sobrado y aun así las URLs importantes se rastrean tarde, Google sugiere ampliar la capacidad durante un mes y comprobar si sube el número de peticiones. Si no sube, el problema no era el servidor, sino el valor que Google ve en esas páginas, que es lo que decía Mueller más arriba.

*Este artículo forma parte de la guía [SEO técnico, guías y checklist](https://emirodgar.com/seo-tecnico).*

<!--stackedit_data:
eyJoaXN0b3J5IjpbLTUzODk1NTg4MCwxOTM0NDQ3MTQ3LC0zND
EzNzU4NzcsMTg0NDMxNDA5MF19
-->