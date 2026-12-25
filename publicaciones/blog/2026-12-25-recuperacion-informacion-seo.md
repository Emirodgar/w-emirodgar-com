---
title: Recuperación de información para SEO, de las palabras clave a los vectores
description: Cómo encuentra un buscador los documentos que responden a una consulta. Índice invertido, BM25, vectores y reordenación, explicados con código y datos propios.
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
layout: emirodgar_post
author: Emirodgar
lang: es_ES
sitemap: 1
feed: 1
date: 25-12-2026
folder: geo
permalink: recuperacion-informacion-seo
primary_cluster: relevance-engineering

---

Antes de ordenar resultados, un buscador tiene que encontrarlos. Parece obvio, pero mucha gente trabaja el SEO pensando solo en el orden y se olvida de que hay un paso previo en el que casi todo se descarta.

Ese paso se llama **recuperación de información**, y es bastante más antiguo que Google.

## Cómo funciona, por etapas

1. **Indexar.** Se procesa cada documento y se guarda de forma que se pueda buscar rápido.
2. **Recuperar.** Llega una consulta y se obtiene un grupo amplio de candidatos con un método barato.
3. **Reordenar.** Un sistema más lento y preciso analiza solo esos candidatos.
4. **Mostrar o redactar.** Un buscador enseña enlaces. Un asistente entrega los mejores fragmentos a un modelo que escribe la respuesta.

La clave está en el paso 2. Si no entras entre los candidatos, da igual lo bueno que sea tu contenido, porque nadie llega a evaluarlo.

## Buscar por palabras

El método clásico usa un **índice invertido**, como el índice alfabético de un libro: para cada palabra, la lista de documentos donde aparece. Después hay que puntuar, y la fórmula más conocida es **BM25**. Se apoya en tres ideas:

* Una palabra rara pesa más que una común.
* Repetirla ayuda, pero cada vez menos.
* En un texto largo, una aparición cuenta menos que en uno corto.

La segunda idea explica por qué repetir una keyword veinte veces no tenía sentido ni con la tecnología de hace décadas.

Aquí tienes una versión mínima en Python, sin librerías:

```python
import math
from collections import Counter

def bm25(consulta, documentos, k1=1.2, b=0.75):
    docs = [Counter(d.lower().split()) for d in documentos]
    largos = [sum(d.values()) for d in docs]
    media = sum(largos) / len(docs)
    notas = []
    for d, largo in zip(docs, largos):
        nota = 0
        for palabra in set(consulta.lower().split()):
            n = sum(palabra in x for x in docs)
            idf = math.log(1 + (len(docs) - n + 0.5) / (n + 0.5))
            f = d[palabra]
            nota += idf * f * (k1 + 1) / (f + k1 * (1 - b + b * largo / media))
        notas.append(round(nota, 2))
    return notas

textos = ["seo para hoteles en salamanca",
          "receta de tarta de queso",
          "hoteles con encanto y hoteles rurales"]
print(bm25("seo hoteles", textos))
```

El primer texto gana porque contiene las dos palabras. El tercero repite "hoteles", pero no compensa que le falte "seo".

## Buscar por significado

El problema de las palabras es evidente: quien busca "alojamiento" no encuentra "hotel". Para eso se usan los [embeddings](https://emirodgar.com/embeddings-seo), que convierten cada texto en una lista de números para que los que hablan de lo mismo queden cerca.

Tampoco es la solución a todo. Los vectores pueden fallar con códigos, referencias o nombres exactos. [Anthropic pone el ejemplo](https://www.anthropic.com/engineering/contextual-retrieval) de una búsqueda por un código de error concreto, donde un método por palabras acierta y el semántico puede pasarlo por alto.

## Por qué se combinan

En ese mismo trabajo, publicado en septiembre de 2024, midieron cuántas veces el fragmento correcto **no** aparecía entre los 20 primeros:

| Sistema | Fallos |
|---|---|
| Punto de partida | 5,7 % |
| Vectores, con contexto añadido a cada fragmento | 3,7 % |
| Vectores y BM25, los dos con contexto | 2,9 % |
| Lo anterior, con reordenación | 1,9 % |

El primer salto llega solo por explicar de qué documento sale cada fragmento. En [mi experimento con este blog](https://emirodgar.com/ingenieria-relevancia) vi algo parecido a pequeña escala: poner el título delante de cada pasaje mejoró más que cambiar de método.

Ese trabajo mide sistemas de documentación propios, no buscadores web. No lo traslades sin más a Google.

## Qué me llevo para el SEO

* **Usa las palabras exactas y también las del cliente.** El nombre técnico, el modelo y la referencia ayudan a la búsqueda literal. La forma en que la gente describe su problema ayuda a la otra.
* **Nombra el tema en cada sección.** Un encabezado como "Ventajas" no dice de qué. "Ventajas del renting para autónomos" sí.
* **No escondas lo específico.** Precios, medidas, normas y versiones son términos raros, y los términos raros distinguen.
* **Comprueba si el problema es de recuperación.** Si no apareces ni en búsquedas muy concretas de tu propio contenido, mira antes el rastreo y la [indexación](https://emirodgar.com/pagina-no-indexa) que el texto.

La recuperación decide quién se presenta al examen. La nota viene después.

*Este artículo forma parte de la guía [Ingeniería de relevancia, cómo buscan y eligen información Google y la IA](https://emirodgar.com/ingenieria-relevancia).*
