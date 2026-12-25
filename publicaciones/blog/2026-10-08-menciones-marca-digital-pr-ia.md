---
title: Menciones de marca y digital PR para aparecer en la IA
description: Los datos apuntan a que las menciones de marca en la web y en YouTube se asocian más con la visibilidad en IA que los backlinks. Te cuento qué dice el estudio de Ahrefs, qué no demuestra y cómo trabajar las menciones sin humo.
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
date: 08-10-2026
date_modified: 25/12/2026
folder: geo
permalink: menciones-marca-digital-pr-ia
primary_cluster: brand-authority

---

Si tu web es perfecta pero fuera de ella nadie habla de ti, la IA tiene poco que citar. Es una intuición que repito desde hace tiempo, y ahora hay datos para ponerle números. También hay motivos para no pasarse de entusiasmo.

Este post es sobre el trabajo **fuera de tu web**: menciones, listados de terceros, vídeo y relaciones públicas digitales. Los casos concretos de Wikipedia, podcasts y Reddit ya los tienes en [las fuentes que alimentan las citas de la IA](https://emirodgar.com/wikipedia-podcasts-reddit-citas-ia), así que aquí voy a lo general.

## Qué dice el estudio de Ahrefs

Ahrefs publicó en diciembre de 2025 un [estudio sobre 75.000 marcas](https://ahrefs.com/blog/ai-brand-visibility-correlations) y su visibilidad en ChatGPT, AI Mode y AI Overviews. Estas son las correlaciones que reporta, de mayor a menor:

| Señal | Correlación con la visibilidad en IA |
|---|---|
| Menciones en YouTube | 0,71 a 0,74 |
| Menciones de marca en la web | 0,66 a 0,71 |
| Textos ancla de marca | 0,51 a 0,63 |
| Volumen de búsquedas de marca | 0,35 a 0,47 |
| Domain Rating | 0,27 a 0,33 |
| Backlinks | alrededor de 0,19 |
| Número de páginas | alrededor de 0,19 |

Dos diferencias por plataforma que me parecen útiles: **AI Mode favorece a las marcas ya establecidas**, y **ChatGPT depende menos de las señales de autoridad**, así que es más accesible para marcas emergentes.

Y para marcas pequeñas, Ahrefs recomienda empezar por YouTube, después ganar menciones orgánicas y textos ancla de marca, antes que apostar por link building de alto volumen.

## Lo que el estudio no demuestra

Esta parte es tan importante como la tabla:

- **Es correlación.** Ahrefs lo dice expresamente: que haya patrones no significa que mejorar esas métricas suba tu visibilidad en IA. Lo más probable es que las marcas muy visibles sean también marcas con presencia en todas partes, y una cosa no causa la otra.
- **La muestra son dominios con Domain Rating superior a 40.** No dice nada de webs pequeñas ni de nichos locales.
- **Es un estudio de un proveedor de herramientas.** Y de un mercado global, sin foco en España.

Mi lectura: es una buena pista de **dónde mirar**, no una receta. Y tampoco significa que los enlaces dejen de importar. Los backlinks tienen una correlación menor, no nula, y siguen siendo útiles para el SEO clásico. Si quieres repasarlos, está la [guía de link building](https://emirodgar.com/guia-link-building).

## Qué es una mención útil

No todas pesan igual. Esto es opinión mía, no un dato del estudio:

- Una mención **en un contexto relevante** (tu categoría, tu ciudad, tu caso de uso) vale más que cien sin relación.
- Una mención **consistente** ayuda: si cada fuente te describe de una forma distinta, es más fácil que el modelo se confunda. Tiene que ver con lo que cuento en [cómo proteger tu marca en las respuestas de la IA](https://emirodgar.com/proteccion-marca-ia).
- Una mención **en una fuente que la IA ya cita** pesa más que en una que nadie lee. Por eso conviene mirar primero qué fuentes aparecen en las respuestas de tu sector.

## Las marcas "grabadas" en el modelo

Wil Reynolds (Seer Interactive) lo llama *hardwiring*: igual que, si te piden una marca de hoteles de lujo, ya tienes una en la cabeza sin buscarla, la IA tiene marcas y personas ya asociadas a cada tema. Cuando el fan-out incluye `site:` sobre un medio o el nombre de un experto, el contenido de quien no está ahí ni entra a competir. Su conclusión es que, para entrar, hay que lograr menciones de quienes ya son referencia: medios del sector, que seleccionan lo que publican, y personas influyentes que comparten con criterio. Es una hipótesis suya basada en lo que observa en fan-outs, no un resultado medido, pero explica por qué las menciones pesan más que los enlaces del estudio de Ahrefs.

Para saber si avanzas, propone tres comprobaciones:

- **Menciones y tráfico desde medios de referencia.** Si uno de ellos sale en el fan-out de tu tema, ¿te menciona? ¿Crece o baja? Se puede seguir con alertas de menciones y con los referrers de GA4.
- **Menciones de influyentes.** Él raspa las publicaciones de LinkedIn de las personas relevantes de su sector y usa IA para buscar su nombre, sus marcas registradas o a gente de su empresa. Si quieres llegar a ser uno de esos nombres, primero tienes que estar en su radar.
- **Contenido que comparten las personas.** Un contenido hecho en masa y barato rara vez convence a periodistas ni a prescriptores.

Y un caso práctico que plantea: un producto nuevo que no sale. En vez de decir "aún no hemos posicionado", compara qué dicen de ti tu web, la prensa, los medios del sector y comentarios de Reddit. Si todo te describe como "empresa grande" y alguien pregunta por "pequeña empresa", **no tienes aún las pruebas para competir** ahí, y el trabajo es acortar esa distancia entre lo que lanzas y el tema por el que te conocen.

### Un vistazo a cómo AI Overviews puede elegir marcas

El 18 de noviembre de 2026 Chris Long [comentó](https://nectivdigital.com/blog/internal-ai-overviews-leak-what-it-tells-seos) una captura que Stéphane Le Mentec dice haber encontrado: parece mostrar el razonamiento interno de una AI Overview. Long la da por legítima porque etiquetas como `<FollowUp>` coinciden con lo que [Dan Petrovic describió en septiembre](https://dejan.ai/blog/ai-mode-tags/) sobre AI Mode. Es una sola captura y Google no la ha confirmado, así que me quedo con la lectura, no con la certeza. Según Long, lo que se ve es esto:

- **Antes de buscar, ya hay una lista de marcas.** El sistema fija restricciones y parte de una lista de entidades (8 en este caso).
- **La búsqueda puede ampliarla.** La lista creció hasta 13, y consultó señales externas: Reddit, citado expresamente, y Gartner.
- **La respuesta final recorta.** Pasó de 13 a 5, y las cinco ya estaban en la lista inicial.

Encaja con lo que cuenta Reynolds: entrar en la preselección importa antes de que tu página compita. Long añade una hipótesis que explicaría por qué algunas empresas salen citadas en un listado pero no mencionadas en la respuesta: no estaban en esa lista. Con una captura no se puede confirmar. Lo práctico para ti es lo de siempre, que lo que se diga de tu marca fuera de tu web (Reddit, analistas, medios) pesa antes de que la IA lea tu contenido. Tienes cómo trabajarlo en [Wikipedia, podcasts y Reddit como fuentes de citas en la IA](https://emirodgar.com/wikipedia-podcasts-reddit-citas-ia).

## Un canal concreto: los listados de terceros

El análisis de Prosperity Media sobre Australia (467 prompts, más de 122.000 citas) midió que los listados tipo "las mejores X" suponían el 26,9 % de todas las citas, y casi la mitad (49,3 %) en los prompts del tipo "best/top". En retail, el 39,3 % de las citas eran listados y solo el 1,1 % era del sitio de la marca. Lo detallo, con sus cautelas, en el [post de Wikipedia, podcasts y Reddit](https://emirodgar.com/wikipedia-podcasts-reddit-citas-ia).

Si tu sector funciona así, estar en esos listados es una vía directa. Cómo lo haría:

1. **Haz las preguntas que haría un cliente** a varios asistentes ("mejor X para Y") y apunta qué listados se citan.
2. **Revisa si ya apareces** y cómo te describen.
3. **Contacta con quien los mantiene** con algo que aporte, como datos propios, una prueba del producto o un caso real, no con una petición de "inclúyenos".
4. **Vuelve a revisar con frecuencia.** Los listados citados eran recientes: edad mediana de 97 días en ese estudio.

Un estudio posterior de Minuttia y Convex Works (octubre de 2026) mira el mismo canal desde el lado del software, con mucha más muestra: 18.084 preguntas de compradores sobre 196 categorías, repartidas entre Google Search, AI Overviews, ChatGPT, Gemini, Claude y Perplexity, y 311.766 páginas analizadas. Su dato más llamativo es que los **listados autopromocionales**, publicados por un proveedor que se incluye entre las opciones, suponen entre el 34 % (ChatGPT) y el 47 % (Google Search y Gemini) de los listados citados. Y la mayoría no disimula:

- De 39.214 listados de este tipo, el 93 % destaca el producto del proveedor, el 87 % lo coloca primero y el 90 % critica a competidores.
- Solo el 16 % revela que quien lo escribe es el proveedor.
- Suelen venir de sitios de menor autoridad (mediana de 49, frente a 52 a 67 de las páginas citadas por los distintos motores).
- Su peso varía mucho por categoría: del 12 % en producción de audio al 76 % en operaciones de seguridad con IA.

El comportamiento cambia según el motor. En Perplexity, los listados autopromocionales se citan en el 58 % de los casos frente al 44 % de los de terceros, y ayudan tener tabla, explicar cómo se eligieron las herramientas y una extensión mayor que la mediana. En las búsquedas de ChatGPT, el 33 % añade `site:` y el 92 % de ellas se limita al sitio web del propio proveedor, lo que refuerza que la página oficial también cuenta. Y el solapamiento con Google es bajo: solo entre el 21 % y el 28 % de las citas de AI Overviews, Gemini, Perplexity y Claude están también en el top 10 de Google.

Mi lectura: que la IA cite estos listados no significa que sean buena idea ni que vayan a seguir funcionando. Que ChatGPT use tablas en el 99 % de sus respuestas y elija un ganador en el 84 % (y solo incluya ventajas y desventajas en el 8 %) tampoco ayuda a distinguir el contenido honesto del que no. Es el terreno que describe Petrovic más abajo, y el estudio no mide si estas citas acaban convirtiendo ni si los motores las penalizan en el futuro. Lo útil para ti: si tu sector es de software, comprueba qué listados citan hoy los asistentes antes de decidir si publicas el tuyo, y si lo haces, **declara quién lo escribe** y compara con criterios verificables.

Tres límites del análisis de Prosperity: es un mercado, un puñado de marcas y una agencia que era además el segundo dominio más citado de su propio estudio. Y lo que no haría: pagar por aparecer en un listado sin que se indique, o fabricar listados propios que parecen independientes. Es una forma segura de perder credibilidad si se descubre.

## Los medios con acuerdo con OpenAI

OpenAI ha firmado acuerdos de contenido con más de 20 editores desde 2023, entre ellos Associated Press, Condé Nast, Hearst, News Corp, The Washington Post o PRISA, el grupo de El País. En todos el mecanismo es parecido: el editor licencia su contenido y ChatGPT muestra resúmenes con atribución y enlace. Un [análisis de Ahrefs](https://ahrefs.com/blog/openai-publisher-partnerships/) sobre esos socios deja datos útiles para tu estrategia de menciones:

- **Pesan cada vez más.** Entre los 200 dominios más citados por ChatGPT, los socios pasaron del 7,5 % de las citas en marzo de 2026 al 15,8 % en julio, y seguían en el 12,5 % a finales de septiembre.
- **Un acuerdo no eleva por igual a todas las marcas del grupo.** Vogue es el socio más citado (42.108 citas), pero Vox.com solo suma 325 y Politico apenas 10. En Hearst, las revistas funcionan mucho mejor que los periódicos.
- **Ganan los temas de consejo y compra.** Tom's Guide (puesto 15) y TechRadar (24) destacan en reseñas y guías de compra, justo lo que la gente le pregunta a ChatGPT.

Es una muestra de una sola captura y solo de EE. UU., así que los medios en español están infrarrepresentados, y las citas concretas cambian mucho de un día a otro. Lo más estable son los grandes dominios.

Qué haría con esto: si un medio socio habla de tu sector, una mención ahí tiene más probabilidades de llegar a ChatGPT que en un blog sin relación. Pero no te obsesiones con salir en Vogue: mira qué medios, de esa lista o no, aparecen en las respuestas de tu tema y trabaja con los que encajen con tu categoría.

Gianluca Fiorelli, en [Authority Beyond Your Website](https://www.advancedwebranking.com/blog/brand-amplification-brand-authority-ai-search), pone el mismo límite con una prueba sencilla. Imagina que tienes una investigación propia y puedes ofrecerla a dos medios: uno con acuerdo con una empresa de IA pero poco relacionado con tu sector, y la BBC, de la que no encuentra un acuerdo equivalente. Nadie rechazaría la BBC por no figurar en una hoja de cálculo de acuerdos. Su conclusión es que la **cercanía a los ecosistemas de IA** sirve para desempatar entre dos objetivos igual de buenos, y no para convertir uno malo en bueno. Un acuerdo demuestra que existe una relación entre el medio y el operador, no que a ti te vayan a recomendar por salir ahí.

Si quieres explorar esa lista, Fiorelli comparte una [hoja de cálculo](https://docs.google.com/spreadsheets/d/1GcWsD3D5alY0cIyx4OZWNcZO6DncPzTONejkD8H9Odc/edit?gid=1914028380#gid=1914028380) con 202 publicaciones mapeadas a acuerdos con OpenAI, Google y Perplexity. Lo útil es que distingue el nivel A (el medio aparece nombrado en la documentación oficial) del B (se deduce del acuerdo con su grupo editorial), para no tomar una inferencia por un hecho. La uso como acelerador de investigación, no como respuesta.

### Qué medios españoles cita la IA

LLM Pulse midió qué medios españoles aparecen más en respuestas de IA generadas para España (porcentaje de respuestas que los citan al menos una vez, a 26 de septiembre de 2026): El País (2,36 %), elEconomista (1,20 %), La Vanguardia (1,08 %), El Español (1,07 %), El Independiente (0,87 %), ABC y 20minutos (0,86 % cada uno), La Razón (0,74 %), El Confidencial (0,72 %) y Xataka Móvil (0,67 %). Ahrefs publicó en julio un estudio similar con conclusiones parecidas: El País primero, seguido de Infobae, La Vanguardia, El Español y La Razón.

Para ponerlo en perspectiva, en el estudio de medios en EE. UU. de LLM Pulse (más de 5,3 millones de citas) solo el 3,26 % de las citas iban a medios de comunicación. El resto iba a foros, vídeos, tiendas, webs de producto, reseñas y webs de empresa. El medio más citado era TechRadar, y el 51,9 % de las citas a medios iban a medios de tecnología. Mi lectura es que salir en prensa sigue siendo útil, pero por el contexto: la IA cita medios al responder comparativas y preguntas de "mejor X", no por prestigio. Son datos de un proveedor.

## El papel de YouTube

Es la señal más correlacionada del estudio. Una mención en YouTube es cualquier aparición del nombre de la marca en un título, una transcripción o una descripción. Lo que haría:

- **Estar en vídeos de otros**: entrevistas, demostraciones, comparativas.
- **Cuidar los textos asociados**: título, descripción y transcripción de lo que publiques tú, con el nombre de la marca y la categoría bien dichos.
- **Reutilizar el contenido que ya tienes**: un webinar o un podcast se convierte en varias piezas.

Con la cautela de siempre: que una correlación sea alta no prueba que abrir un canal te haga aparecer. Pero para una marca pequeña es de los pocos sitios donde el esfuerzo se puede medir. Por ejemplo, Search Console te enseña los clics que recibe tu contenido de YouTube desde Google, como en este perfil, con 1,84 mil clics en 28 días:

![Informe de Search Console de un perfil de YouTube con 1,84 mil clics desde la Búsqueda de Google en 28 días](https://emirodgar.com/cdn/images/posts/search-console-youtube-clics-busqueda-google.png){:class="img-responsive"}

Es tráfico de Google, no una medida de menciones en IA, pero te dice si ese contenido se está encontrando.

## Digital PR con datos propios

En relaciones públicas digitales, lo que mejor se traduce a menciones es lo que **alguien quiere citar**: datos propios, estudios del sector, guías con cifras actualizadas. Como decía en [trabajar tu marca de cara al SEO](https://emirodgar.com/trabajar-tu-marca-para-el-seo), publicar recursos originales aumenta tus opciones de ser citado como referencia.

Mi criterio para decidir si merece la pena una pieza:

- ¿Tiene un dato o una conclusión que no esté ya en otro sitio?
- ¿Hay alguien en medios o comunidades del sector que lo citaría?
- ¿Se puede actualizar y refrescar con regularidad?

Si la respuesta es no a las tres, es contenido, pero no digital PR.

### Del link building al entity building

Si un hotel dice en su web que es excelente para familias, es una afirmación comercial. Si eso mismo aparece en reseñas, medios especializados y guías independientes, hay corroboración. Por eso, cuando se trabaja una publicación en un medio, ya no busco solo el enlace. Interesa también que el artículo describa bien a la marca, explique sus atributos diferenciales, la relacione con experiencias o perfiles concretos y aparezca en fuentes que la IA usa.

Estamos pasando del link building al *entity building*, sin que uno sustituya al otro. Si el término te suena raro, lo explico en [qué es una entidad en SEO y GEO](https://emirodgar.com/entidades-seo-geo). Y tiene una ventaja para los pequeños: no necesitas ser la marca más conocida, sino la más adecuada para una necesidad concreta y tener fuentes que lo demuestren. Lo cuento con ejemplos en [GEO para hoteles](https://emirodgar.com/geo-hoteles-turismo).

## Autoridad propia y autoridad repartida

Fiorelli plantea que una marca existe en dos entornos. En el propio, la web, puedes construir casi todo: arquitectura, datos estructurados, autores, enlazado interno. Pero casi todas esas afirmaciones las haces tú, y por mucha evidencia que muestres, parte de esa autoridad sigue siendo autodeclarada. El segundo entorno es el de los documentos de otros, y ahí alguien tiene que tener un motivo para hablar de ti. Eso no se puede fabricar, solo provocar.

De ahí su idea más práctica: **el digital PR es la capa de distribución de la información propia.** Un dato nuevo publicado en tu blog, si nadie lo ve, no existe. Si lo recoge un medio (una mención de primera generación), un medio especializado puede analizarlo, una asociación meterlo en su boletín y alguien más comentarlo (segunda generación y siguientes). El hallazgo deja de vivir solo en tu dominio y pasa a formar parte de lo que se sabe del tema. Por eso no valora un medio solo por su tráfico, sino también por su **potencial de propagación**: cuánta cobertura posterior suele generar.

Tres consecuencias para trabajar tus menciones:

- **Mide más que enlaces.** Menciones sin enlace, directivos citados en el tema que te interesa, si tu estudio se atribuye a ti y si una cobertura genera otras. Y fíjate en si aparece la misma relación entre marca y tema en documentos independientes.
- **Haz que web y PR cuenten lo mismo.** Si tu web gira en torno a cinco áreas y tu PR habla de temas de moda sin relación, el resultado es confusión repartida, no autoridad repartida.
- **No fabriques menciones para engañar al modelo.** La pregunta útil es cómo convertirte en una fuente a la que otros tengan motivos reales para citar.

Esto es la propuesta de un autor, no un resultado medido, pero encaja con lo que he visto hasta aquí: las menciones que sirven son las que alguien ha decidido hacer por sí mismo.

## Cómo priorizar dónde aparecer

"Estar en Reddit" o "hacer más vídeos en YouTube" no es una estrategia. Aleyda Solis lo explica en su [marco para priorizar citas de terceros](https://www.aleydasolis.com/en/ai-search/third-party-citation-optimization-ai-search/): esas plataformas se citan por motivos distintos según el sector, el mercado, la plataforma de IA y hasta la versión del modelo, y el patrón puede cambiar sin aviso. En su análisis de fuentes más citadas en SaaS, ecommerce y finanzas, los dominios externos suponían entre el 69,6 % y el 82,3 % de las fuentes más citadas, pero el tipo de sitio que pesaba cambiaba: comunidades y redes en SaaS, marketplaces y competidores en ecommerce, publicaciones especializadas, reseñas y comparadores en finanzas.

Para decidir en qué invertir propone puntuar cada tipo de presencia con seis criterios:

1. **Influencia en las citas:** si ese formato aparece de forma repetida en tus grupos de prompts, y no solo porque el dominio sea popular.
2. **Potencial de asociación de marca:** si crea una razón clara para vincularte con una categoría, un problema o un caso de uso. Una mención de pasada te hace visible, pero una reseña detallada o un caso de cliente te asocia con una necesidad concreta.
3. **Alineación con marketing:** si encaja con trabajo que ya hace PR, comunidad, creadores, reseñas o marketplaces, para apoyarte en su plan en lugar de montar uno paralelo.
4. **Valor de negocio:** si apoya descubrimiento, evaluación o conversión dentro de un recorrido de cliente real.
5. **Durabilidad estratégica:** si seguiría sirviendo (audiencia, reputación, tráfico de referencia) aunque la IA cambie las fuentes que cita.
6. **Esfuerzo esperado:** relaciones, producción, mantenimiento. Las pruebas de producto de primera mano o la cobertura basada en estudios son de lo más valioso y también de lo más caro.

Las puntuaciones de su hoja de cálculo son un punto de partida, y hay que ajustarlas con tu visibilidad actual, tu mercado y tu modelo de negocio. Yo me quedo con la idea de fondo: una acción que solo vale mientras la IA cite esa plataforma es frágil, y la que además te da reputación o clientes aguanta cualquier cambio.

## Qué evitaría

- **Comprar menciones o enlaces** pensando en la IA. Es el mismo riesgo de siempre, con menos garantía.
- **Forzar textos ancla de marca.** Si llegan, que lleguen de forma natural.
- **Editar tu propia ficha de Wikipedia.** Como explico en el post de las fuentes, lo sensato es hablarlo con comunicación y que lo lleve quien conozca las reglas.
- **Perseguir una cifra de menciones.** Importa dónde, quién y en qué contexto.
- **Contar como apoyo independiente lo que es el mismo contenido repetido.** Aleyda Solis lo recoge en su [marco de optimización de citas de terceros](https://www.aleydasolis.com/en/ai-search/third-party-citation-optimization-ai-search/): la sindicación no es corroboración independiente. Si diez webs republican la misma nota de prensa, tienes una fuente y diez copias. Rastrea cada mención hasta su origen y separa publicaciones de fuentes distintas antes de dar nada por consolidado. Para las colocaciones de pago, recuerda también que Google pide [calificar los enlaces patrocinados](https://developers.google.com/search/docs/essentials/spam-policies), según la guía GEO 2027 de GDdash.

## Cuándo una mención se nota que es artificial

Dan Petrovic (DEJAN) lo plantea como el equivalente de los enlaces de pago: las menciones forzadas dejan las mismas huellas. Describe cuatro señales (son criterios suyos, no una lista de Google):

- **Colocación forzada:** la mención no tiene justificación editorial y no ayuda al lector.
- **Escalada de estatus:** una marca poco conocida se pone al lado de las líderes, a menudo concediéndose el primer puesto.
- **Tono promocional:** superlativos, eslóganes o una llamada a la acción copiada de la propia web de la marca.
- **Beneficio comercial:** la mención sirve al negocio nombrado y no aporta nada a quien lee.

Pone de ejemplo el listado autopromocional de "las mejores empresas de X", donde quien lo publica se pone el primero y rellena el resto con competidores reconocidos, repitiendo la fórmula en decenas de ciudades. Su argumento es que ese patrón lo detecta un script sencillo y que, además, **refuerza a los líderes que aparecen debajo**: cada listado repite sus nombres, y a un sistema de recuperación le queda un consenso en torno a ellos y el autor como ruido.

Su previsión es que los buscadores y la IA no lo castigarán de forma visible, sino que **dejarán de contar la mención**, sin avisar a nadie, igual que Google hizo con los enlaces tras Penguin 4.0. El estudio de Minuttia le da contexto: el 87 % de los listados autopromocionales pone al proveedor en primer lugar y solo el 16 % declara su autoría, justo el patrón que describe. Es una previsión de su autor, no algo confirmado, pero coincide con lo que digo arriba: el dinero en menciones fabricadas es el que menos garantías tiene. Para integrar bien un enlace o una mención, mi [guía de link building](https://emirodgar.com/guia-link-building) recoge sus criterios editoriales.

## Cómo saber si funciona

Aquí no hay atajos. Fija una línea base de prompts de tu sector, anota qué fuentes se citan y si apareces, y vuelve a revisar tras las acciones. Con la cautela del [post de medición](https://emirodgar.com/medir-visibilidad-ia): una medición no es un dato, y los resultados cambian de un día a otro. Añade las búsquedas de marca en Search Console como señal indirecta.

## Conclusiones

- Las menciones de marca en la web y en YouTube se asocian más con la visibilidad en IA que los backlinks, pero es correlación y sobre dominios grandes.
- Empieza por saber qué fuentes cita la IA en tu sector y si estás en ellas.
- Prioriza listados de terceros, YouTube y piezas con datos propios.
- No compres menciones ni fabrices independencia.

La marca se construye fuera de tu web. Lo que toca ahora es hacerlo con orden.

Decidir en qué fuentes merece la pena estar, según tu sector, es parte de mi trabajo como [consultor GEO](https://emirodgar.com/consultor-geo).

*Este artículo forma parte de la guía [Cómo auditar y proteger tu marca en las respuestas de la IA](https://emirodgar.com/proteccion-marca-ia).*

*Este artículo forma parte de la guía [El SEO en la era de la IA - Cómo optimizar para los modelos de lenguaje](https://emirodgar.com/seo-inteligencia-artificial).*
