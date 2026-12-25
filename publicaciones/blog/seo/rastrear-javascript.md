---
title: Cómo rastrear e indexar páginas con JavaScript para mejorar el SEO
description: 
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
author: Emirodgar
sitemap: 1
feed: 1
folder: seo
date: 27/01/2022
date_modified: 25/12/2026
lang: es_ES
layout: emirodgar_post
permalink: rastrear-javascript
primary_cluster: technical-seo

--- 

Históricamente, los robots de los motores de búsqueda, como [Googlebot](https://emirodgar.com/detectar-googlebot), no rastreaban ni indexaban el contenido creado de forma dinámica con JavaScript y solo podían ver lo que había en el código fuente HTML estático.

Sin embargo, con la evolución del desarrollo web y la aparición de tecnologías y frameworks que permiten crear aplicaciones de una sola página (SPA) como Angular, React o Vue.JS, esto cambió. Los motores de búsqueda evolucionaron y se adaptaron para poder rastrear e indexar este tipo de tecnologías. Google se olvidó de su antiguo esquema de rastreo basado AJAX, y ahora **renderiza una página web como lo haría cualquier navegador moderno**. De hecho, lanzaron el contepto de [evergreen Googlebot](https://developers.google.com/search/blog/2019/05/the-new-evergreen-googlebot) para hacer referencia a que su robot de búsqueda estaría siempre actualizado, al igual que los navegadores de los usuarios.

## ¿Cómo podemos ayudar a los buscadores a renderizar y rastrear páginas en JavaScript?

Si nuestra página utiliza JavaScript para generar su presentación final, lo que ocurrirá es que en algún punto el navegador que estamos usando tendrá que ejecutar dicho código JavaScript para obtener dicha versión final. Existen muchos navegador y muchos robots de búsqueda por lo que garantizar que el resultado final sea el mismo para todos ellos puede ser ambicioso.

Este proceso por el cuál la parte final que está accediendo a la web (navegador o robot) ejecuta y renderiza el JavaScript se denomina **Client Side Rendering** CSR o renderizado del lado del cliente.

Existe otro proceso que es al contrario, en lugar de permitir al cliente final realizar el renderizado, éste se realiza en el servidor y luego se envía al cliente final (navegador o robot). De esta forma garantizamos que todos reciben la misma versión (y que está exenta de fallos). Este proceso se denomina **Server Side Rendering** (SSR) o renderizado del lado del servidor.

## ¿Ventajas o inconvenientes del CSR o SSR?

Lo ideal para asegurar un buen funcionamiento a nivel [SEO](https://emirodgar.com/que-es-el-seo) sería que nuestra página ofrezca un SSR (renderizado a nivel de servidor) ya que de esta forma nos aseguramos que todos los robots de búsqueda reciben la misma versión -correcta y funcional- de nuestra página.

**¿Cuál es el problema del SSR?** exije un sobre esfuerzo a nuestro servidor ya que por cada URL/petición necesita generar el renderizado antes de enviárselo al navegador que ha hecho la peticón. Un CSR delega ese renderizado en el navegador del cliente por lo que es una tarea menos que debemos soportar.

En algunos casos no es posible utilizar un SSR por lo que se recomienda hacer un pre-renderizado. Una de las herramientas más conocidas para implementar esta tecnología en nuestro sitio web es https://prerender.io/.

Esto es especialmente relevante ahora que la mayoría de rastreadores de IA (GPTBot, ClaudeBot, PerplexityBot) no ejecutan JavaScript: te cuento qué bots lo renderizan y cuáles no en [CSR vs SSR: qué rastreadores ven tu JavaScript](https://emirodgar.com/csr-vs-ssr-rastreadores-javascript).

## El proceso de Googlebot

Como hemos comentado antes, **Googlebot es evergreen** por lo que siempre dispondrá de la versión más actualizada de Chromium y generará el mismo resultado que la versión de cualquier navegador que utilice esta tecnología (Chrome, Vivaldi, Brave, Opera, Iridium, Edge, etc). 

El proceso que seguirá será el siguiente:

 1. **Rastrear**: para identificar todas las URLs de un sitio. Se apoyará en el sitemap XML y el enlazado, tanto interno como externo.
 2. **Renderizar**: aquí entra en juego la importancia del SSR (donde no tendrá que hacer nada) o del CSR (donde trendrá que ejecutar el JavaScript de la página para obtener la versión final renderizada de la misma.
 3. **Indexar**: una vez que disponga de la versión final de la página, podrá determinar su indexación y posterior posicionamiento dentro de su índice.

Este mismo problema de renderizado no solo afecta a Google: herramientas como CrazyEgg [también pueden fallar al no ver contenido dinámico](https://emirodgar.com/crazyegg-problema-renderizado) si dependen de CSR.

Google utiliza la siguiente imagen para mostrarnos el proceso seguido para rastrear, renderizar e indexar una URL.

![Google proceso rastreo indexación renderizado](https://i.imgur.com/rX52CEk.png){:class="img-responsive"}

El esquema final de trabajo que realiza Googlebot será el siguiente:

 1. Googlebot identifica las URLs que quiere rastrear y las almacena en un listado. Podemos llamarlo **listado de rastreo**.
 2. Poco a poco va accediendo a las URLs previamente almacenadas en el listado de rastreo haciendo uso del *crawl budget* que tengamos asociado a nuestro dominio. Dependiendo de ese tiempo que tenemos asignado el proceso puede llevar horas o incluso días.
 3. El robot analiza el HTML de cada URL solicitada en busca de nuevos enlaces. Si los encuentra, los añade,a mayores de los que hubiera, en el listado de rastreo.
 4. Aquellas URLs que ya han sido analizadas en el punto anterior son llevadas al **listado de renderizado**.
 5. Poco a poco Googlebot irá accediendo a las URLs del listado de renderizado para ejecutar el código JavaScript y obtener así la versión final de cada una de ellas.
 6. El resultado final obtenido en el punto anterior será enviado a su íncide para que pueda ser indexado posicionado en las futuras búsquedas.

El punto 3 tiene una consecuencia práctica: Googlebot descubre las URLs nuevas por los enlaces `<a href>` del HTML. Si una [paginación](https://emirodgar.com/paginacion-listados-buenas-practicas-seo) o un menú depende de eventos JavaScript en lugar de enlaces reales, esas páginas no entran en el listado de rastreo.

*Este artículo forma parte de la guía [SEO técnico, guías y checklist](https://emirodgar.com/seo-tecnico).*

<!--stackedit_data:
eyJoaXN0b3J5IjpbMzIzNTMyODQzLDE0MjExOTc0NywtMTA5Mz
cwMzcxNF19
-->