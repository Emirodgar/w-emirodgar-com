---
title: Zero-click y caída del CTR con la IA, cómo medirla y explicarla
description: Las respuestas de IA en Google reducen los clics a las webs. Te cuento qué dicen los estudios de Pew y Ahrefs, cómo comprobar si te está pasando a ti y cómo explicárselo a un cliente o a dirección.
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
date: 08-10-2026
date_modified: 25/12/2026
folder: geo
permalink: zero-click-caida-ctr-ia
primary_cluster: google-ai

---

Tus impresiones se mantienen, tu posición también, y los clics bajan. Es la conversación que más se repite con clientes desde que Google enseña respuestas de IA en la página de resultados. Tiene nombre, **zero-click** (búsquedas que se resuelven sin salir de Google), y hay datos para explicarla. También hay trampas para quien los usa mal.

## Qué dicen los estudios

Tres fuentes que conviene conocer, con sus límites:

**Pew Research Center** analizó 68.879 búsquedas de 900 adultos de EE. UU. en marzo de 2025 y publicó sus [resultados en julio de 2025](https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/):

- Con resumen de IA, los usuarios hicieron clic en un enlace tradicional en el **8 %** de las visitas. Sin resumen, en el **15 %**.
- Solo el **1 %** de las visitas incluyó un clic en un enlace dentro del propio resumen.
- La sesión terminaba en esa página en el 26 % de las visitas con resumen, frente al 16 % sin él.

Pew volvió sobre el tema el [7 de diciembre de 2026](https://www.pewresearch.org/short-reads/2026/12/07/americans-increasingly-say-they-see-ai-summaries-in-search-results/), esta vez con una encuesta a 5.166 adultos (agosto de 2026) y no con datos de navegación. El 59 % dice encontrarse resúmenes de IA en los buscadores con frecuencia, frente al 45 % de 2025, y el 77 % los ve al menos a veces. Entre los menores de 30 años la cifra frecuente sube al 76 %, y entre los mayores de 65 se queda en el 33 %. Es exposición declarada, no clics, pero confirma que la superficie donde se pierden esos clics no deja de crecer.

**Ahrefs** estudió 300.000 keywords con datos de Search Console, comparando [diciembre de 2023 con diciembre de 2025](https://ahrefs.com/blog/ai-overviews-reduce-clicks-update):

- En las keywords con AI Overview, el CTR del primer resultado en escritorio pasó de 0,073 a 0,016. Ahrefs lo expresa como una reducción del **58 %** sobre el CTR esperado.
- El efecto se reparte: **50,8 %** en la posición 2, **46,4 %** en la 3, **32,6 %** en la 5 y **19,4 %** en la 10.
- Limitaciones: es un análisis retrospectivo con dos años de diferencia, el CTR calculado es de escritorio, y son datos agregados de Search Console, no de usuarios individuales.

**El experimento con AI Mode**, que cuento en [qué significan las AI Overviews para editores](https://emirodgar.com/ai-overviews-google-publishers): al forzar las búsquedas a AI Mode, el porcentaje que acababa en una web externa cayó **18,8 puntos porcentuales**. Con las cautelas de una muestra joven y siete días de duración.

## Cómo leer estos datos

- **No son tu caída.** Son promedios. Tu pérdida puede ser mayor o inexistente según qué tipo de consulta te trae el tráfico.
- **Son sobre todo EE. UU. e inglés.** Pew es estadounidense, y en el estudio de Ahrefs no he visto desglose por mercado. No sé en qué medida se trasladan tal cual a España.
- **Dos números del mismo estudio no son comparables entre sí.** El 58 % de Ahrefs no equivale a la caída bruta de 0,073 a 0,016.
- **Las curvas clásicas de CTR ya no sirven sin matices.** Las que recogí en [tráfico y CTR en los resultados de Google](https://emirodgar.com/ctr-resultados-google) no distinguen si hay una respuesta de IA arriba.

Lo que sí sostienen los tres estudios es la dirección: cuando hay respuesta de IA, se hace menos clic en las webs.

Pero que el promedio baje no quiere decir que todas las webs bajen. Este es el rendimiento de un sitio en Search Console entre el 12 de julio y el 11 de octubre de 2026, en pleno auge de las respuestas de IA:

![Clics diarios de la búsqueda web en Search Console entre julio y octubre de 2026, con 9.008.645 clics en total y una tendencia al alza](https://emirodgar.com/cdn/images/posts/search-console-clics-crecimiento-auge-ia.png){:class="img-responsive"}

Se pasa de unos 85.000 clics diarios en julio a superar los 120.000 en octubre, con picos cercanos a 150.000, hasta sumar 9.008.645 clics en el periodo. Es un solo caso y no demuestra que a ti no te vaya a pasar, pero sí que crecer en este contexto es posible. Lo que cambia es que ya no basta con la tendencia general: hay que mirar qué consultas y qué secciones crecen y por qué.

El caso contrario también existe, y se ve sobre todo en portales **principalmente informacionales**, cuyo contenido responde preguntas que una respuesta de IA resuelve sin necesidad de visitar la web. Esta es la evolución del tráfico orgánico de uno de ellos entre finales de julio y finales de octubre de 2026:

![Caída progresiva del tráfico orgánico de un portal informacional entre julio y octubre de 2026, de unos 40.000 a unos 19.000 tras un pico de 108.000 a mediados de agosto](https://emirodgar.com/cdn/images/posts/search-console-caida-progresiva-trafico-portal-informacional-ia.png){:class="img-responsive"}

Tras un pico puntual cercano a los 108.000 a mediados de agosto, la curva no vuelve al punto de partida: se instala en una **pérdida lenta y constante** que la lleva de unos 40.000 a unos 19.000, más de la mitad. No hay un día de caída brusca que señalar, que es lo que suele delatar un problema técnico o una penalización. Es una erosión semana a semana, la que encaja con la canibalización de las respuestas de IA sobre este tipo de consultas. Sigue siendo una hipótesis que hay que contrastar con los pasos de abajo, pero el patrón es el que describen los estudios.

Hay un dato más general. Según SparkToro y Similarweb, citados por Kevin Indig en Growth Memo (octubre de 2026), las búsquedas sin clic pasaron del 60,45 % de las búsquedas en Google en EE. UU. en 2024 al 68,01 % a principios de 2026. SparkToro estima además que solo alrededor de un tercio de las búsquedas de 2026 genera algún clic. Es de nuevo Estados Unidos, así que no lo traslades sin más a España.

Y una pista para no dar por perdida esa visita: SparkToro y Similarweb siguieron durante siete días el comportamiento de usuarios tras recibir una recomendación de marca de una IA, y las visitas **directas** a esas marcas subieron. Es decir, parte de la influencia de la IA puede estar apareciendo en la columna de tráfico directo, no en la de IA ni en la de búsqueda. Es un estudio concreto y habría que ver si se repite en tu mercado, pero sirve para no leer el tráfico directo como ruido.

## Lo que dejó el lanzamiento en Francia, con Search Console delante

Google activó AI Overviews y AI Mode en Francia el 22 de julio de 2026. Es una fecha concreta y, con el informe de IA generativa de Search Console ya disponible, lo más parecido a un experimento natural que tenemos. Glenn Gabe [analizó varios sitios franceses](https://www.gsqi.com/marketing-blog/google-ai-overviews-roll-out-in-france-impact/) y el resultado no es uniforme:

- **Caídas inmediatas.** En el caso más claro, los clics pasaron de unos 750 diarios a unos 400 el mismo día, con las impresiones estables, y el CTR de un 2 % a un 1,1 %. En otro sitio YMYL, de unos 80 clics diarios a unos 25.
- **Doble caída.** En varios sitios YMYL hubo un primer golpe el 22 de julio y otro unas dos semanas después. Gabe lo interpreta como Google ampliando los tipos de consulta con AI Overview, algo que él mismo plantea como hipótesis.
- **Sitios que no se movieron.** Dos de los cinco ejemplos mantuvieron clics y CTR estables, con un aumento claro de las impresiones de IA generativa. Es la misma idea de arriba: el promedio baja, pero tu web puede ir por otro lado.
- **La posición media se vuelve errática.** En casi todos los sitios la posición "baila" desde el día del lanzamiento. Su explicación probable es que una cita dentro de un AI Overview colapsado solo cuenta impresión cuando alguien lo expande, y entonces se mezcla con tu posición en los enlaces azules. Por eso no usaría la posición media como indicador ([ya lo explico aquí](https://emirodgar.com/posicion-media-search-console-kpi)).

Son pocos casos, elegidos por un consultor de su cartera y de un solo país. Sirven como método, no como estadística. El método se puede copiar: filtra Search Console por país, mira el informe de IA generativa para ver el día en que sube, y compara clics, impresiones y CTR en el rendimiento de búsqueda. Después revisa en la SERP real qué consultas perdieron clics y cómo se muestra el AI Overview. Para España, el punto de partida sería el lanzamiento de [AI Mode](https://emirodgar.com/google-ai-mode-seo), con la cautela de que es una función opcional y el corte es menos nítido.

## El tráfico de la web abierta baja, y no solo por Google

SparkToro y Similarweb publicaron el 10 de noviembre de 2026 [un análisis del tráfico a los millones de sitios más visitados](https://sparktoro.com/blog/new-research-traffic-to-the-open-web-has-fallen-24-in-5-years/) entre 2021 y 2026 con su panel global de navegador, móvil y escritorio:

- **El reparto no ha cambiado mucho.** Los 100 sitios más grandes ganan en torno a un 3 % de cuota, algo mucho más leve de lo que temía el autor del estudio. El tráfico no se está concentrando en las grandes plataformas dentro del navegador.
- **El volumen total sí ha bajado.** Las visitas a esos sitios tocaron techo en el primer trimestre de 2022 (2,243 billones) y en el tercero de 2026 están un 12,2 % por debajo (1,970 billones). El mínimo fue en el primer trimestre de 2026, un 14,7 % por debajo.
- **Las visitas por usuario caen más.** Con unos 24 % más de personas en la web (de 4.950 a 6.150 millones según DataReportal), las visitas por usuario bajan un 29,2 %.

Los propios autores avisan de que no saben la causa. Puede ser el uso de apps, buscadores, IA y redes que evitan visitar webs, o el final del pico de uso de la pandemia. Tampoco mide apps y es un dato mundial: el descenso en EE. UU., Reino Unido o la UE puede quedar tapado por el crecimiento de otras regiones. Lo que me parece útil retener es que la caída de tráfico que ves en tu web no es solo un asunto de AI Overviews: es un contexto en el que hay menos visitas por persona, y eso pesa al fijar objetivos.

## Más exposición, los mismos clics, y un tráfico que convierte mejor

Otros datos recogidos en la edición de septiembre de 2026 de la newsletter Seopatía, que ayudan a no leer solo el CTR:

- **SparkToro** (con datos de Similarweb) sitúa las búsquedas sin clic de Google en EE. UU. en el 68 % a principios de 2026, frente al 60 % de 2024 y el 49 % de 2019.
- **Seer Interactive** aporta un matiz: las páginas citadas dentro de un AI Overview duplicaron sus impresiones en la segunda mitad de 2025 mientras sus clics se mantenían estables. Más exposición, no más visitas. Por eso el CTR cuenta cada vez menos de la película.
- **No todas las consultas activan un AI Overview por igual.** Seer lo ve en el 36 % de las informativas, pero en el 95,4 % de las comparativas y el 85,9 % de las formuladas como pregunta. El tracker de cobertura de AI Overviews de LLM Pulse, que usa prompts genéricos en forma de pregunta, marcaba un 90,62 % en septiembre de 2026. Cuanto más se parece la búsqueda a una conversación, más probable es la respuesta con IA.
- **El tráfico que llega desde la IA es pequeño, pero convierte.** Según Adobe, el tráfico de IA hacia ecommerce en EE. UU. creció un 393 % interanual en el primer trimestre de 2026, y en marzo esas visitas convertían un 42 % mejor que el resto de canales (un año antes, un 38 % peor) y pasaban un 48 % más de tiempo en la web. En volumen sigue siendo poco: Chartbeat midió que ChatGPT envió unos 1.200 millones de visitas a medios entre septiembre y noviembre de 2025, menos del 1 % de sus visitas de referencia.

Todo EE. UU., y parte de los datos vienen de proveedores de herramientas, así que valen para ver la dirección, no para fijar objetivos. La lectura que hago: en volumen la IA es un canal pequeño, en influencia sobre la decisión no, y parte de esa influencia se te atribuirá a búsqueda de marca o a directo.

## Primeros datos de clics desde la IA en Search Console

Desde el 1 de diciembre de 2026, el [informe de IA generativa de Search Console](https://emirodgar.com/informe-ia-generativa-search-console) da clics y CTR de AI Overviews y del Modo IA, con datos desde el 18 de mayo. Siege Media lo descargó ese mismo día para 143 sitios de sus clientes y socios y publicó [los primeros benchmarks](https://www.siegemedia.com/research/google-ai-ctr) (de septiembre a noviembre de 2026, comparado con los tres meses anteriores):

- **Los clics de IA se mantuvieron (+1 %) mientras los de la búsqueda clásica caían un 14 %.** Interanual, los clics de Google cayeron un 28 % en el sitio mediano, y solo el 21 % de los sitios creció.
- **La IA ya trae 1 de cada 7 clics de Google** (13,6 % en el sitio mediano). Pero la cuota sube sobre todo porque baja lo demás, no porque la IA mande más visitas.
- **En el conjunto del sitio, un enlace en la IA recibe un 17 % menos de clics** que un resultado normal (CTR del 1,07 % frente al 1,46 %).
- **Página a página, la IA gana.** Comparando cada página consigo misma, el CTR desde la IA es mayor en todos los tipos de página salvo la home; en artículos y guías, 1,4 veces más.
- **Depende del sector.** En casi todos, alrededor del 1 % de quien ve el enlace en la IA hace clic. La diferencia está en los resultados normales: en finanzas casi nadie hace clic (0,49 %) y la IA sale ganando; en salud se hace mucho más (2,61 %) y la IA sale perdiendo. SaaS y ecommerce son los que más clics de IA ganaron (+18 % y +15 %).
- **Las visitas desde herramientas de IA convierten casi el doble** (1,96 veces) que las de Google orgánico, aunque son menos de 3 por cada 100 orgánicas. Ojo: GA4 mete AI Overviews y Modo IA dentro de orgánico, así que ese dato es de asistentes como ChatGPT, no de la IA de Google.

Es una muestra de clientes de una agencia, mayoritariamente de EE. UU., y con grupos pequeños por sector, así que vale para orientarse. Lo que sí haría ya es lo que proponen: poner los clics de IA en una línea propia del informe mensual, porque casi un tercio de los sitios ganó clics de IA mientras perdía clics clásicos, y mezclados no se ve.

## Cómo comprobar si te está pasando a ti

Antes de culpar a la IA, descarta lo demás. Mi orden de trabajo en Search Console:

1. **Compara dos periodos largos** (por ejemplo, 3 meses con los 3 anteriores y con el mismo periodo del año pasado) para quitar estacionalidad.
2. **Separa consultas de marca y de no marca.** Las de marca suelen resistir mejor. Con [regex en Search Console](https://emirodgar.com/regex-google-search-console) puedes montar el filtro en un minuto.
3. **Separa consultas informacionales de comerciales.** Si el CTR cae sobre todo en "qué es", "cómo" y "por qué", y mucho menos en "comprar" o "precio", el patrón encaja con la IA.
4. **Mira impresiones, clics, CTR y posición juntos.** Impresiones estables o al alza, posición similar y clics a la baja es el patrón típico. No es una prueba, pero es compatible. Una caída de impresiones apunta a otra cosa.
5. **Descarta lo técnico y lo algorítmico:** fechas de core updates, errores de indexación y cambios en el sitio. Si coinciden, la IA no es la única sospechosa.
6. **Mira el informe de IA generativa** para saber en cuántas impresiones apareces en esas funciones. Cómo leerlo está en [cómo sacar partido a ese informe](https://emirodgar.com/informe-ia-generativa-search-console).
7. **Contrasta con GA4.** Los datos de ambas herramientas nunca coinciden del todo, y [aquí explico por qué](https://emirodgar.com/datos-gsc-ga4).

Con todo eso tendrás una hipótesis defendible. No una certeza.

## Qué medir en su lugar

Si el clic baja, el CTR deja de ser el mejor termómetro. Lo que yo pondría al lado:

- **Conversiones e ingresos por página de destino**, no solo sesiones.
- **Tráfico y búsquedas de marca**, que es demanda propia y no depende de una respuesta de IA. Junto a las visitas directas, es donde antes puede notarse la influencia de la IA.
- **Exposición**, es decir, cuántas veces apareces, aunque no te pulsen. La [posición media por sí sola engaña](https://emirodgar.com/posicion-media-search-console-kpi), igual que el CTR aislado.
- **Valor por sección** de la web, para saber qué parte del tráfico perdido te importaba de verdad. El método está en el post del informe de IA generativa.

Y una hipótesis a comprobar, no a dar por buena: Google afirma que los clics que sí llegan desde páginas con AI Overviews son de mayor calidad. Contrástalo con tu conversión por segmento antes de repetirlo a nadie.

## Cómo explicárselo a un cliente o a dirección

La conversación que mejor me ha funcionado no empieza con una excusa. Una estructura que uso:

1. **Qué ha cambiado en el mercado.** Dos o tres datos con su fuente, dichos con sus límites.
2. **Qué parte de tu caída encaja.** Enseña el patrón: impresiones estables, clics a la baja, y en qué tipo de consultas.
3. **Qué parte no encaja.** Si hay otras causas, dilo.
4. **Qué mediremos a partir de ahora.** Conversiones, marca y exposición, no solo tráfico.
5. **Qué vamos a hacer.** Pocas acciones, con responsable y fecha.

Un matiz de tono. No prometas recuperar el tráfico de 2023, porque nadie sabe si volverá. Promete lo que sí controlas: qué consultas priorizar, qué contenido es citable y qué cuenta como éxito.

## Qué haría con el contenido

- **Priorizar consultas que una respuesta no resuelve:** comparar, decidir, comprar, ver, reservar o contratar.
- **No obsesionarse con el tráfico informacional puro** que ya no deja clics y no convierte. Mantenerlo si construye marca o te hace citable, y revisar si compensa el esfuerzo.
- **Escribir para que te citen**, como cuento en [cómo escribir contenido citable](https://emirodgar.com/contenido-citable-query-fan-out).
- **Reforzar la demanda de marca** y los canales propios, como el correo.
- **No poner todos los huevos en Google.** Reddit, YouTube o la prensa también alimentan respuestas, y lo cuento en [las fuentes que alimentan las citas de la IA](https://emirodgar.com/wikipedia-podcasts-reddit-citas-ia).

## Conclusiones

- Los estudios apuntan, con límites, a que una respuesta de IA reduce los clics: Pew midió un 8 % frente a un 15 %, y Ahrefs una caída del 58 % en la primera posición.
- Son promedios en EE. UU.; tu caída puede ser distinta.
- Antes de atribuirlo a la IA, compara periodos, separa marca y no marca, informacional y comercial, y descarta causas técnicas.
- Mide también conversión, marca y exposición, no solo clics.
- Explícalo con datos, con límites y con un plan.

El clic es solo una de las formas en que una web aporta valor. Ahora toca medir el resto.

Si tienes que explicar una caída y no sabes qué parte se debe a la IA, puedo ayudarte a separarla con una [auditoría GEO](https://emirodgar.com/auditoria-geo).

*Este artículo forma parte de la guía [AI Overviews en Google qué significa para editores y marcas en 2026](https://emirodgar.com/ai-overviews-google-publishers).*

*Este artículo forma parte de la guía [El SEO en la era de la IA - Cómo optimizar para los modelos de lenguaje](https://emirodgar.com/seo-inteligencia-artificial).*

*Este artículo forma parte de la guía [Medir tu visibilidad en IA sin engañarte](https://emirodgar.com/medir-visibilidad-ia).*
