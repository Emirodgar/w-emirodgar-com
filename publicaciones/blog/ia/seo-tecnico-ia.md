---
title: SEO técnico en la era de la inteligencia artificial
description: Cómo cambia el SEO técnico con la llegada de los modelos de lenguaje y qué ajustes necesitas hacer para que tu contenido sea accesible también para ellos.
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
date: 30-09-2025
date_modified: 25/12/2026
folder: geo
permalink: seo-tecnico-en-la-era-de-la-inteligencia-artificial
primary_cluster: ai-technical-seo

---

El **[SEO técnico](https://emirodgar.com/seo-tecnico)** ya no se trata solo de optimizar tu web para Google. Hoy también tienes que pensar en una nueva generación de “visitantes”: **los modelos de inteligencia artificial** como ChatGPT, Gemini o Perplexity. Estos sistemas rastrean la web para generar sus respuestas, pero no funcionan igual que Google.  

Si quieres que tu contenido esté presente en estas plataformas, necesitas conocer sus particularidades y adaptar tu estrategia.

## ¿Por qué cambia el SEO técnico con la llegada de la IA?

Google lleva años afinando cómo procesa las webs, incluso ejecutando JavaScript o interpretando datos estructurados complejos. Sin embargo, muchos **LLMs (modelos de lenguaje)** funcionan con un rastreo más básico: leen el HTML sin procesar nada extra.  

Esto significa que **lo que no sea visible en el código de la página puede no existir para ellos**. Y si tu contenido clave se pierde, difícilmente aparecerá en las respuestas que generan.

Y en el caso de Claude, ese rastreo básico ya no es el único filtro: según una filtración reciente del system prompt de Opus 5.5, el markdown de tu página pasa antes por un modelo pequeño que decide qué es relevante, y el modelo grande solo ve esa respuesta filtrada, nunca la página completa. Te lo explico con detalle en [Claude ya no lee tu web directamente, primero la resume un modelo pequeño](https://emirodgar.com/claude-lee-tu-web-modelo-pequeno).

## ¿Cómo manejan las IAs el contenido en JavaScript?

Aquí está una de las mayores diferencias:  
- **Google**: puede ejecutar y renderizar JavaScript, aunque no siempre sea perfecto.  
- **LLMs**: la mayoría solo lee el HTML, sin procesar scripts.  

En la práctica, si tu información importante depende de JavaScript (por ejemplo, productos cargados dinámicamente), **estos sistemas no la verán**. La recomendación es clara: asegúrate de que lo esencial esté siempre en el HTML.

## ¿Siguen siendo útiles los datos estructurados?

Sí, pero con matices (te lo explico en detalle en [datos estructurados y la IA, ¿ignora Google tu schema?](https://emirodgar.com/datos-estructurados-seo-llm)).  
Para Google, los **datos estructurados (Schema)** siguen siendo clave, sobre todo en sus propias respuestas con IA. Sin embargo, otros modelos no dependen tanto de ellos y prefieren **extraer la información directamente del texto**.  

La conclusión es que los datos estructurados siguen siendo **una buena práctica**, pero no son garantía de visibilidad en todos los sistemas.

## ¿Qué papel juega la velocidad de carga?

La **velocidad de la web** nunca había sido tan relevante. Las páginas con buenos Core Web Vitals —rápidas, estables y fáciles de usar— tienen **más probabilidades de ser citadas por la IA** en sus respuestas.  

Piensa que un sistema de IA quiere la información de forma inmediata y clara. Si tu web tarda demasiado o es inestable, es muy posible que no la priorice.

## ¿Cómo influye la estructura de la página?

Las IAs valoran el contenido **fácil y rápido de encontrar**. Si lo más importante está enterrado debajo de banners, pop-ups o anuncios, es menos probable que lo usen.  

El consejo aquí es sencillo: **lleva la información esencial a la parte alta de la página**, clara y accesible desde el primer momento.

## ¿Qué están haciendo en la práctica los SEO técnicos?

La [encuesta de SEOFOMO de 2026](https://hub.seofomo.co/surveys/seofomo-technical-seo-survey/), con respuestas de 165 especialistas en SEO técnico, da una idea de cómo se está notando este cambio en el trabajo diario. Es una muestra pequeña y autoseleccionada, así que la leo como una foto del sector y no como una estadística general.

- **Más prioridad, pero hay que defender lo básico.** El 47 % dice que el SEO técnico recibe más prioridad que hace un año, y el 56 % lo considera de impacto alto o muy alto. Algunos cuentan que las empresas descuidan las bases por centrarse en iniciativas de IA, o tratan la búsqueda con IA como algo ajeno al SEO.
- **La IA ahorra tiempo, pero hay que revisar lo que produce.** El 61 % nota auditorías, análisis o detección de incidencias más rápidos, y dice dedicar menos tiempo a esas tareas incluso contando la revisión (la encuesta da dos cifras distintas, 51 % en el texto y 84 % en la tabla de resultados, así que me quedo con la idea y no con el porcentaje). La precisión de las respuestas es la preocupación que más se repite, y solo el 4 % deja que la IA aplique cambios sin revisión humana: un 33 % la usa para aplicarlos, pero aprobando cada uno.
- **El trabajo crece más rápido que la capacidad de medirlo.** El 67 % ha añadido o actualizado datos estructurados pensando en la IA, el 55 % ha mejorado la estructura de las páginas para que se pueda extraer su contenido y el 52 % ha revisado el `robots.txt` o las reglas de CDN y cortafuegos. Pero cuesta saber cómo usan los sistemas de IA ese contenido y qué aportan las citas al negocio.
- **El cuello de botella es desarrollo.** El 59 % señala la falta de capacidad de desarrollo como barrera, seguido de prioridades de negocio en competencia (47 %) y limitaciones de plataforma (41 %). Casi la mitad (48 %) consigue implementar entre el 40 % y el 80 % de lo que recomienda.
- **Perfil y herramientas.** El 42 % trabaja en una empresa, el 30 % como freelance y el 27 % en agencia. La herramienta más usada es Screaming Frog (72 %), seguida de Search Console (36 %), Ahrefs (26 %) y Claude (24 %). GA4 solo aparece en el 5 %, algo que los autores relacionan con lo difícil que es medir el impacto.
- **Cómo lo ven de cara al futuro.** El 58 % dice que la IA ha cambiado de forma significativa o muy significativa su manera de trabajar, y el 66 % espera un efecto positivo en sus oportunidades laborales en dos años, frente al 16 % que espera uno negativo.

Esto encaja con lo que veo: las tres cosas que he recomendado arriba (HTML visible, velocidad y estructura clara) siguen siendo el trabajo de fondo, y lo difícil casi nunca es saber qué hay que tocar, sino conseguir que se haga y poder demostrar su efecto. Sobre cómo priorizar con criterio de negocio, lo cuento en [cómo convertir una auditoría técnica en un informe de progreso](https://emirodgar.com/informe-progreso-auditoria-seo).

## ¿Y qué dice Google de las tácticas de moda para IA?

En una [entrevista con David Iwanow](https://www.searchenginejournal.com/google-says-technical-seo-remains-key-for-ai-seo/595550/), John Mueller dejó dos ideas que encajan con todo lo anterior:

- **Los atajos tienen fecha de caducidad.** Con los listados tipo "las mejores empresas de X" que se publican para que los chatbots te pongan primero, el patrón se repite: algo funciona, todos lo hacen, la mitad lo hace mal y los sistemas acaban tratándolo como señal de spam. Mueller no dice que un listado sea spam, pero sí que tiene que aportar valor y que una estrategia basada solo en eso se queda sin nada cuando se apague. Su prioridad es construir una base estable.
- **El rastreo para IA es otro sabor de SEO técnico.** Mueller reconoce que los sistemas de IA rastrean con otras intenciones (entrenar el modelo o buscar el contenido más fresco), pero lo trata como una variante del trabajo técnico de siempre, no como una disciplina aparte.

También recomienda a las empresas vigilar lo que hacen sus proveedores de SEO y no fiarse solo de su palabra. Es una advertencia que me parece sensata ahora que hay quien vende "SEO para IA" con técnicas de hace veinte años, como el cloaking (enseñar una cosa a los rastreadores de IA y otra a los usuarios).

Mi lectura: es lo que defiendo en este post. Antes de gastar en tácticas nuevas, asegúrate de que tu contenido se ve en el HTML, carga rápido y se entiende desde arriba. Esto es una opinión de Mueller en una entrevista, no una política oficial de Google.

## Un estándar de referencia para construir la web

Marketing Signals publicó el 9 de noviembre de 2026 la versión 2.2 de su [estándar de construcción web para SEO y GEO](https://marketingsignals.com/seo-geo-website-build-standard), revisado por Jono Alderson y Mark Williams-Cook. Lo cito porque encaja con lo que defiendo en este post y porque ordena el trabajo por prioridad, algo que casi nunca se hace:

- **P0, obligatorio antes de lanzar.** Lo de siempre: un único host canónico con HTTPS, entornos de staging protegidos con autenticación (no con `robots.txt`), redirecciones de un solo salto, 404 reales en lugar de soft 404, sitemaps solo con URLs canónicas e indexables, HTML inicial con el contenido esencial y enlaces reales, y paginación con URLs rastreables. Un `noindex` o un bloqueo de rastreo en producción se considera un fallo que impide el lanzamiento.
- **P1, condicional.** Módulos que se activan según el tipo de negocio y la arquitectura.
- **P2, experimental.** Aquí viven `llms.txt`, las versiones en Markdown de las páginas o un servidor MCP de solo lectura. El propio documento recuerda que Google dice que estos formatos no mejoran la elegibilidad ni el posicionamiento en su buscador, y pide un caso de uso, un responsable y una medición antes de implantarlos. Si se generan solos a partir del mismo contenido que el HTML y no se pueden desincronizar, permite activarlos por defecto.

Para las versiones en Markdown, la opción preferida es la negociación de contenido en la misma URL: si la petición pide `Accept: text/markdown` se devuelve Markdown y, si no, HTML, con la cabecera `Vary: Accept` para que las cachés no mezclen versiones. Cuento qué pinta `llms.txt` en [este otro post](https://emirodgar.com/llms-txt).

En la parte de contenido, el estándar insiste en que ningún formato garantiza citas: ni un número fijo de FAQs, ni una longitud de párrafo, ni una posición de la respuesta. Y recomienda cambiar `dateModified` solo con actualizaciones relevantes, algo que ya comenté en [cuándo actualizar la fecha de modificación](https://emirodgar.com/actualizar-fecha-modificacion-contenido). No es una norma oficial, es el criterio de dos fuentes respetadas, pero como lista de comprobación antes de un lanzamiento o una migración es muy útil.

## ¿Qué significa todo esto para tu estrategia?

La base del [SEO técnico](https://emirodgar.com/seo-tecnico) no ha cambiado: accesibilidad, velocidad y estructura siguen siendo los pilares. Pero ahora, además de Google, necesitas optimizar pensando en sistemas de IA mucho más básicos.  

En otras palabras, tu contenido debe ser:  
- **Visible en HTML sin depender de JavaScript.**  
- **Rápido y estable.**  
- **Claro y accesible desde arriba.**  


La inteligencia artificial está cambiando cómo los usuarios encuentran y consumen información. Si quieres que tu web siga teniendo presencia en este nuevo escenario, debes **adaptar tu SEO técnico a dos mundos diferentes**: el complejo de Google y el más simple de los LLMs. Safari, por ejemplo, ya integra [un servidor MCP para depurar SEO técnico y Core Web Vitals con IA](https://emirodgar.com/safari-servidor-mcp-seo-cwv) directamente desde el navegador.  

En este equilibrio está la clave: hacer tu contenido **comprensible para todos**, humanos, buscadores y ahora también inteligencias artificiales.

*Esta guía forma parte de [El SEO en la era de la IA - Cómo optimizar para los modelos de lenguaje](https://emirodgar.com/seo-inteligencia-artificial).*

## Más sobre este tema

- [llms.txt para qué sirve y si merece la pena en tu web](https://emirodgar.com/llms-txt)
- [Datos estructurados y la IA ¿ignora Google tu schema?](https://emirodgar.com/datos-estructurados-seo-llm)
- [CSR vs SSR, qué rastreadores ven tu JavaScript y cuáles no](https://emirodgar.com/csr-vs-ssr-rastreadores-javascript)
- [Cómo bloquear el rastreador de las inteligencias artificiales](https://emirodgar.com/bloquear-rastreador-ia)
- [Bloquear bots sin criterio puede salirte más caro que dejarlos pasar](https://emirodgar.com/segmentar-bloqueo-bots)
- [Filtración sobre Claude, que ya no lee tu web directamente y primero la resume un modelo pequeño](https://emirodgar.com/claude-lee-tu-web-modelo-pequeno)
- [¿Qué leen los bots de la IA? Fuentes y su impacto en el posicionamiento](https://emirodgar.com/que-leen-los-bots-de-la-ia)
- [Safari implementa un servidor MCP para optimizar SEO y las Core Web Vitals](https://emirodgar.com/safari-servidor-mcp-seo-cwv)
- [Cómo preparar tu web para agentes de IA](https://emirodgar.com/preparar-web-agentes-ia)
- [Qué es el protocolo MCP](https://emirodgar.com/que-es-mcp)
- [Agentes IA](https://emirodgar.com/agentes-ia)
- [Cómo montar un agente de IA para SEO con Claude](https://emirodgar.com/agente-seo-claude)
- [Listado de robots para bloquear](https://emirodgar.com/listado-robots-bloquear)
