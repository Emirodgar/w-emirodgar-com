---
title: Grounding en inteligencia artificial, qué es y cómo afecta a tu web
description: El grounding es apoyar la respuesta de una IA en fuentes concretas. Qué es, en qué se diferencia de RAG, cómo funciona en Gemini y qué puedes hacer tú.
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
date: 25-12-2026
folder: geo
permalink: grounding-inteligencia-artificial
primary_cluster: relevance-engineering

---

El **grounding** consiste en apoyar la respuesta de una IA en información concreta y comprobable, en lugar de dejar que conteste solo con lo que aprendió al entrenarse. Se suele traducir como "fundamentación" o "anclaje", aunque casi todo el mundo usa el término en inglés.

> En electricidad, *grounding* es la toma de tierra. Aquí hablamos solo de inteligencia artificial, aunque la imagen sirve: es lo que mantiene la respuesta con los pies en el suelo.

## Por qué hace falta

Un modelo de lenguaje no consulta una base de datos cuando responde. Genera texto probable. Suele acertar, pero no sabe lo que ha pasado después de su entrenamiento y [a veces se inventa cosas](https://emirodgar.com/por-que-la-ia-se-inventa-cosas-y-como-puede-evitarse).

Con grounding, el modelo recibe información antes de responder y puede indicar de dónde sale. Reduce los errores, pero no los elimina: puede apoyarse en una fuente equivocada o entenderla mal.

## Cómo funciona en Gemini

Google lo explica en la [documentación de su API](https://ai.google.dev/gemini-api/docs/google-search). Resumido:

1. Llega la pregunta del usuario.
2. El modelo decide si buscar en Google puede mejorar la respuesta.
3. Si es así, genera una o varias búsquedas y las ejecuta.
4. Procesa los resultados.
5. Redacta la respuesta y devuelve las citas, que unen cada parte del texto con su URL.

Hay dos detalles que me parecen importantes. El modelo **puede decidir no buscar**, y entonces tu web no interviene. Y las búsquedas **las escribe el modelo**, no el usuario, que es la idea del [query fan-out](https://emirodgar.com/contenido-citable-query-fan-out).

Es el funcionamiento de la API para desarrolladores. La aplicación de Gemini o AI Mode pueden comportarse de otra manera.

## Grounding, RAG y citas

Se mezclan mucho, así que lo separo:

* **Grounding** es el objetivo, que la respuesta se apoye en algo verificable.
* **RAG** es una forma de conseguirlo, buscando documentos y entregándoselos al modelo. Lo explico en [cómo crear un asistente con RAG](https://emirodgar.com/crear-asistente-conocimiento-ia-rag/).
* **La cita** es la parte visible. Una fuente puede haber influido sin aparecer citada.

## Lo que se ha medido

Dan Petrovic, de la agencia DEJAN, publicó en diciembre de 2025 un [análisis de más de 7.000 consultas](https://dejan.ai/blog/how-big-are-googles-grounding-chunks/) con la API de Gemini. Según sus datos, el modelo recibe unas 2.000 palabras por consulta, repartidas entre varias fuentes, y de las páginas largas solo llega una pequeña parte.

Es un trabajo interesante, pero Google no lo ha confirmado y DEJAN vende servicios basados en esa idea. Entro en detalle en [selection rate optimization](https://emirodgar.com/selection-rate-optimization).

## Qué puedes hacer

* **Permitir el acceso.** Entrenar un modelo y usar tu web para responder son cosas distintas, y hay [controles diferentes](https://emirodgar.com/bloquear-rastreador-ia). Bing, por ejemplo, tiene una preferencia específica para el grounding.
* **Dejar el dato claro.** Cifra, condición, fecha y sujeto en la misma frase.
* **Mantener lo que cambia.** Precios, horarios, plazos y normativa son lo que más sentido tiene consultar en directo.
* **No contradecirte.** Si tu web dice una cosa y tu ficha de Google otra, el modelo tendrá que elegir.
* **Medirlo.** Bing Webmaster Tools enseña consultas de grounding en las que aparece tu sitio. Lo cuento en [cómo medir la visibilidad en IA](https://emirodgar.com/medir-visibilidad-ia).

Si la IA va a hablar de ti de todas formas, mejor que lo haga apoyándose en algo que hayas escrito tú.

*Este artículo forma parte de la guía [Ingeniería de relevancia, cómo buscan y eligen información Google y la IA](https://emirodgar.com/ingenieria-relevancia).*
