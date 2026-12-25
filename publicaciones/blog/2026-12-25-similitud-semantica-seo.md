---
title: Similitud semántica en SEO, cómo medirla y cuándo no fiarse
description: Qué es la similitud del coseno, cómo calcularla en Python y cómo usarla para revisar solapes y enlaces internos sin convertirla en una nota de calidad.
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
date: 25-12-2026
folder: geo
permalink: similitud-semantica-seo
primary_cluster: relevance-engineering

---

La **similitud semántica** mide cuánto se parecen dos textos por lo que dicen. En SEO sirve para encontrar páginas que se solapan, artículos que deberían enlazarse o consultas que piden lo mismo.

También se ha convertido en una de esas cifras que se usan mal. Vamos por partes.

## La similitud del coseno

Cada texto se convierte en un vector, como explico en [embeddings y SEO](https://emirodgar.com/embeddings-seo). La **similitud del coseno** mide el ángulo entre dos vectores: si apuntan en la misma dirección, el valor se acerca a 1. Si no tienen nada en común, se acerca a 0.

Esta versión solo cuenta palabras, pero la operación es la misma con cualquier modelo:

```python
import math
from collections import Counter

def coseno(a, b):
    a, b = Counter(a.lower().split()), Counter(b.lower().split())
    producto = sum(a[p] * b[p] for p in a)
    norma = lambda v: math.sqrt(sum(n * n for n in v.values()))
    return round(producto / (norma(a) * norma(b)), 2)

print(coseno("seo para hoteles", "seo para restaurantes"))
print(coseno("seo para hoteles", "posicionamiento de alojamientos"))
```

El resultado es 0,67 y 0. El segundo par significa casi lo mismo y obtiene un cero, porque no comparte ninguna palabra. Es justo lo que intentan resolver los modelos neuronales.

## Qué salió al medir mi blog

El 25 de diciembre de 2026 comparé 176 artículos entre sí con un método clásico (LSA). La similitud mediana entre dos artículos cualesquiera fue 0,06. Estos son algunos pares:

| Artículos | Similitud |
|---|---|
| [Menciones de marca](https://emirodgar.com/menciones-marca-digital-pr-ia) y [Wikipedia, podcasts y Reddit](https://emirodgar.com/wikipedia-podcasts-reddit-citas-ia) | 0,38 |
| [Zero-click](https://emirodgar.com/zero-click-caida-ctr-ia) y [medir la visibilidad en IA](https://emirodgar.com/medir-visibilidad-ia) | 0,35 |
| [Rastrear JavaScript](https://emirodgar.com/rastrear-javascript) y [CSR vs SSR](https://emirodgar.com/csr-vs-ssr-rastreadores-javascript) | 0,34 |
| [Qué es GEO](https://emirodgar.com/que-es-geo) y [SEO en la era de la IA](https://emirodgar.com/seo-inteligencia-artificial) | 0,20 |

El último me interesaba especialmente, porque son dos guías generales y podían pisarse. Con este método no se parecen tanto como temía. Eso no descarta que compitan por alguna búsqueda, y para saberlo hay que mirar Search Console.

Fíjate en otra cosa: aquí un 0,38 es de lo más alto que hay. Con otro modelo sería un valor bajo. Por eso **no existe un umbral universal**.

## Cuándo no fiarse

* **Parecido no es duplicado.** Dos fichas de producto pueden ser casi iguales y ser necesarias las dos.
* **Parecido no es canibalización.** La canibalización se ve cuando dos URLs se alternan o compiten por la misma consulta, no en un número.
* **Parecido no es relevancia.** "Cómo cancelar mi cuenta" y "cómo no cancelar mi cuenta" son muy similares y piden cosas distintas.
* **El método condiciona el resultado.** Un [trabajo de 2024](https://arxiv.org/abs/2403.05440) firmado por Steck, Ekanadham y Kallus muestra que, en ciertos modelos, la similitud del coseno puede dar valores arbitrarios, y pide no usarla a ciegas.

En la [documentación interna de Google que se filtró en 2024](https://ipullrank.com/google-algo-leak) aparecían atributos como *siteFocusScore* y *siteRadius*, que se suelen interpretar como medidas de cuánto se centra un sitio en un tema. Sabemos que los nombres existían. No sabemos cómo se calculan ni si se usan para posicionar.

## Cómo la uso

1. Calculo la similitud entre todas las páginas de una sección.
2. **Ordeno los pares** y miro los más altos, sin fijar un umbral de antemano.
3. Para cada par me hago tres preguntas: ¿responden a la misma intención? ¿Se enlazan? ¿Compiten en Search Console?
4. Decido. Las opciones son enlazar, diferenciar, unir o no hacer nada, que muchas veces es lo correcto.

La herramienta te ahorra buscar los pares. La decisión sigue siendo tuya.

*Este artículo forma parte de la guía [Ingeniería de relevancia, cómo buscan y eligen información Google y la IA](https://emirodgar.com/ingenieria-relevancia).*
