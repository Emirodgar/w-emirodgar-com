---
title: Google AI Mode, qué es y qué puedes hacer como SEO
description: AI Mode es la búsqueda conversacional con IA de Google, ya disponible en español. Te cuento cómo funciona, qué dice Google que necesitas para aparecer, qué datos tienes en Search Console y qué haría yo con tu web.
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
date: 08-10-2026
date_modified: 25/12/2026
folder: geo
permalink: google-ai-mode-seo
primary_cluster: google-ai

---

**AI Mode** (Modo IA en español) es la experiencia de búsqueda de Google que, en lugar de una lista de enlaces, genera una respuesta redactada con Gemini, con citas a las fuentes, y permite seguir preguntando como en una conversación. Llegó a España en octubre de 2025, según [recogió Xataka](https://www.xataka.com/robotica-e-ia/google-lanza-espana-su-modo-ia-ello-nueva-forma-realizar-busquedas-web-asi-puedes-activarlo), y es opcional: el usuario tiene que activarlo.

Lo que me interesa aquí no es la novedad, sino qué cambia para quien trabaja SEO. Voy a separar lo que dice Google, lo que han medido terceros y lo que es opinión mía.

## Qué es y en qué se diferencia de las AI Overviews

Las **[AI Overviews](https://emirodgar.com/ai-overviews-google-publishers)** son un resumen que aparece dentro de la página de resultados clásica. **AI Mode** es una pantalla aparte: la respuesta es el resultado, y la conversación continúa con preguntas de seguimiento.

Comparten técnica. Google lo documenta así: usa *query fan-out*, es decir, "múltiples búsquedas relacionadas en subtemas y fuentes de datos", para encontrar un conjunto más amplio y diverso de enlaces útiles. Cómo se aplica a tu contenido lo cuento en [cómo escribir contenido citable y cubrir el fan-out](https://emirodgar.com/contenido-citable-query-fan-out).

Un dato de escala: según los resultados del segundo trimestre de 2026 de Alphabet, AI Mode superó los 1.000 millones de usuarios mensuales. Aun así, Google mantiene el 91,1 % de cuota del mercado de buscadores mundial (StatCounter, agosto de 2026): no ha perdido la búsqueda, la transforma desde dentro. Y AI Mode cita menos que otras superficies: de media 5,16 fuentes distintas por respuesta, frente a 8,74 de AI Overviews (LLM Pulse, septiembre de 2026), así que hay menos huecos por respuesta.

### Gemini 4 Hydrogen, el último cambio de modelo

El 12 de noviembre de 2026 Google [anunció Gemini 4 Hydrogen](https://blog.google/products-and-platforms/products/search/gemini-4-hydrogen-search-upgrade/), que describe como la mayor mejora de modelo en Search hasta la fecha y que dice estar disponible ya para todos los usuarios en todo el mundo. Lo que cuenta Google, sin cifras de tráfico:

- **Mejor comprensión de la intención.** Preguntas largas, con varias partes, con erratas o muy específicas, con un seguimiento más fiel de lo que pides.
- **Query fan-out más potente.** El razonamiento del modelo mejora esas búsquedas paralelas por subtemas, y Google asegura que eso conecta con una gama más amplia de enlaces, incluidos sitios que antes no habrías descubierto.
- **Respuestas más visuales.** Más imágenes, estructuras, tablas comparativas y herramientas a medida dentro de la respuesta.
- **Mejor respuesta en todos los idiomas que admite AI Mode.**

Mi lectura es prudente. Que el fan-out sea más amplio es una buena noticia para quien cubre bien las subpreguntas de un tema, pero lo de "más enlaces" es una afirmación de Google, no una medición, y la propia nota no menciona las AI Overviews ni habla de qué pasa con los clics. Lo razonable es mirar tu Search Console en las próximas semanas y comprobar si cambian las consultas que te traen impresiones. Y si te has preguntado qué cambia en tu contenido, la respuesta sigue siendo la del [post de citabilidad y fan-out](https://emirodgar.com/contenido-citable-query-fan-out).

## Qué dice Google que necesitas para aparecer

La documentación oficial sobre las [funciones de IA en Search](https://developers.google.com/search/docs/appearance/ai-features) es clara y conviene tenerla presente:

- **No hay requisitos adicionales** ni optimizaciones especiales para aparecer en AI Overviews o AI Mode.
- Las páginas se seleccionan con los mismos criterios de la búsqueda: tienen que estar **indexadas y ser elegibles para mostrar fragmentos**.
- Las buenas prácticas de siempre siguen valiendo: contenido de calidad, rastreo permitido, enlaces internos, buena experiencia de página, contenido en texto, buenas imágenes y vídeos, y datos estructurados que coincidan con lo visible.

Mi lectura: si alguien te vende "optimización específica para AI Mode" como un servicio con su propio checklist técnico, pídele la fuente. Lo que sí hay es una forma de escribir y de organizar el contenido que facilita que te elijan, y eso es [lo que cuento en el post de citabilidad](https://emirodgar.com/contenido-citable-query-fan-out).

## Qué efecto tiene en el tráfico

Aquí hay un estudio que conviene conocer con sus matices. El primer experimento aleatorizado, con 1.100 usuarios de Chrome en EE. UU. durante siete días, encontró que al forzar las búsquedas a AI Mode el porcentaje que acababa en una web externa cayó **18,8 puntos porcentuales**, y los usuarios declararon menos satisfacción. Lo desgloso en [qué significan las AI Overviews para editores y marcas](https://emirodgar.com/ai-overviews-google-publishers).

Las cautelas son importantes: muestra joven, siete días, y casi todas las búsquedas pasaron por AI Mode porque se forzó, algo muy distinto a que cada usuario decida usarlo (antes del experimento suponía el 0,6 %). Es evidencia útil, no una predicción para tu web.

## Qué datos tienes

Según la documentación, el tráfico de AI Overviews y AI Mode **está incluido en el tráfico general de Search Console**, dentro del informe de rendimiento de búsqueda (tipo Web). Hasta donde he podido comprobar, no hay un filtro propio que separe AI Mode del resto, pero te recomiendo verificarlo en tu propiedad porque Google cambia los informes con frecuencia.

Además, Search Console tiene un **informe de IA generativa** que da impresiones. Qué cuenta y qué no, y cómo cruzarlo con tráfico y negocio, está en [cómo sacar partido al informe de IA generativa](https://emirodgar.com/informe-ia-generativa-search-console).

Y tres avisos de Mike King (iPullRank) sobre medición, que recogí en [GEO deja de adivinar y empieza a probar](https://emirodgar.com/geo-empieza-a-probar):

- **Google no tiene API de AI Mode.** Si una herramienta dice medirlo por API, no es AI Mode.
- **Una medición no es un dato.** Una sola ejecución de un prompt convierte una tirada de dados en un hecho.
- **Cuidado con lo que se hereda sin verificar.** Cuenta cómo Google corrigió en una semana un atributo `_noreferrer` mal implementado en AI Mode, y un año después seguía circulando entre proveedores que había sido diseño deliberado.

Para el tráfico que llega a tu web, complementa con GA4, como sugiere la propia documentación, y con lo que describo en [cómo medir tu visibilidad en la IA](https://emirodgar.com/medir-visibilidad-ia).

## No hay una única respuesta que optimizar

AI Mode se puede personalizar. En el experimento de iPullRank con Google Personal Intelligence, la función opcional que deja a Gemini y a AI Mode usar Gmail, YouTube, Fotos y Calendar, la visibilidad de unas marcas subió un 40 % tras recibir emails que las recomendaban, incluso aparecieron marcas inventadas, y el fan-out se personalizó. Es un experimento con tres cuentas y cuatro semanas, y hay que activar la función, así que no sé cuánta gente la usa hoy.

La consecuencia práctica, que explico en [cuando AI Mode lee el correo del usuario](https://emirodgar.com/google-personal-intelligence-seo): cada usuario puede ver una respuesta distinta, y parte de lo que la condiciona no está en tu web. Producto bueno, presencia donde está tu audiencia y una lista de correo propia pesan más que ninguna etiqueta.

## Hacia una página de resultados generada para cada consulta

Mike King (iPullRank) va un paso más allá en [Generative SERPs](https://ipullrank.com/generative-serps) (15 de octubre de 2026): plantea que la SERP se está volviendo generativa, con un modelo que compone la página entera (HTML, CSS y JavaScript) para cada consulta. Se apoya en un paper de Google sobre interfaces generativas, donde el resultado generado fue preferido frente al primer resultado orgánico en el 90 % de los prompts de LMArena y en el 73,5 % de los de búsqueda informativa. Son cifras de los propios autores, no de tráfico real, y el paper no habla de SERPs ni de AI Mode: la extrapolación a la búsqueda es una inferencia de King, que él mismo señala.

Lo que sí tiene sentido retener: cambiaría la **presentación**, no la selección de fuentes, que seguiría dependiendo de la misma capa de recuperación. Así que lo que ya has leído arriba (indexación, fragmentos, pasajes claros) sigue siendo la base. Lo que se complica es medir: si cada usuario puede ver una página distinta, una captura no representa a nadie más. Por eso insiste en muestrear varias veces y tratar la visibilidad como una distribución, algo que desarrollo en [cómo medir tu visibilidad en la IA](https://emirodgar.com/medir-visibilidad-ia).

## "One box": Pichai y la capa de agentes

En una [entrevista reciente](https://www.searchenginejournal.com/google-ceo-sundar-pichai-views-search-absorbed-into-agentic-layer/593923/) con Alex Heath, Sundar Pichai describió hacia dónde quiere llevar Search. A la pregunta de si Search, AI Overviews y Gemini acabarán fusionándose, respondió que no lo ve como juntar productos, sino como una capa de agentes que los unifique: agentes que corren en la nube, tienen tu contexto y retoman la tarea donde la dejaste. Su idea para un futuro cercano es "one box", y añadió que las consultas más orientadas a tareas crecen de forma constante en el uso de Gemini y que irán llegando a más usuarios, ahora centrados en Ultra y Pro.

Es una declaración de visión, no un calendario ni una especificación, y conviene leerla así. Pero apunta en la misma dirección que lo anterior: la respuesta deja de ser un texto que consultas y pasa a ser algo que se hace por ti. La pregunta que se hacía el propio autor de la noticia es la que importa: si buena parte de esas tareas las completa un agente, cuánto tráfico de personas queda para la web. Mi respuesta provisional es que no se puede medir hoy con precisión, y que por eso tiene sentido que tu web sea [utilizable por agentes](https://emirodgar.com/preparar-web-agentes-ia) y no solo legible.

## Controles que sí tienes

Si quieres limitar qué se muestra de tus páginas, Google documenta `nosnippet`, `data-nosnippet`, `max-snippet` y `noindex`. Y **Google-Extended** sirve para limitar el uso de tu contenido en el entrenamiento y la fundamentación de otros sistemas de Google.

Ojo con asumir que `robots.txt` te protege de aparecer en una respuesta de IA: ya conté que no es así en el caso de las AI Overviews. Y recuerda que limitar fragmentos limita también tu visibilidad. Antes de tocar nada, decide qué es más valioso para ti, que te citen o que no te usen. Hay más matices en [cómo bloquear el rastreador de las IA](https://emirodgar.com/bloquear-rastreador-ia).

### Salir de las funciones de IA de Google: qué pasa si lo haces

Desde agosto de 2026 hay un ajuste en Search Console, [documentado por Google](https://support.google.com/webmasters/answer/16908024), para que un sitio deje de aparecer en AI Overviews y AI Mode, enlaces incluidos. Antes la única vía era bloquear a Google por completo. Ojo, que no frena el uso de tu contenido para entrenar modelos: eso se controla con otros mecanismos, como `Google-Extended`.

Cyrus Shepard probó a pulsar ese botón en su propio sitio y [publicó lo que midió](https://signal.zyppy.com/p/we-opted-out-of-google-ai-search). Es el único experimento de este tipo que conozco, así que lo cuento con todas las cautelas:

- **La salida es inmediata y la vuelta también.** En menos de una hora pasó de 500-1.000 impresiones diarias en funciones de IA a cero, y al reactivarlo, 28 días después, volvieron casi igual de rápido. Esas impresiones eran en torno al 10 % del total de su sitio.
- **El clic en una respuesta de IA no fue marginal.** Estima un CTR de unos 0,9 % (rango de 0,7 a 1,1 %), más del doble del 0,4 % que tenía el sitio de media en Google. Como Search Console no separa el tráfico de IA, lo calculó comparando los periodos con y sin la opción activa, así que es una estimación estadística y no un dato directo.
- **Efecto halo.** Con el sitio en las respuestas de IA, también subió algo el CTR de sus resultados orgánicos (en torno a un 2,3 %), sobre todo en las URLs con más presencia en IA. Su hipótesis es que ver tu marca dos veces en la misma página genera confianza.
- **El resultado:** según sus cálculos, las funciones de IA de Google explicaban entre el 20 y el 23 % de los clics totales de su sitio. Decidieron volver a activarlo.

Los límites son los suyos y conviene respetarlos: un solo sitio, un solo experimento, y un sitio que ya había trabajado para que lo citaran las IA, lo que probablemente infla el resultado. No lo extrapolaría a una web sin esa presencia. Tampoco contradice los estudios de caída de clics que recojo en [zero-click y caída del CTR por la IA](https://emirodgar.com/zero-click-caida-ctr-ia): que los clics de media bajen no quiere decir que, en tu web, los pocos que llegan desde la respuesta sean irrelevantes. Si estás valorando salir, mide primero cuánto te llega desde esas funciones, y no lo decidas por miedo.

## Qué haría yo

1. **Comprobar lo básico.** Páginas indexadas, con fragmentos permitidos y con el contenido en el HTML inicial.
2. **Escribir para subpreguntas.** Para tus temas principales, lista las subpreguntas y cubre cada una con un pasaje que se entienda suelto.
3. **Mirar Search Console cada semana.** No para optimizar un número, sino para detectar caídas pronto.
4. **Segmentar el tráfico y la conversión.** Si te llega tráfico desde Google tras una respuesta de IA, es más probable que el clic sea más profundo en el embudo. Google afirma que los clics desde páginas con AI Overviews son de mayor calidad, y yo lo trataría como hipótesis a comprobar en tu web.
5. **Reforzar lo que no controlas.** Marca, menciones y audiencia propia.

## Conclusiones

- AI Mode es una pantalla de respuesta con fan-out, ya disponible en España y opcional.
- Google dice que no hay optimizaciones especiales: indexación, fragmentos y buen contenido.
- Su tráfico se suma a Search Console, y las herramientas externas que lo miden por API no miden AI Mode.
- Cada respuesta puede ser distinta por usuario, así que mide tendencias y no posiciones.

Es el mismo SEO de siempre, pero con una pregunta más: si te citan y qué hacen después.

Si te preocupa cómo afecta a tu web, lo trabajo dentro de mi [servicio de consultoría GEO](https://emirodgar.com/consultor-geo).

*Este artículo forma parte de la guía [AI Overviews en Google qué significa para editores y marcas en 2026](https://emirodgar.com/ai-overviews-google-publishers).*

*Este artículo forma parte de la guía de referencia [Qué es GEO](https://emirodgar.com/que-es-geo).*
