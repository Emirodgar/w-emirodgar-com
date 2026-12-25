---
title: Ingeniería de relevancia, cómo buscan y eligen información Google y la IA
description: Qué es la ingeniería de relevancia y qué pasa entre una pregunta y una respuesta de IA. Recuperación, selección y uso, con un experimento sobre mi propio blog.
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
date: 25-12-2026
folder: geo
permalink: ingenieria-relevancia
primary_cluster: relevance-engineering

---

Entre una pregunta y una respuesta de IA pasan varias cosas, y en cada una puedes quedarte fuera. Puede que el sistema no encuentre tu página, que la encuentre y elija otra, o que la elija y no use lo que querías contar.

La **ingeniería de relevancia** estudia ese recorrido y trabaja cada paso por separado. El término lo popularizó Mike King, de iPullRank, que lo describe como la [confluencia de inteligencia artificial, recuperación de información, estrategia de contenidos, experiencia de usuario y relaciones públicas digitales](https://www.buzzstream.com/blog/relevance-engineering-podcast/).

Yo soy ingeniero informático, así que me quedo sobre todo con la segunda pata. La recuperación de información es una disciplina con décadas de historia, y explica mejor lo que está pasando que la mayoría de las siglas nuevas.

## El recorrido, en tres fases

| Fase | Qué ocurre | Cómo te quedas fuera | Dónde lo cuento |
|---|---|---|---|
| **Recuperar** | El sistema busca candidatos entre millones de documentos | No te rastrean, o nadie relaciona tu texto con la pregunta | [Recuperación de información](https://emirodgar.com/recuperacion-informacion-seo) y [embeddings](https://emirodgar.com/embeddings-seo) |
| **Seleccionar** | Ordena los candidatos y se queda con unos pocos | Otra fuente responde mejor, o le resulta más conocida | [Selection rate optimization](https://emirodgar.com/selection-rate-optimization) |
| **Utilizar** | El modelo redacta la respuesta apoyándose en fragmentos | Tu dato está enterrado o no se entiende fuera de contexto | [Grounding](https://emirodgar.com/grounding-inteligencia-artificial) y [auditoría de citabilidad](https://emirodgar.com/auditoria-citabilidad) |

Separar las fases evita un error frecuente, que es reescribir contenido cuando el problema es de rastreo, o buscar menciones cuando la página no responde a la pregunta.

## Qué sabemos y qué no

Conviene distinguir tres niveles de certeza.

**Lo que Google documenta.** En su [guía de sistemas de clasificación](https://developers.google.com/search/docs/appearance/ranking-systems-guide) explica que *neural matching* relaciona los conceptos de las consultas con los de las páginas, y que *passage ranking* identifica secciones concretas de una página para entender mejor su relevancia. También documenta el [query fan-out](https://emirodgar.com/contenido-citable-query-fan-out), las consultas relacionadas que genera el modelo.

**Lo que se ha medido fuera.** Hay artículos académicos y experimentos de profesionales. Sirven para plantear hipótesis, casi siempre con un modelo, un idioma y un momento concretos.

**Lo que no sabemos.** Cuánto pesa cada señal en Google, ChatGPT o Perplexity. Quien te dé un porcentaje exacto se lo está inventando.

Y un aviso de la propia Google: en su [página sobre funciones de IA](https://developers.google.com/search/docs/appearance/ai-features) dice que no hace falta escribir de una forma especial para la búsqueda generativa ni trocear el contenido. Entender cómo funciona la recuperación sirve para escribir más claro y detectar fallos. No es un truco.

## Un experimento con mi propio blog

Quería ver esto con datos míos, así que monté un pequeño buscador con 175 artículos de este blog, divididos en 1.575 pasajes de hasta 200 palabras. Preparé 40 consultas y anoté antes de empezar qué artículo debía salir en cada una.

La mitad usaba palabras del propio artículo ("qué es el query fan-out"). La otra mitad describía el problema sin nombrarlo ("un chatbot cuenta mentiras sobre mi empresa").

Probé dos métodos, uno por palabras (BM25) y otro por vectores (LSA), y dos versiones de cada pasaje: el texto suelto y el texto con el título del artículo delante. Estas son las veces que el artículo correcto salió primero:

| Método | Solo el pasaje | Título y pasaje |
|---|---|---|
| Por palabras (BM25) | 14 de 40 | 23 de 40 |
| Por vectores (LSA) | 15 de 40 | 24 de 40 |

Dos lecturas:

* **El contexto pesa más que el método.** Pasar de palabras a vectores sumó un acierto. Decir de qué trata cada pasaje sumó nueve.
* **Describir un problema sin nombrarlo sigue siendo difícil.** En las consultas con otras palabras, el mejor caso puso el artículo correcto entre los cinco primeros 11 veces de 20. En las literales, las 20.

Puedes descargar [las 40 consultas con la posición del artículo correcto en cada método](https://emirodgar.com/cdn/datasets/experimento-relevancia-2026-12.csv) (CSV).

### Los límites

Son 40 consultas escritas por mí, que conozco los artículos, y las literales se parecen a los títulos, lo que favorece a la segunda columna. LSA es una técnica clásica, no un modelo neuronal como los actuales, que probablemente resolverían mejor las consultas con otras palabras. No lo he probado. Y nada de esto reproduce Google ni ChatGPT.

Lo que sí enseña es el mecanismo. Un párrafo que no dice de qué habla es más difícil de encontrar, sea cual sea el método.

## Cómo lo aplico

1. **Acceso.** Que el contenido esté en el HTML y los rastreadores puedan llegar. Sin esto, lo demás sobra. Lo tienes en [qué leen los bots de la IA](https://emirodgar.com/que-leen-los-bots-de-la-ia).
2. **Preguntas.** Qué se pregunta de verdad, con las palabras del cliente y no solo con las nuestras.
3. **Pasajes.** Que cada sección nombre su tema y se entienda por sí sola.
4. **Pruebas que otros no tienen.** Datos, experiencia y ejemplos propios. Es la mejor razón para que te elijan.
5. **Corroboración.** Que otras fuentes cuenten lo mismo de ti. Lo desarrollo en [de dónde saca ChatGPT la información](https://emirodgar.com/de-donde-saca-chatgpt-la-informacion).
6. **Medición.** Una [línea base](https://emirodgar.com/medir-visibilidad-ia) y pruebas con control, como defiendo en [GEO deja de adivinar](https://emirodgar.com/geo-empieza-a-probar).

## Ingeniería de relevancia, SEO y GEO

No es una disciplina que sustituya a las otras. El [GEO](https://emirodgar.com/que-es-geo) dice qué quieres conseguir: que te citen, te mencionen y te cuenten bien. La ingeniería de relevancia explica por qué ocurre o no ocurre. Y el SEO técnico sigue siendo lo que permite que cualquiera de las dos funcione.

## Todos los artículos de esta guía

**Recuperar**

* [Recuperación de información para SEO](https://emirodgar.com/recuperacion-informacion-seo)
* [Embeddings y SEO](https://emirodgar.com/embeddings-seo)
* [Similitud semántica](https://emirodgar.com/similitud-semantica-seo)
* [Qué leen los bots de la IA](https://emirodgar.com/que-leen-los-bots-de-la-ia)

**Seleccionar**

* [Selection rate optimization](https://emirodgar.com/selection-rate-optimization)
* [De dónde saca ChatGPT la información](https://emirodgar.com/de-donde-saca-chatgpt-la-informacion)
* [Wikipedia, podcasts y Reddit como fuentes de la IA](https://emirodgar.com/wikipedia-podcasts-reddit-citas-ia)
* [Claude y el modelo pequeño que resume tu web](https://emirodgar.com/claude-lee-tu-web-modelo-pequeno)

**Utilizar**

* [Grounding](https://emirodgar.com/grounding-inteligencia-artificial)
* [Contenido citable y query fan-out](https://emirodgar.com/contenido-citable-query-fan-out)
* [Auditoría de citabilidad](https://emirodgar.com/auditoria-citabilidad)
* [Hubs de recomendación](https://emirodgar.com/como-crear-hubs-de-recomendacion-ai-ready)
* [Headless content marketing](https://emirodgar.com/headless-content-marketing)

**Construir**

* [Crear un asistente con RAG](https://emirodgar.com/crear-asistente-conocimiento-ia-rag/)
* [Guía de contenidos con IA](https://emirodgar.com/guia-contenidos-ia)

Si quieres aplicarlo a tu web y no sabes en qué fase te quedas fuera, es lo que busco en una [auditoría GEO](https://emirodgar.com/auditoria-geo).
