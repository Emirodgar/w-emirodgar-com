---
title: ¿Cómo aparecer en las Top Stories o noticias destacadas de Google?
description: Google ha cambiado por completo cómo se accede a Top Stories y al Google News Publisher Center. Ya no hay alta manual, ni AMP, ni feeds RSS. Te cuento qué aplica de verdad en 2026.
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
date: 27/01/2022
date_modified: 25/12/2026
folder: seo
permalink: top-stories
primary_cluster: media

--- 

Google dispone de un resultado específico para mostrar, de forma destacada, artículos de actualidad que considere relevantes para la búsqueda que el usuario está realizando. Aquí no sólo aparecerán noticias de medios de comunicación (periódicos online) sino que también podrán aparecer artículos de páginas especializadas o blogs.

> **Aviso de actualización (septiembre 2026)**: este artículo original recomendaba darte de alta manualmente en Publisher Center, subir un feed RSS y tener versión AMP. Los tres requisitos han desaparecido. Te explico qué aplica de verdad ahora mismo.

## ¿Cómo aparecer en las Top Stories?

Lo más importante sigue siendo generar contenidos con una frecuencia estable y de calidad alta (es decir, que los usuarios que nos visitan desde Google no reboten con frecuencia), pero el proceso para conseguirlo ha cambiado de raíz:

-   **Ya no hay alta manual.** Desde octubre de 2025, [Google News no acepta solicitudes manuales](https://support.google.com/news/publisher-center/answer/9607026): la inclusión es automática, en base al rastreo del sitio y a si el contenido cumple las [políticas de contenido de Google News](https://support.google.com/news/publisher-center/answer/6204050). No hay "esperar la aprobación", hay cumplir las políticas.
-   **El feed RSS enviado desde Publisher Center ya no se usa.** Google lo anunció en 2025. Si lo tenías configurado ahí, puedes dejarlo, pero no aporta nada a tu visibilidad.
-   **[AMP](https://emirodgar.com/amp) no es necesario.** Dejó de ser un requisito para Top Stories en junio de 2021, y desde mayo de 2023 las páginas AMP y no-AMP posicionan exactamente igual en el carrusel. Si aún mantienes AMP solo por esto, ya no hace falta.
-   **Los datos estructurados siguen siendo clave.** Incluye `NewsArticle` o `Article` (según corresponda) para que Google entienda el contenido y pueda mostrarlo enriquecido.
-   **Las [Core Web Vitals](https://emirodgar.com/core-web-vitals-problemas) han sustituido a AMP como filtro de rendimiento.** Una web lenta o con mala experiencia de usuario sigue jugando en tu contra, solo que ahora se mide directamente sobre tu web real, no sobre una versión AMP paralela.

¿Qué papel le queda entonces a **[Publisher Center](https://publishercenter.google.com/publications)**? Ya no es una puerta de entrada, es una herramienta de gestión: sirve para personalizar cómo se muestra tu marca (logo, secciones), enviar tu sitemap de noticias y consultar el estado de tu contenido ya indexado.

## ¿Qué hacer si somos un medio de comunicación?

En el caso de los periódicos online -donde existe una gran frecuencia de publicación- se recomienda, a mayores de lo anterior, disponer de un sitemap XML específico que envíes a través de Publisher Center, con los siguientes requisitos:

-   Tener un máximo de 1000 URLs por sitemap.
-   Sólo URLs de artículos con un máximo de 48 horas de antigüedad.
-   Se tienen que actualizar a medida que se crean nuevas noticias.
-   Añadir los campos `<news:title>`,  `<news:publication>` y `<news:publication_date>`, como mínimo.
-   Es importante que la etiqueta `<news:publication>` refleje el mismo nombre escrito, exactamente como lo declarado en el Centro de Editores. Es sensible a las mayúsculas.

## Lo que enseñó el Black Friday de 2026 sobre Top Stories

Los picos de búsqueda de pocos días son donde mejor se ve qué funciona en el carrusel. NewzDash [analizó quién ganó Top Stories, AI Overviews y Discover](https://www.newzdash.com/guide/black-friday-seo-2026-who-won-google-top-stories-ai-overviews-and-discover) en el Black Friday de 2026 en EE. UU., y sus conclusiones sirven para cualquier evento previsible (rebajas, elecciones, un partido importante):

-   **Una página en directo nueva cada día, con su propia URL fechada.** Las URL diarias de CNN y NBC News se llevaron el 55 % y el 56 % de su visibilidad en Top Stories. Mantener una sola página de ofertas toda la semana no funcionó igual.
-   **La etiqueta LIVE pesa.** Los resultados en directo fueron el 15 % de los resultados de Top Stories y se quedaron con el 22 % de la visibilidad. Si usas `LiveBlogPosting`, mantenla válida mientras dure la cobertura.
-   **Llegar indexado antes del pico.** El interés de búsqueda pasó de 39 en Acción de Gracias a 100 el viernes y cayó a 34 el sábado. Lo que se publica el mismo día del pico llega tarde.
-   **Cubrir muchas búsquedas, no una.** Yahoo ganó apareciendo en el 61 % de las palabras clave del evento; ningún otro medio pasó del 45 %.
-   **Responder lo práctico.** Horarios, devoluciones y envíos fueron el 17,5 % de las búsquedas en tendencia, y una guía de qué abría y qué no en Acción de Gracias fue la segunda URL más visible ese día.
-   **Tener escrita la noticia del resultado antes de que lleguen las cifras.** La pieza de CNBC sobre el gasto total se llevó el 5,5 % de Top Stories el día siguiente, la cuota más alta de una sola URL en todo el periodo.
-   **Medir aparte los carruseles dentro de AI Overviews.** Ahí estuvo el 31 % de la visibilidad de Top Stories, y la cuota de NBC News en esos carruseles duplicaba la que tenía en los normales. Si solo miras el carrusel clásico, te pierdes un tercio.
-   **Vídeo, sobre todo para Discover.** Había vídeo en el 51-62 % de las páginas de resultados, YouTube se llevó el 66 % de esa visibilidad y en Discover el vídeo acaparó el 85 %. Sobre ese canal tienes más en [cómo conseguir visibilidad en Google Discover](https://emirodgar.com/google-discover-visibilidad).

Mi lectura: es un análisis de un proveedor y de un único evento en EE. UU., pero confirma lo que he visto en medios. Top Stories premia a quien planifica la cobertura con días de antelación, renueva la URL cuando la noticia cambia y responde a lo que el usuario necesita resolver ese día. La técnica que hay detrás (indexación rápida, sitemap de noticias y datos estructurados correctos) la cuento en [cómo posicionar tu sitio para un evento anual](https://emirodgar.com/seo-evento-anual) y en [datos estructurados para periódicos](https://emirodgar.com/datos-estructurados-periodico).

Esa forma de los picos es la misma que vemos en los experimentos en los que aprovechamos una tendencia para posicionar. La curva sube durante un par de semanas, se dispara unos pocos días y cae casi igual de rápido:

![Clics de búsqueda web en Search Console de un experimento SEO que aprovechó una tendencia: casi sin tráfico hasta mediados de noviembre, pico de unos 600 clics diarios a finales de mes y caída posterior a un remanente de 40-50 clics diarios, 5.817 clics en total](https://emirodgar.com/cdn/images/posts/search-console-experimento-tendencia-clics.png){:class="img-responsive"}

Es tráfico cortoplacista, pero no desaparece del todo. Tras el pico, el experimento se ha quedado con un remanente de 40-50 clics diarios, varias veces lo que tenía antes de la tendencia.

## Google News también incorpora IA (octubre 2026)

Google News ya no es solo una lista de enlaces. El 15 de octubre de 2026 Google [actualizó su piloto de IA en Google News](https://blog.google/products-and-platforms/products/news/news-ai-pilot-update-publishers/): más de 400 publicaciones participan en un programa en el que Google les paga por contenido mejorado que alimenta **resúmenes detallados de artículos** en las páginas de los editores y **resúmenes de audio** personalizables, con atribución y enlaces a la fuente. Es un programa de licencias por invitación, no algo a lo que te puedas apuntar, pero deja claro que mantener tu sitio limpio, rastreable y con buena reputación editorial es la base para entrar en cualquier iniciativa futura. Te cuento el trasfondo en [Google empieza a pagar a los editores por su contenido en IA](https://emirodgar.com/google-paga-editores-ia).

Si tenéis un medio y no conseguís entrar en estos espacios, podéis ver cómo trabajo el [SEO para periódicos y medios digitales](https://emirodgar.com/seo-para-medios).

<!--stackedit_data:
eyJoaXN0b3J5IjpbMTY2OTY1NjI0LDcwNDk5MzU2OF19
-->