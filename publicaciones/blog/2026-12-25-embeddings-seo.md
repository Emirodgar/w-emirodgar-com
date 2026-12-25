---
title: Embeddings y SEO, qué son y para qué los uso
description: Qué son los embeddings, cómo representan el significado de un texto y qué usos tienen en SEO. Agrupar consultas, enlazado interno y sus límites.
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
date: 25-12-2026
folder: geo
permalink: embeddings-seo
primary_cluster: relevance-engineering

---

Un **embedding** es una lista de números que representa un texto, una imagen o cualquier otro contenido. Los contenidos que se parecen acaban con números parecidos, y eso permite compararlos con una operación sencilla.

Piensa en un mapa. Dos ciudades cercanas tienen coordenadas parecidas. Un embedding hace lo mismo con el significado, solo que en lugar de dos coordenadas usa cientos o miles.

## Por qué le importan a un SEO

Porque buena parte de la búsqueda actual trabaja con representaciones de este tipo. Google describe *neural matching* como un sistema que entiende [representaciones de conceptos en consultas y páginas](https://developers.google.com/search/docs/appearance/ranking-systems-guide) y las relaciona. Los asistentes con [RAG](https://emirodgar.com/crear-asistente-conocimiento-ia-rag/) suelen usarlos para localizar fragmentos.

No significa que puedas "optimizar tus embeddings" para Google. No sabemos qué modelo usa ni qué peso tiene, y los que podemos calcular nosotros son otros.

## Para qué los uso

* **Agrupar consultas.** Juntar miles de búsquedas de Search Console por significado y no por coincidencia de palabras.
* **Encontrar enlaces internos.** Detectar artículos cercanos que no se enlazan entre ellos.
* **Detectar solapes.** Localizar páginas que quizá compiten por lo mismo. Lo cuento en [similitud semántica](https://emirodgar.com/similitud-semantica-seo).
* **Mapear redirecciones.** Proponer un destino para cada URL antigua en una [migración](https://emirodgar.com/migracion-seo). Siempre con revisión humana.
* **Ver huecos.** Comparar las preguntas de tus clientes con lo que tienes publicado.

En los cinco casos el embedding **propone y tú decides**.

## Cómo se obtienen

Hay dos caminos:

1. **Un modelo neuronal**, por API o en tu equipo. Es lo habitual hoy y lo que mejor capta sinónimos y matices. Screaming Frog permite conectarse a estos modelos sin programar.
2. **Métodos clásicos como LSA**, que buscan patrones en qué palabras aparecen juntas. Son más limitados, pero gratuitos, rápidos y fáciles de entender.

Para el [experimento de este blog](https://emirodgar.com/ingenieria-relevancia) usé el segundo. Con 175 artículos, el proceso completo tardó unos cuatro segundos en mi equipo.

## Lo que aprendí al probarlo

Preparé 20 consultas que describían un problema sin usar sus palabras. Hubo aciertos bonitos: "me voy a cambiar de dominio y no quiero perder visitas" encontró la guía de migraciones, a la que la búsqueda por palabras puso tercera.

Y hubo fallos sonoros. "Leer una web antigua que ya no existe" tenía que llevar al artículo sobre Wayback Machine, y acabó en el último puesto de 175. Para nosotros la relación es evidente. Para un método que solo ha leído mi blog, no.

Un modelo neuronal entrenado con mucho más texto debería hacerlo mejor. No lo he comprobado, y por eso no te doy una cifra.

## Tres errores frecuentes

* **Comparar números de modelos distintos.** Un 0,8 de un modelo no equivale al 0,8 de otro.
* **Meter la página entera en un solo vector.** Si trata cinco temas, el resultado es una media que no representa bien ninguno.
* **Reescribir para subir la cifra.** Acabas con un texto que se parece más a la consulta y ayuda menos a quien la hizo.

## Por dónde empezar

Exporta las consultas de Search Console de una sola sección, agrúpalas y compara el resultado con cómo las habrías agrupado tú. Las diferencias son lo interesante: unas serán errores del modelo y otras, temas que no habías visto.

*Este artículo forma parte de la guía [Ingeniería de relevancia, cómo buscan y eligen información Google y la IA](https://emirodgar.com/ingenieria-relevancia).*
