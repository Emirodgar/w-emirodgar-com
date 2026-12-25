---
title: Bloquear bots sin criterio puede salirte más caro que dejarlos pasar
description: Listados como The Ultimate Bad Bot Blocker mezclan herramientas de hacking con plataformas SEO, redes sociales o bots de IA legítimos. Te cuento cómo segmento qué bloquear, qué desbloquear y qué solo hay que vigilar.
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
date: 22-09-2026
date_modified: 18/11/2026
folder: geo
permalink: segmentar-bloqueo-bots
primary_cluster: ai-technical-seo

---

Cuando reviso listados de bloqueo de bots como el de **[The Ultimate Bad Bot Blocker](https://github.com/mitchellkrogza/nginx-ultimate-bad-bot-blocker/blob/master/robots.txt/robots.txt)**, de Mitchell Krogza, me encuentro siempre con la misma inquietud: ese archivo aplica un criterio de bloqueo indiscriminado. En la misma lista mete herramientas de hacking —sqlmap, Nikto— junto a plataformas legítimas de auditoría SEO, redes sociales, monitorización o inteligencia artificial. Bloquear así, sin segmentar, os puede salir más caro que dejar pasar tráfico de más.

Os dejo la segmentación que aplico para decidir qué vale la pena cortar, qué conviene desbloquear y qué solo hay que vigilar.

## 1. Bots de IA y scrapers de entrenamiento: bloquéalos sin miedo al SEO

Recolectan datos para entrenar modelos o alimentar búsquedas generativas. Bloquearlos no afecta a la indexación en Google ni en Bing, pero sí evita consumo de ancho de banda y el uso no remunerado de vuestro contenido.

- GPTBot / ChatGPT-User / openai.com (OpenAI)
- ClaudeBot / anthropic-ai (Anthropic)
- Bytespider / CCBot (Common Crawl / Bytedance —de los más agresivos en volumen de peticiones)
- cohere-ai / diffbot / ImagesiftBot

Si no tenéis una estrategia activa de GEO que necesite que os citen en respuestas de IA, podéis mantener esta categoría bloqueada sin ningún riesgo para el SEO tradicional.

Con un matiz que antes no hacía: esta categoría mezcla propósitos distintos. `GPTBot` o `ClaudeBot` sirven para un posible entrenamiento, pero `OAI-SearchBot` y `Claude-SearchBot` alimentan la búsqueda de sus productos, y `ChatGPT-User` o `Claude-User` actúan a petición de una persona. Según la [guía GEO 2027 de GDdash](https://gddash.com/geo-optimization-guide/), conviene decidir cada uno por separado y comprobar con logs que los que quieres permitir llegan de verdad. Si los bloqueas todos a la vez, dejas de ser descubrible en esos buscadores. La tabla con cada bot está en [cómo bloquear el rastreador de las IA](https://emirodgar.com/bloquear-rastreador-ia).

Para dimensionar el problema: los bots de IA rastrean mucho más de lo que devuelven. En agosto de 2025, Cloudflare medía que OpenAI rastreaba unas 887 páginas por cada visita que enviaba, y Perplexity unas 118. Es un dato de un proveedor de infraestructura y de una fecha concreta, pero ayuda a entender por qué bloquear el entrenamiento tiene sentido, y por qué lo que no conviene bloquear por error son los bots de búsqueda si quieres aparecer.

Ojo, que ClaudeBot es el rastreador que entrena el modelo offline, distinto de WebFetch, la herramienta que Claude usa en tiempo real cuando alguien le pide que lea una URL durante una conversación. Sobre cómo ha cambiado ese segundo mecanismo, tienes más detalle en [Claude ya no lee tu web directamente, primero la resume un modelo pequeño](https://emirodgar.com/claude-lee-tu-web-modelo-pequeno).

## 2. Herramientas SEO: ¿desbloquear o dejar fuera?

Rastrean la web para construir bases de datos de backlinks, keywords o auditorías. No afectan a las búsquedas de los usuarios finales; bloquearlas solo impide que herramientas externas —o la competencia— os analicen.

**Desbloquéalas si las usáis internamente:**

- Screaming Frog SEO Spider: imprescindible si vuestro equipo técnico hace auditorías del sitio.
- Siteimprove / OnCrawl / Botify / DeepCrawl: si pagáis suscripciones de accesibilidad o SEO corporativo que dependan de ellas.

**Evalúalas caso por caso:**

AhrefsBot, SemrushBot, MJ12bot (Majestic), Dotbot (Moz), SISTRIX, SearchmetricsBot, Serpstatbot, Cocolyzebot, SeobilityBot. Generan un volumen de peticiones alto. Si no usáis esas plataformas para analizar vuestro propio sitio y no os importa que la competencia vea vuestros datos de backlinks, dejadlas bloqueadas y ahorráis recursos de servidor.

## 3. Infraestructura, redes sociales y utilidades: aquí es donde más cuidado hay que tener

El listado original incluye agentes que prestan servicios legítimos, y bloquearlos en el CDN o en robots.txt genera fallos funcionales silenciosos —de esos que nadie detecta hasta que alguien se queja.

- **FacebookBot / facebookscraper**: si los bloqueáis, al compartir un enlace en Facebook, Instagram o WhatsApp no cargará la tarjeta OpenGraph (imagen, título, descripción).
- **archive.org_bot**: es la Wayback Machine, conserva el registro histórico de vuestro sitio.
- **BuiltWith**: solo identifica vuestra pila tecnológica, inofensivo.
- **Monitores de uptime**: bloquearlos os va a traer alertas falsas de que la web está caída.
- **iubenda-radar**: necesario si usáis Iubenda o un servicio similar de legaltech para verificar la política de cookies.

## 4. Scanners y bots maliciosos: aquí no hay debate

Acunetix, Nikto, Dirbuster, Nmap, Sqlmap, WPScan, Havij, Nessus, OpenVAS, Nuclei, ZmEu —escáneres de vulnerabilidades. EMail Siphon, EMail Wolf, Autoemailspider, CherryPicker —extractores masivos de email. HTTrack, WinHTTrack, Offline Explorer, WebZIP, SiteSucker —descarga masiva del sitio. Ninguno aporta valor comercial. Se quedan bloqueados a nivel de CDN o servidor, sin excepciones.

## De una lista de bloqueo a una política de bots

Chris Green lo planteó en sus diapositivas de GEO Elite ([13 de noviembre de 2026](https://chrisgreenseo.substack.com/p/bot-management-in-2026-geo-elite)) y me parece la forma correcta de cerrar este tema: durante años el dilema era permitir o bloquear, y ya no basta. A tu web entran rastreadores de buscadores clásicos, rastreadores de entrenamiento, bots de recuperación para respuestas, accesos que dispara una persona y agentes autónomos, con consecuencias muy distintas. Meterlos a todos en "bots de IA" es el error de partida.

Tres ideas que me llevo de su planteamiento:

- **`robots.txt` es voluntario.** Lo que de verdad bloquea o deja pasar es tu CDN, tu cortafuegos o tu servicio antibots, y esas capas pueden contradecir lo que has escrito en `robots.txt` sin que nadie del equipo SEO se entere. Por eso insisto en comprobar con logs lo que llega, no solo lo que pone el archivo.
- **Los agentes son difíciles de distinguir de una persona.** Pueden navegar como un usuario y disparar tu analítica. Si bloqueas a un agente que está comparando productos, puede que no pierdas una posición: puede que desaparezcas de la respuesta.
- **La decisión no es solo de SEO.** Afecta a ingeniería, seguridad, legal y negocio, y hay que coordinarla y revisarla de forma periódica. Un estándar de construcción web publicado por Marketing Signals en noviembre de 2026 va en la misma línea: pide documentar políticas separadas para el indexado clásico, el descubrimiento en buscadores de IA (como `OAI-SearchBot`), los accesos a petición de un usuario (como `ChatGPT-User`) y el entrenamiento (como `GPTBot`), con un responsable y una fecha de revisión.

Un ejemplo concreto de esa independencia lo explica Ahrefs en su guía sobre [de dónde saca la información ChatGPT](https://ahrefs.com/blog/where-does-chatgpt-get-its-information/): bloquear `GPTBot` evita el entrenamiento, pero no te saca de la búsqueda de ChatGPT, que depende de `OAI-SearchBot`. Si permites ambos, OpenAI indica que puede usar un único rastreo para los dos fines. Y Ahrefs también midió, en un estudio sobre unos 140 millones de sitios, que `GPTBot` es el rastreador de IA más bloqueado, en torno a un 6 % de los sitios.

## ¿Qué impacto tiene todo esto en la indexación?

Cuando aplico un bloqueo en el CDN mediante robots.txt, lo primero que reviso es que los buscadores principales —Googlebot, Bingbot, YandexBot— no estén en la lista. Si no lo están, su capacidad de indexación no se ve alterada. Bloquear a sogouspider, por ejemplo, es correcto si no tenéis mercado objetivo en China.

Y si además metéis un rate limit en el buscador interno —5 peticiones por segundo por IP es un margen razonable—, el impacto en SEO es prácticamente nulo: Googlebot no suele interactuar ni indexar los resultados de búsquedas internas, y de hecho la buena práctica es bloquear la indexación de esas páginas de resultados (`/search?q=`) con `noindex` o desde robots.txt. Para un usuario humano navegando, 5 req/s es un margen holgado. Solo va a afectar a bots que intenten extraer el catálogo entero a través del buscador interno.

## Cómo vigilar que todo se mantenga estable

- **Google Search Console** (Ajustes > Informe de estadísticas de rastreo): comprobar que no hay picos de errores 429 o 5xx desde que se aplicó el bloqueo.
- **Logs del CDN o del WAF**: revisar si hay IPs legítimas de usuarios —o de Googlebot— alcanzando el umbral de peticiones en alguna ruta compartida. Los mismos logs sirven para ver qué rastreadores de IA piden qué secciones, y [cruzarlo con el informe de IA generativa y el valor de cada sección](https://emirodgar.com/informe-ia-generativa-search-console) ayuda a decidir qué bloquear.
- **Clarity como alternativa a los logs**: si no tienes acceso a los logs del servidor, el dashboard **Bot Activity** de Microsoft Clarity (gratuito) muestra la actividad de bots en tu sitio. Desde septiembre de 2026 incluye **Page Classification**, que agrupa las URLs por tipo de página (producto, blog, contacto...) para ver, por ejemplo, si los bots se concentran en tu catálogo y no en el blog. Puedes crear tus propias categorías por ruta y tus reglas tienen prioridad sobre la clasificación automática, así que sirve para decidir con datos qué secciones merece la pena proteger.
- **Los rastreadores de IA que sí quieres**: si no ves ninguna petición de GPTBot, PerplexityBot o ClaudeBot, revisa robots.txt, el CDN, el firewall y la protección anti-bots, porque una regla pensada para bots abusivos puede estar bloqueándolos por error. Conviene mirar también las peticiones de bots de IA que acaban en 404, 499 o 5xx, que indican páginas que intentaron leer y no pudieron. Ojo con los bots que suplantan a uno real: en un caso que muestra Ahrefs, solo aparecían falsos ClaudeBot y ninguno auténtico. Para no fiarte solo del `User-Agent`, [verifica la IP con DNS inversa o con los rangos oficiales](https://emirodgar.com/detectar-googlebot) que publican Google, Bing, Apple u OpenAI.
- **Una prueba manual**: compartir una URL interna en WhatsApp o Facebook para confirmar que la tarjeta OpenGraph sigue cargando y que los bots de previsualización no se han quedado atrapados en el bloqueo por error.

Y no os fiéis de mirarlo una vez y olvidarlo. Un bloqueo mal ajustado, una regla del firewall o un cambio en el CDN pueden hacer que el tráfico orgánico se hunda en cuestión de días, y si no revisáis vuestros datos cada cierto tiempo os enteraréis tarde. Así se veía en Search Console una caída de este tipo, sin que nadie hubiera avisado:

![Caída brusca de clics e impresiones en Search Console en los últimos días del gráfico](https://emirodgar.com/cdn/images/posts/search-console-caida-clics-impresiones.png){:class="img-responsive"}

Revisar Search Console con una frecuencia fija (semanal, por ejemplo) y no solo cuando algo parece ir mal es lo que evita el susto. La caída ya habrá ocurrido, pero la detectáis en días y no en semanas.

## Conclusiones

Bloquear bots no es un acto de todo o nada. Un archivo genérico de "bad bots" os ahorra el trabajo de pensar, pero os cuesta funcionalidad real: tarjetas que no cargan, alertas de caída falsas, herramientas de auditoría que dejan de responder. La única categoría que no admite debate es la de escáneres y descargadores masivos; todo lo demás depende de qué uséis y de qué os importe que vea la competencia. Segmentar cuesta una tarde. Arreglar un OpenGraph roto en producción, mucho más.

*Este artículo forma parte de la guía [SEO técnico en la era de la inteligencia artificial](https://emirodgar.com/seo-tecnico-en-la-era-de-la-inteligencia-artificial).*

*Este artículo forma parte de la guía [El SEO en la era de la IA - Cómo optimizar para los modelos de lenguaje](https://emirodgar.com/seo-inteligencia-artificial).*
