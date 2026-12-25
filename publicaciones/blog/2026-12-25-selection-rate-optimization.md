---
title: Selection rate optimization, qué es y qué hay de cierto
description: Qué es la selection rate optimization (SRO), qué datos la respaldan y qué limitaciones tiene. Cómo aprovechar la idea sin darla por demostrada.
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
date: 25-12-2026
folder: geo
permalink: selection-rate-optimization
primary_cluster: relevance-engineering

---

La **selection rate optimization** (SRO) busca aumentar las veces que una IA elige tu contenido entre las fuentes que tiene disponibles para responder.

El nombre lo propuso la agencia DEJAN. Dan Petrovic, su fundador, la presenta como el [equivalente a optimizar el CTR](https://dejan.ai/blog/selection-rate-optimization/) en la búsqueda con IA: el CTR mide cuántas personas eligen tu enlace y la *selection rate*, cuántas veces te elige el modelo.

La [fórmula que propone](https://dejan.ai/blog/sro-grounding-snippets/) es sencilla:

> Selection rate = (veces que te selecciona / total de resultados disponibles) × 100

## La idea que sí me convence

Aparecer entre los candidatos y ser elegido son problemas distintos, y se arreglan de forma distinta.

| Situación | Dónde está el problema | Por dónde empezar |
|---|---|---|
| No estás entre los resultados | Recuperación | Rastreo, indexación, contenido que falta |
| Estás, pero no te usan | Selección | Respuesta más clara, datos propios, reputación |
| Te usan, pero te cuentan mal | Uso | Contradicciones, datos caducados, contexto |

Es la misma división que propongo en [ingeniería de relevancia](https://emirodgar.com/ingenieria-relevancia).

## Los datos que hay

En diciembre de 2025, DEJAN publicó un [análisis de 7.060 consultas y 2.275 páginas](https://dejan.ai/blog/how-big-are-googles-grounding-chunks/) a partir de lo que devuelve la API de Gemini. En marzo de 2026 lo [incorporó a su explicación de la SRO](https://dejan.ai/blog/sro-grounding-snippets/). Lo más llamativo:

* **Hay un presupuesto.** El modelo recibiría unas 2.000 palabras por consulta, sumando todas las fuentes.
* **La posición cuenta.** La primera fuente aportaría el 28 % del texto y la quinta, el 13 %.
* **Las páginas largas no aportan mucho más.** De una página de menos de 1.000 palabras se usaría de media el 61 %. De una de más de 3.000, el 13 %.

Ojo con la última. No significa que lo corto gane. En palabras, las páginas más largas aportaban algo más (544 de media frente a 370). Lo que baja es la proporción.

## Los límites

* **Es una sola fuente.** No he encontrado a nadie independiente que lo haya replicado.
* **Hay un interés comercial.** DEJAN acuñó el término y vende el servicio. No lo invalida, pero conviene saberlo.
* **Mide la API de Gemini**, no lo que ve una persona en AI Mode, y menos lo que hace ChatGPT.
* **Los datos en bruto no son públicos.** DEJAN [reconoce](https://dejan.ai/blog/grounding-snippets/) que no controló factores como la autoridad o la frescura de las páginas, y que no los publica por confidencialidad de sus clientes. Pide tomarlos como una señal, no como un hecho cerrado.
* **Google no lo respalda.** De hecho, [dice que no hace falta](https://developers.google.com/search/docs/appearance/ai-features) escribir de una forma especial para la búsqueda generativa.

## Lo que más pesa, según DEJAN

Para Petrovic, la mayor palanca es lo que [llama *primary bias*](https://dejan.ai/blog/sro-grounding-snippets/): la percepción que el modelo ya tiene de tu marca sobre un tema, antes de leer nada.

Encaja con algo que otros han observado en ChatGPT y que recojo en [contenido citable](https://emirodgar.com/contenido-citable-query-fan-out): muchas veces el modelo ya tiene en mente a quién va a nombrar. Si es así, la reputación fuera de tu web influye en la selección tanto o más que el texto. Es una hipótesis razonable, no un hecho demostrado.

## Cómo lo probaría yo

1. **Elige 20 preguntas** de tu negocio en las que ya estés entre los resultados de Google.
2. **Repítelas varias veces** en el mismo asistente. Una sola respuesta no dice nada, porque cambian.
3. **Anota tres cosas**: si apareces como fuente, si te mencionan y qué frase usan.
4. **Cambia solo una** en la mitad de las páginas. Por ejemplo, responder en la primera frase.
5. **Compara** con la otra mitad unas semanas después.

Con 20 preguntas no vas a demostrar nada, pero sí a detectar si merece la pena probar en serio. El método completo está en [GEO deja de adivinar y empieza a probar](https://emirodgar.com/geo-empieza-a-probar).

## Mi opinión

Me quedo con la pregunta y no con las siglas. "Estoy entre los candidatos, ¿por qué no me eligen?" es una pregunta excelente. Pero no contrataría a nadie que me prometiera subir un porcentaje de selección que ninguna plataforma publica.

*Este artículo forma parte de la guía [Ingeniería de relevancia, cómo buscan y eligen información Google y la IA](https://emirodgar.com/ingenieria-relevancia).*
