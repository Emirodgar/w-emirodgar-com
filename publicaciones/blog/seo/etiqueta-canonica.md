---
title: Etiqueta canonical (canónica) para evitar contenido duplicado
description: 
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
author: Emirodgar
sitemap: 1
feed: 1
folder: seo
lang: es_ES
date: 27/01/2022
date_modified: 25/12/2026
layout: emirodgar_post
permalink: etiqueta-canonica
primary_cluster: technical-seo

--- 

El **contenido duplicado** siempre ha sido un problema para el SEO. Disponer de múltiples URLs para ofrecer el mismo acceso provoca que nuestra estrategia orgánica no esté consolidada y no seamos competitivos.

Si Google encuentra varias URLs duplicadas, **establecerá una de ellas como canónica** (predeterminada) y será ésta la que rastree con mayor frecuencia. Las demás quedarán en un segundo plano y, aunque es posible que sí las rastree, lo más seguro es que no posicionen.

## ¿Qué es el contenido duplicado?

A menudo se tiende a pensar que **el contendido duplicado lo generan dos páginas idénticas** pero esto no tiene porqué ser así. Aunque exista diferencia entre el contenido, si no es relevante o es pequeña, Google las considerará como duplicadas y por lo tanto **definirá una como canónica** frente al resto.

## ¿Qué es la etiqueta canónica?

Es la forma que tenemos de indicarle a Google cuál será la página canónica que debe rastrear e indexar con mayor frecuencia delegando a un segundo lugar el resto de posibles duplicadas.

**¿Es necesario que cada página tenga establecida una canónica?** no es necesario pero en ciertos casos sí es conveniente que lo establezcamos para asegurar un rastreo e indexación óptimo de las URLs de valor.

## Beneficios de usar la etiqueta canónica

- Definimos qué URL queremos que sea rastreada e indexada.
- Unificamos enlaces y popularidad en una única URL que mejorará por tanto su posicionamiento web.
- Para facilitar los análisis en plataformas como Google Search Console
- Para ahorrar tiempo de rastreo del robot de búsqueda en páginas duplicadas o con poco valor.

En Search Console verás el efecto en el informe de páginas no indexadas, bajo el motivo «Página alternativa con etiqueta canónica adecuada». En este sitio grande es, con diferencia, el motivo principal, con más de 103 millones de URLs:

![Motivos de páginas no indexadas en Search Console, con 103.863.211 páginas alternativas con etiqueta canónica adecuada como principal motivo](https://emirodgar.com/cdn/images/posts/search-console-motivos-paginas-no-indexadas.png){:class="img-responsive"}

No es un error: significa que Google ha entendido cuál es la versión principal y no indexa las alternativas. Si ves esta cifra alta, no la trates como un problema salvo que una URL que sí quieres posicionar aparezca ahí. Más contexto en [cómo priorizar el rastreo y la indexación](https://emirodgar.com/priorizar-indexacion).

## Cómo implementar la etiqueta canonical

Aunque hay varias formas de indicar a Google que una URL es canónica, la más común suele ser añadir una etiqueta dentro de la cabecera de la página.
 
```html
<link rel="canonical" href="https://emirodgar.com" />
```

También se puede implementar como encabezado HTTP. Si quisiéramos establecer el atributo canonical para algo que no fuera una página web, por ejemplo un PDF, tendríamos que hacer uso de los encabezados HTTP.

```
Link: <http://emirodgar.com/informe.pdf>; rel="canonical"
```

Hay otras opciones como aplicar una redirección 301 (para dejar únicamente una versión o establecerlo a nivel del Sitemap XML.

## Necesitamos más factores

Pero cuidado, la etiqueta canónica puede ser ignorada por Google por lo que, además de usarla, sería neceario apoyarla con otros factores. En [este vídeo de Google Webmasters](https://www.youtube.com/watch?v=8j_hxBw5B4E) explican en qué casos Google podría ignorar la que nosotros hemos enviado y seleccionar otra URL como canónica.

Los factores SEO que nos ayudarán a canonicalizar una URL serán:

- Redirecciones
- Enlazado interno y externo
- Sitemaps y hreflang
- URLs amigables y limpias
- HTTPs
- Dominio seleccionado como preferido

Básicamente se trata de ser consistente y ofrecer una visión global que esté alineada con la URL canónica que estamos presentando, si no, Google podría ignorarla completamente.

*Este artículo forma parte de la guía [SEO técnico, guías y checklist](https://emirodgar.com/seo-tecnico).*

<!--stackedit_data:
eyJoaXN0b3J5IjpbLTE4Nzg3NjE1MDcsMTQzMTg3MTIwOCwxMz
I1MTY3ODY1LC0xMDk4NzcxNDU3LC0xODM4NTQxMDUzLC0yMDAw
MjkwNDU4LC01MTcwMjQ1ODcsNjY0ODgwNDczXX0=
-->