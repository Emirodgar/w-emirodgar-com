---
title: Qué es una entidad en SEO y GEO y cómo se trabaja
description: Una entidad es algo único y bien definido que un buscador o un modelo de lenguaje puede identificar sin depender de las palabras exactas. Te cuento de qué se compone, en qué cambia entre SEO y GEO y cómo trabajarla.
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
date: 14-12-2026
date_modified: 25/12/2026
folder: geo
permalink: entidades-seo-geo
primary_cluster: brand-authority

---

En SEO y en GEO, una **entidad** es cualquier persona, lugar, organización, producto, concepto o idea que sea única, esté bien definida y se pueda distinguir de otras, de forma que un buscador o un modelo de lenguaje la identifique sin ambigüedad, digas su nombre como lo digas.

La clave está en el cambio de unidad: de procesar cadenas de texto a entender objetos del mundo real y cómo se relacionan. Google lo resumió en 2012, cuando presentó su Knowledge Graph, con una frase que se ha repetido mucho desde entonces: [things, not strings](https://blog.google/products/search/introducing-knowledge-graph-things-not/).

Uso mucho el término en los posts sobre IA, así que le dedico uno propio.

## De qué se compone una entidad

Para que un sistema reconozca y consolide una entidad, ya sea el Knowledge Graph de Google o el espacio vectorial de un modelo, hay cuatro piezas:

1. **Un identificador único.** Una referencia inequívoca, como el MID de Google o el QID de Wikidata, que deshace las ambigüedades. En Wikidata, Apple la empresa es [Q312](https://www.wikidata.org/wiki/Q312) y la manzana es [Q89](https://www.wikidata.org/wiki/Q89): misma palabra, dos cosas distintas.
2. **Atributos.** Las propiedades que la definen: fecha de fundación, sede, características técnicas, autoría, ubicación.
3. **Relaciones.** Las conexiones con otras entidades: "A fundó B", "X es compatible con Y", "este monumento forma parte de esta ruta".
4. **Contexto y coocurrencia.** El entorno en el que aparece mencionada de forma repetida en fuentes con autoridad. Si tu marca sale una y otra vez junto a un tema, el sistema acaba asociándolas.

## En qué cambia entre SEO y GEO

| | En buscadores (SEO) | En motores generativos (GEO) |
|---|---|---|
| Cómo se representa | Nodos de un grafo de conocimiento, alimentado con datos enlazados (Schema.org, Wikidata) | Representaciones vectoriales (*embeddings*) y pesos aprendidos en el entrenamiento, o información recuperada en el momento (RAG) |
| Para qué sirve | Desambiguar, asociar la entidad a intenciones de búsqueda, activar resultados enriquecidos o paneles de conocimiento | Consolidar la asociación entre la entidad y sus atributos o soluciones, para que se cite al construir la respuesta |
| Señales que la refuerzan | JSON-LD con `sameAs`, enlaces desde dominios con autoridad, presencia en bases de conocimiento abiertas | Menciones sin enlace, consenso entre fuentes fiables, hechos expresados con claridad |

En la práctica las dos columnas se mezclan, porque los sistemas generativos que buscan en la web usan índices y grafos para encontrar y verificar lo que luego resumen. Si quieres el detalle de esa mezcla, lo cuento en [de dónde saca ChatGPT la información](https://emirodgar.com/de-donde-saca-chatgpt-la-informacion).

## Cómo se trabaja una entidad

Optimizar para entidades es construir una huella digital **coherente y sin contradicciones**: que quede claro qué eres, qué atributos te diferencian y con qué otros conceptos de tu sector te relacionas. Lo que haría:

- **Define la entidad en tu propia web.** Una página que diga sin rodeos qué es (empresa, producto, ruta, persona), con sus datos básicos. Que la primera frase lo explique.
- **Usa siempre el mismo nombre y los mismos datos.** Nombre, dirección, teléfono, categoría. Si cada plataforma te describe de una forma, el sistema puede acabar con dos entidades a medias o confundirte con otra.
- **Marca la entidad con datos estructurados** (`Organization`, `LocalBusiness`, `Person`, `Product`, según el caso) y enlaza con `sameAs` a tus perfiles oficiales y a tu ficha en bases de conocimiento. Lo explico en [datos estructurados y la IA](https://emirodgar.com/datos-estructurados-seo-llm).
- **Explica los atributos, no los adjetivos.** "A 450 metros del museo" es un atributo. "Ubicación privilegiada" no le dice nada a una máquina.
- **Haz explícitas las relaciones.** Con quién trabajas, a qué perteneces, qué incluyes. Las relaciones que confirman otros pesan más que las que solo afirmas tú.
- **Consigue que te describan bien fuera de tu web.** Menciones en medios y fuentes del sector que repitan los mismos hechos sobre ti. Es lo que desarrollo en [menciones de marca y digital PR para la IA](https://emirodgar.com/menciones-marca-digital-pr-ia).
- **Revisa Wikidata y Wikipedia con cuidado.** Son fuentes muy usadas para identificar entidades, pero tienen reglas propias y no se deben editar para promocionarse. Lo comento en [las fuentes que alimentan las citas de la IA](https://emirodgar.com/wikipedia-podcasts-reddit-citas-ia).

Si quieres empezar por un diagnóstico, compara lo que dicen de ti tu web, tu ficha de Google Business Profile, tus perfiles sociales y Wikidata. Las contradicciones que encuentres son tu primera lista de tareas.

## Dos ejemplos del turismo

- **Un hotel** suele ser una entidad fácil de identificar, pero puede estar pobre en atributos. Si en internet solo consta que existe y no que tiene habitaciones adaptadas o parking, la IA no tiene con qué recomendarlo para quien necesita eso. Lo cuento en [GEO para hoteles](https://emirodgar.com/geo-hoteles-turismo).
- **Una ruta cultural** puede ni siquiera existir como entidad: la IA conoce cada monumento, pero no sabe que juntos forman una ruta. Ahí el trabajo empieza por crearla, como explico en [rutas culturales y destinos en la IA](https://emirodgar.com/rutas-culturales-destinos-ia).

## Del link building al entity building

Durante años, una publicación en un medio se valoraba sobre todo por el enlace. Ahora interesa también que el artículo describa bien a la entidad, explique sus atributos y la relacione con los temas que importan. Una mención con contexto, aunque no lleve enlace, refuerza lo que se sabe de ti.

Uno no sustituye al otro. Pero quien solo cuente enlaces se está perdiendo la mitad del trabajo.

## Conclusiones

- Una entidad es algo único que un sistema identifica por lo que es, no por cómo se escribe.
- Se compone de un identificador, atributos, relaciones y el contexto en el que aparece.
- En SEO vive en grafos de conocimiento; en GEO también en lo que el modelo ha aprendido o recupera. Las señales se solapan.
- Trabajarla es ser coherente en todas partes, explicar atributos concretos y conseguir que otros confirmen lo que dices.

Tu marca no es solo lo que cuentas de ti, sino lo que internet puede corroborar sobre ti.

Revisar esa coherencia, dentro y fuera de tu web, es uno de los bloques de mi [consultoría GEO](https://emirodgar.com/consultor-geo).

## Más sobre entidades, marca y reputación

**Explicar quién eres**

* [Datos estructurados para SEO](https://emirodgar.com/datos-estructurados)
* [Datos estructurados y la IA](https://emirodgar.com/datos-estructurados-seo-llm)
* [ChatGPT Business Hub, reclamar tu marca](https://emirodgar.com/chatgpt-business-hub-reclamar-marca)

**Ganar autoridad**

* [Qué es el E-E-A-T y cómo mejorarlo](https://emirodgar.com/eeat-seo)
* [Qué hay detrás del E-E-A-T](https://emirodgar.com/que-hay-realmente-detras-del-e-e-a-t-de-google)
* [Menciones de marca y digital PR](https://emirodgar.com/menciones-marca-digital-pr-ia)
* [Trabajar tu marca para el SEO](https://emirodgar.com/trabajar-tu-marca-para-el-seo)
* [Las webs que Google considera más fiables](https://emirodgar.com/analisis-paginas-fiables-google)

**Corregir lo que se dice de ti**

* [Auditar y proteger tu marca en la IA](https://emirodgar.com/proteccion-marca-ia)
* [Qué hacer si la IA repite información falsa](https://emirodgar.com/ia-informacion-erronea-marca)
* [Por qué la IA se inventa cosas](https://emirodgar.com/por-que-la-ia-se-inventa-cosas-y-como-puede-evitarse)

*Este artículo forma parte de la guía [El SEO en la era de la IA - Cómo optimizar para los modelos de lenguaje](https://emirodgar.com/seo-inteligencia-artificial).*
