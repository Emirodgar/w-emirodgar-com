---
title: Cómo sacar partido al informe de IA generativa de Search Console
description: El informe de IA generativa de Search Console ya da impresiones, clics, CTR y grupos de consultas, pero cruzado con tráfico y negocio permite medir cuánta exposición tienes. Te cuento el método de Harry Clarkson-Bennett, qué le añado y cómo encaja con mi dashboard.
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
date: 01-10-2026
date_modified: 25/12/2026
folder: geo
permalink: informe-ia-generativa-search-console
primary_cluster: geo-analytics

---

Google ya enseña en Search Console cuántas veces aparece tu contenido en sus funciones de IA generativa (AI Overviews y Modo IA). Era lo que llevábamos tiempo pidiendo y, al abrirlo, la reacción habitual era de decepción: no había clics y tampoco consultas. Desde el 1 de diciembre de 2026 eso ha cambiado en parte, y lo cuento en [la sección de novedades](#novedades-diciembre-2026).

[Harry Clarkson-Bennett](https://www.searchenginejournal.com/author/harry-clarkson-bennett/), que trabaja SEO en un medio, publicó esta semana en Search Engine Journal un método para convertir ese informe en algo que se pueda llevar a una reunión de negocio. Lo cuento a mi manera, con lo que creo que funciona, lo que matizo y cómo lo he visto en medios.

## Qué te da el informe (y qué no)

Cuando salió, el informe daba **visibilidad** y nada más. Cuenta impresiones, y según John Mueller, un enlace mostrado directamente cuenta aunque nadie lo pulse, mientras que uno que requiere activación cuenta solo cuando se activa. Es decir, una impresión no es una lectura ni un clic perdido.

Lo que no tenías (y cómo está ahora):

- Clics, así que no sabías cuántas visitas te traía la IA. Ya están, junto con el CTR medio.
- Consultas, así que no sabías con qué búsquedas aparecías. Siguen sin estar una a una, pero ahora hay grupos de consultas de IA.
- Valor de negocio, que es lo que le importa a quien paga. Esto no lo va a dar nunca Search Console.

## Lo que cambió el 1 de diciembre de 2026 {#novedades-diciembre-2026}

Google [anunció varias novedades](https://developers.google.com/search/blog/2026/12/the-ai-search-conversation) en Search Console a la vez, y en el Search Central Live de Zúrich el equipo de Google explicó cómo leerlas (lo [resumió Aleyda Solís](https://www.aleydasolis.com/en/ai-search/key-ai-search-insights-google-search-central-zurich-2026/)). Lo que más afecta a este informe:

- **Clics y CTR medio en el informe de IA generativa.** Ya puedes ver qué páginas reciben visitas desde AI Overviews y Modo IA. El clic cuenta cuando el usuario va a tu web desde la respuesta.
- **Grupos de consultas de IA en el informe de Estadísticas (Insights).** Las búsquedas en el Modo IA son de media tres veces más largas que las tradicionales y casi todas son únicas, así que Google no las enseña una a una: las agrupa por intención en listas de principales y en tendencia.
- **Cuota de impresiones.** Para cada grupo de consultas te dice qué parte de las respuestas de IA de Google te muestra. Es el dato que más me interesa: una cuota baja en un tema central de tu negocio te señala dónde falta contenido que lo cubra bien.
- **Plataformas sociales.** Si vinculas tus cuentas de YouTube, Instagram, TikTok o X como propiedades de plataforma, ves también cómo aparecen en las respuestas de IA, sin necesidad de web.
- **Grupos de propiedades.** Una vista que suma Búsqueda, Discover y Google News de todas tus propiedades, con un desglose solo para las funciones de IA. Se está activando de forma gradual.

Dos detalles técnicos que evitan sustos al leer los datos. Una impresión en IA se cuenta cuando tu enlace se ve en pantalla sin que el usuario tenga que desplegar nada. Y el gráfico y la tabla pueden no cuadrar: el gráfico agrega por sitio y la tabla por página, de modo que si una respuesta muestra tres enlaces tuyos, el gráfico suma una impresión y la tabla tres.

Cómo lo usaría yo: mira primero las páginas con CTR alto desde IA para entender qué tienen en común, después las que suben, y comprueba si la subida se sostiene o es un pico estacional. Y cruza los grupos de consultas con tu mapa de temas: si un tema que esperabas no aparece, ahí tienes el hueco.

### Desde el 9 de diciembre, también en la API {#api-ia-generativa}

Una semana después, Google [llevó estos datos a la API de Search Console](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms?hl=es). Para quien trabaja con dashboards es la novedad que más tiempo ahorra:

- **Un parámetro nuevo, `scope`.** Si en la consulta a la API Search Analytics le das el valor `generativeAi`, devuelve clics, impresiones y CTR de las funciones de IA generativa, los mismos que ves en el informe. Sin ese parámetro todo sigue funcionando igual, así que no rompe ninguna integración.
- **Histórico desde el 18 de mayo de 2026**, para web, web multimodal y Discover.
- **Sin consultas ni posición media**, igual que en la interfaz. Puedes agrupar por página, país, dispositivo o fecha.
- **Sin filas cuando no hay datos.** Si una propiedad no tiene impresiones en IA en el periodo, la respuesta llega vacía, como ya pasaba con Discover y News. Conviene tenerlo en cuenta para no confundir un hueco con un error.
- **Propiedades de plataforma en la API.** Las cuentas de YouTube, Instagram, TikTok o X vinculadas aparecen en `sites.list` con el prefijo `sc-creator-profile:` y con un objeto `platformProperty` que indica la red y el nombre de la cuenta. También entran en la exportación masiva a BigQuery.

Una consulta mínima para sacar las páginas con más impresiones en IA de un mes sería así:

```json
{
  "startDate": "2026-11-01",
  "endDate": "2026-11-30",
  "type": "web",
  "scope": "generativeAi",
  "dimensions": ["page"],
  "rowLimit": 10
}
```

La consecuencia práctica para el método que cuento más abajo: ya no dependes de la exportación manual de 1.000 filas, que en webs grandes era solo una muestra. Con la API puedes paginar y sacar todas las páginas, y programar la extracción cada semana para vigilar las caídas de las que hablo justo después.

### Lo que dicen los primeros datos agregados (270 dominios)

Amsive [revisó el informe de IA generativa de 270 dominios de EE. UU.](https://www.amsive.com/insights/seo/googles-generative-ai-report-a-270-domain-review/) de 13 sectores, entre junio y noviembre de 2026. Lo hicieron con la exportación manual (las 1.000 páginas principales de cada dominio, antes de que existiera la API), así que ellos mismos lo tratan como datos orientativos. Lo que más me ha llamado la atención:

- **La IA gana peso porque cae todo lo demás.** Su cuota de clics sobre el total de la búsqueda web pasó del 11,6 % al 14,4 %, y la de impresiones del 14,0 % al 22,1 %. Pero los clics desde IA solo crecieron un 1,7 %, mientras los clics totales de búsqueda bajaron un 18 %. Si alguien te enseña que la IA "ya es el 14 % de tus clics", pregunta qué ha pasado con el 86 % restante.
- **El CTR desde IA es muy inestable**, incluso dentro de un mismo sector. Antes de fijar un KPI de CTR en IA, yo miraría unos cuantos meses de datos propios.
- **Hacer clic necesita un motivo.** El CTR medio desde IA fue del 0,97 %, pero las páginas de eventos y webinars llegaron al 3,87 %, los directorios al 2,32 % y las calculadoras al 1,70 %. Son páginas que ofrecen algo que la respuesta no puede darte: inscribirte, encontrar un proveedor o calcular tu caso.
- **Casi todo el clic es móvil:** el 79,8 % de los clics desde IA, con el 53,9 % de las impresiones.
- **Las URL con parámetros se quedan atrás.** Casi cuatro de cada cinco URL con parámetros tuvieron menos de 600 impresiones en IA en todo el periodo, y los PDF también salieron peor parados (86,4 %). Si ves versiones con `utm_` en el informe, revisa a cuál apuntan tus enlaces internos y cuál elige Google como canónica: puedes estar repartiendo impresiones entre copias de la misma página.

Lo que comparto de sus conclusiones es la advertencia final: con tantos datos nuevos es fácil acabar montando un cuadro de mando enorme que no explica nada. Yo usaría los datos agregados para seguir la tendencia y reservaría el detalle por página para investigar problemas concretos. Para la parte de CTR y clics perdidos, lo amplío en [zero-click y caída del CTR con la IA](https://emirodgar.com/zero-click-caida-ctr-ia).

Aun así, para el autor es útil porque es dato de primera mano de la interfaz de IA más usada del mundo. Eso sí, hay que cruzarlo con más cosas.

Y hay otra razón para abrirlo con cierta frecuencia. Como el informe solo te da impresiones, una caída es casi la única señal de que algo ha cambiado: puede ser algo de tu web, del rastreo o de cómo Google muestra la IA, y el informe no te dirá cuál. Así se ve una caída de impresiones en el informe de IA generativa:

![Caída brusca de impresiones en el informe de IA generativa de Search Console en los últimos días del gráfico](https://emirodgar.com/cdn/images/posts/search-console-caida-informe-ia-generativa.png){:class="img-responsive"}

Si no revisas tus datos cada cierto tiempo, te enteras tarde de problemas que han podido ocurrir sin que lo supieras. Revisarlo de forma periódica, por ejemplo cada semana, te permite empezar a investigar cuando la caída tiene días y no meses.

También conviene saber cómo es una evolución normal para no dar la voz de alarma por un simple vaivén. Este es otro gráfico del mismo informe, con datos de unos tres meses (del 12 de julio al 10 de octubre de 2026):

![Evolución diaria de impresiones en el informe de IA generativa de Search Console entre julio y octubre de 2026, con 1,28 millones de impresiones en total](https://emirodgar.com/cdn/images/posts/search-console-impresiones-informe-ia-generativa.png){:class="img-responsive"}

Se ven dos cosas. La primera, una tendencia al alza: se pasa de unas 12.000 impresiones diarias a mediados de julio a rondar las 15.000-20.000 en octubre, hasta sumar 1,28 millones en el periodo. La segunda, un patrón semanal muy marcado, con valles y picos que se repiten cada pocos días, y algún pico puntual aislado como el de principios de agosto. Por eso una bajada de un día no significa nada, y lo que hay que vigilar es que la tendencia se rompa durante varios días seguidos.

La tendencia también se puede romper hacia arriba. Este es el mismo informe en otro sitio, entre septiembre y diciembre de 2026: impresiones casi planas durante dos meses y, a partir del 14 de noviembre, una subida fuerte que se mantiene. Coincide con la [core update de noviembre](https://emirodgar.com/google-core-update):

![Informe de IA generativa de Search Console con impresiones casi planas entre septiembre y principios de noviembre de 2026 y una subida fuerte y sostenida a partir del 14 de noviembre, coincidiendo con la core update](https://emirodgar.com/cdn/images/posts/search-console-ia-generativa-subida-core-update.png){:class="img-responsive"}

Lo que quiero destacar es que ese crecimiento no se gana el día del cambio de algoritmo. Llega a las webs que ya estaban preparadas para aprovecharlo: con contenido citable, bien estructurado y sin problemas de rastreo. Por eso el trabajo de [GEO](https://emirodgar.com/que-es-geo) hay que hacerlo antes de que Google mueva ficha, no después.

Si operas en varios mercados, te interesa saber que los informes de rendimiento de Search Console ya permiten [seleccionar varios países a la vez en el filtro de país](https://emirodgar.com/datos-gsc-ga4). Así puedes agrupar, por ejemplo, España y México y ver su rendimiento combinado en lugar de ir país por país. Durante meses lo que faltaba, como se quejaba Barry Schwartz en Search Engine Roundtable, eran los clics en el informe de IA. Ya están (ver [novedades](#novedades-diciembre-2026)).

### Cómo cuenta Google la posición y las impresiones

Antes de interpretar cualquier cifra conviene saber cómo la calcula Google. Chris Long [resumió en LinkedIn](https://www.linkedin.com/posts/chris-long-marketing_all-seos-should-read-googles-guide-on-how-share-7518286987615862784-_N5c/) lo que más le llamó la atención de la documentación de Google sobre impresiones, posición y clics, y estas son las reglas que más afectan a lo que ves en Search Console:

- **AI Overviews: una única posición.** Si tu URL sale en una AI Overview, se registra como posición 1 aunque aparezca la última de la lista.
- **AI Mode: posición relativa.** Aquí sí cuenta dónde estás dentro de la respuesta, probablemente de izquierda a derecha o de arriba abajo, como en los resultados clásicos.
- **Gana la posición más alta.** Si apareces en una AI Overview y también en el resultado tradicional (por ejemplo, el quinto), se informa de la mejor.
- **Todo se suma en la canónica.** Google consolida clics e impresiones en la URL canónica que elija, así que si cambia tu canónica o Google escoge otra, cambian también tus datos por página.
- **Las preguntas de seguimiento en AI Mode cuentan como consultas nuevas.** Las consultas internas que Google lanza para construir la respuesta (el query fan-out) no se informan.
- **Discover no tiene posición.** Sus resultados no se agrupan por propiedad, de modo que varios resultados de un mismo sitio suman impresiones por separado.
- **Las imágenes se numeran de izquierda a derecha y de arriba abajo.**

La consecuencia práctica es que una "posición 1" en una AI Overview no equivale a ser el primer resultado de la web, así que no compares esa posición con la de tus páginas en la búsqueda clásica. Es un resumen de segunda mano: para los detalles, la fuente es la documentación de Google.

## El método: de la visibilidad a la exposición comercial

La idea es calcular una puntuación de 0 a 100 por cada sección de la web (subcarpeta) combinando cuatro datos:

1. **Visibilidad (V):** impresiones de IA por sección, a partir de la exportación de páginas del informe. Ojo: la exportación se corta en 1.000 filas, así que en webs grandes es una muestra. Conviene comprobar qué parte del total representa, o sacar los datos [desde la API](#api-ia-generativa), que ya no tiene ese límite.
2. **Sustitución (S), opcional:** qué porcentaje de tus consultas importantes activa una AI Overview. No dice que se haya perdido un clic, solo que estás expuesto.
3. **Dependencia de tráfico (T):** qué parte de las sesiones de esa sección viene de búsqueda orgánica.
4. **Valor comercial (C):** cuánto negocio genera esa sección. Una sola métrica (ingresos, suscripciones, leads) y la misma para todas.

La fórmula es una media geométrica: `(V × S × T × C)^(1/4)`, o `(V × T × C)^(1/3)` si no tienes datos de sustitución. Si no los tienes, no pongas un cero, déjalo en blanco, porque un cero significa que mediste y no encontraste nada.

Lo bueno de la media geométrica es que una sección con mucha visibilidad pero poco negocio no sale con una exposición alta, y al revés. En su ejemplo, Negocios tiene mucha visibilidad y más ingresos, Tecnología tiene visibilidad parecida y bastantes menos ingresos, y Deportes tiene poca visibilidad pero una parte importante de los ingresos.

### Exposición no es riesgo

Dos secciones con la misma exposición pueden tener un riesgo muy distinto. Para acercarse al riesgo propone una puntuación de **resiliencia**: la media de cuatro datos.

- **Búsquedas de marca:** qué parte de la demanda orgánica es por tu marca.
- **Audiencia directa:** cuánto tráfico llega sin intermediarios.
- **Audiencia recurrente:** cuánta gente vuelve.
- **Defendibilidad del contenido:** lo difícil que es copiar o sustituir tu contenido, puntuado de 0 a 100 con criterio propio (unicidad, esfuerzo, experiencia, información propia).

Cuanto más alta, mejor protegida está esa sección frente a la intermediación de la IA.

### Los logs del servidor como señal de demanda

Como extra, propone analizar los logs del servidor para ver qué rastreadores de IA acceden a qué secciones y cada cuánto. Lo más útil es separarlos por función: bots de entrenamiento, de búsqueda y de recuperación. Una advertencia que comparto: los logs prueban el acceso, no el uso. Que un bot de entrenamiento pida una URL no demuestra que ese contenido se haya usado para entrenar un modelo.

Cruzado con el valor del contenido, esto sirve para ver dónde la IA es una amenaza y dónde puede haber una oportunidad, por ejemplo de licenciar contenido. Eso enlaza con lo que contaba sobre [el programa con el que Google empieza a pagar a los editores](https://emirodgar.com/google-paga-editores-ia), y con [cómo monetizar la visibilidad de tu contenido en IA](https://emirodgar.com/monetizar-visibilidad-ia). Y con los logs a la vista, decidir qué bloquear es más fácil: yo ya expliqué [cómo segmento qué bots bloquear](https://emirodgar.com/segmentar-bloqueo-bots) y [cómo bloquear el rastreador de las IA](https://emirodgar.com/bloquear-rastreador-ia). Si quieres saber qué leen, tienes [qué leen los bots de la IA](https://emirodgar.com/que-leen-los-bots-de-la-ia).

## Lo que he visto en medios

El método está pensado desde un medio y es donde mejor se entiende. Llevo años trabajando SEO en periódicos y medios digitales, y hay dos cosas que se repiten:

- **La dependencia de Google es enorme y desigual.** En [el periódico nuevo con Angular que recojo en mis casos de éxito](https://emirodgar.com/casos-exito-seo#periodico-angular), Google News y Discover llegaron a ser la principal fuente de captación, con días de más de 300.000 clics orgánicos. Cuando un medio depende tanto de un solo canal, la variable T de la fórmula pesa mucho, y una sección dependiente de Discover no se parece a una con lectores que vuelven. Sobre cómo se comporta ese canal, tienes [cómo conseguir visibilidad en Google Discover](https://emirodgar.com/google-discover-visibilidad).
- **Las secciones no valen lo mismo.** No es lo mismo el tráfico de actualidad que el de las secciones que generan suscripciones o ingresos publicitarios altos. Por eso me gusta la idea de poner el mismo KPI en todas, porque obliga a salir del "mucho tráfico" y mirar cuánto aporta cada parte. Lo de la defendibilidad lo veo con claridad en medios: la información propia y la cobertura local son mucho más difíciles de sustituir con una respuesta de IA que una nota genérica de agencia.

Esto también conecta con [qué significan las AI Overviews para editores y marcas](https://emirodgar.com/ai-overviews-google-publishers): el tráfico que pierdes no se reparte por igual entre todas las secciones.

## Cómo encaja con mi dashboard

En mi newsletter, [Chuleta SEO](https://newsletter.chuletaseo.com/p/dashboard-seo-gratuito), tienes un dashboard SEO gratuito en Looker Studio que trabaja con datos de Search Console y de Google Analytics 4. Tiene un bloque de **Inteligencia Artificial** que mide el tráfico que llega desde plataformas de LLM y las búsquedas informacionales que pueden estar canibalizadas por las AI Overviews, además de un análisis de contenidos por clústeres o secciones.

Con la metodología de Clarkson-Bennett encaja en varias piezas:

- **La dependencia de tráfico (T):** el dashboard ya separa los canales, así que sacar el porcentaje de sesiones orgánicas por sección es directo.
- **Las secciones:** el análisis de contenidos por clústeres sirve para el mismo trabajo que las subcarpetas.
- **La sustitución (S):** el bloque de búsquedas informacionales potencialmente canibalizadas es una aproximación a esa variable.
- **El tráfico de IA:** te dice cuánto te llega ya desde asistentes, que es una forma de medir el lado positivo.

Dos aclaraciones para no vender más de lo que hay. El dashboard no incluye el informe de IA generativa de Search Console, así que las impresiones de IA tienes que sacarlas aparte. Y su bloque de IA se basa en datos de Search Console y GA4, no en logs del servidor. Para eso necesitas otra fuente. Lo que te da es la mitad del camino con datos que ya tienes a mano.

Para el resto de problemas de datos entre ambas herramientas, recuerda [por qué GA4 y Search Console nunca coinciden](https://emirodgar.com/datos-gsc-ga4). Y si estás empezando con el tráfico de IA, mi post de [SEO para IA](https://emirodgar.com/seo-inteligencia-artificial) explica cómo medirlo.

## Mi opinión: es un modelo, no una medida

Con el método hay que ser prudente:

- **Es una puntuación construida, no un dato.** Normalizar, multiplicar y sacar una raíz da un número cómodo, pero los pesos son una decisión del autor y la fórmula no está validada. Úsala para comparar secciones entre sí, no para presentar una cifra absoluta de riesgo.
- **Depende de la muestra.** Con el límite de 1.000 filas, el resultado en webs grandes puede cambiar bastante según lo que quede fuera. Ahora que hay clics, añádelos como contraste: una sección con mucha exposición y buen CTR desde IA no está en la misma situación que una que solo acumula impresiones.
- **La defendibilidad es subjetiva.** Dos personas puntuarán distinto la misma sección. Conviene fijar los criterios antes y que los puntúe más de una persona.
- **Los logs no prueban el uso.** Vale como señal de demanda, no como prueba.

Dicho esto, creo que la idea de fondo es acertada. Un informe de visibilidad no sirve para tomar decisiones hasta que lo cruzas con negocio, y casi nadie lo hace. Es la misma lógica de [medir con datos propios](https://emirodgar.com/predicciones-seo-2027) y de [probar con hipótesis](https://emirodgar.com/geo-empieza-a-probar), no de fiarse del número que te da la herramienta de turno.

Si lo pruebas, empieza por lo simple: exporta las páginas, agrúpalas por sección, añade una sola métrica de negocio y compara. Con eso ya sabes qué parte de tu web merece que le dediques más tiempo.

Este cruce de exposición y negocio también forma parte de la [auditoría GEO](https://emirodgar.com/auditoria-geo), junto con las menciones, las citas y las fuentes.

*Este artículo forma parte de la guía [AI Overviews en Google qué significa para editores y marcas en 2026](https://emirodgar.com/ai-overviews-google-publishers).*

*Este artículo forma parte de la guía [Medir tu visibilidad en IA sin engañarte](https://emirodgar.com/medir-visibilidad-ia).*
