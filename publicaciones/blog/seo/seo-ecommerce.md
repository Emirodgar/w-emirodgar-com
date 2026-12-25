---
title: SEO para ecommerce, guía para tiendas online
description: Guía de SEO para ecommerce. Categorías, filtros, fichas, productos agotados, datos estructurados, imágenes y qué cambia con las compras asistidas por IA.
lang: es_ES
author: emirodgar
sitemap: 1
feed: 1
date: 27/01/2022
date_modified: 25/12/2026
folder: seo
layout: emirodgar_post
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
permalink: seo-ecommerce
primary_cluster: ecommerce
---

El **SEO para ecommerce** se parece al de cualquier web, con un problema añadido: la cantidad. Una tienda con mil productos y seis filtros puede generar decenas de miles de URLs sin que nadie lo haya decidido.

En esta guía repaso qué trabajar y en qué orden, para que puedas hacerlo tú o entender lo que te proponen. Si buscas a alguien que lo haga contigo, eso lo cuento en [consultor SEO para ecommerce](https://emirodgar.com/consultor-seo-ecommerce).

## Por dónde empezar

1. Que Google pueda rastrear e indexar lo que vende, y solo eso.
2. Categorías que respondan a cómo busca la gente.
3. Fichas con información que no tengan las demás tiendas.
4. Datos de producto correctos en la web y en Merchant Center.
5. Medir ventas, no solo visitas.

## Las categorías son tus páginas más importantes

Quien busca «zapatillas de trail mujer» quiere elegir, así que Google suele enseñar listados. Por eso la categoría merece más trabajo que la ficha:

* **Una categoría por intención.** Si dos listados responden a la misma búsqueda, sobra uno.
* **Nombres de cliente, no de almacén.** Mira cómo lo buscan antes de bautizarla.
* **Texto que ayude a elegir.** Dos párrafos útiles valen más que mil palabras al final de la página.
* **Enlaces internos** desde la portada, el menú y las categorías hermanas. Aquí explico [cómo auditarlos](https://emirodgar.com/auditoria-enlazado-interno).

## Filtros sin control, el problema típico

Cada combinación de talla, color y precio puede crear una URL. Google propone [dos caminos](https://developers.google.com/search/docs/crawling-indexing/crawling-managing-faceted-navigation) según lo que quieras hacer con ellas:

* **Si no necesitas que aparezcan en Google,** bloquea su rastreo en robots.txt o usa fragmentos (`#`) para los filtros. La etiqueta canonical y el `nofollow` también ayudan, aunque Google los considera menos eficaces a largo plazo.
* **Si quieres que aparezcan,** usa siempre el mismo orden de filtros, separa los parámetros con `&` y devuelve un 404 cuando la combinación no tenga productos.

¿Cuáles indexar? Las que la gente busca y tienen producto suficiente. «Zapatillas de trail mujer Gore-Tex», quizá. «Talla 38, azul, de 60 a 70 €», no.

Para profundizar, tienes [parámetros en la URL](https://emirodgar.com/parametros-url-seo), [etiqueta canonical](https://emirodgar.com/etiqueta-canonica) y [paginación en listados](https://emirodgar.com/paginacion-listados-buenas-practicas-seo).

## La ficha de producto

* **Título claro,** con marca, modelo y el atributo que decide la compra.
* **Descripción propia.** La del fabricante la tienen todos. Añade para quién es, para quién no y las dudas que te llegan por atención al cliente.
* **Opiniones reales,** visibles en la página.
* **Precio, stock, envío y devoluciones** en texto, sin tener que abrir tres pestañas.

¿Sigue mereciendo la pena escribirla si los agentes leen feeds? Lo analizo en [el copy de producto y la IA](https://emirodgar.com/copy-pagina-producto-ia).

## Productos agotados y descatalogados

| Situación | Qué haría |
|---|---|
| Agotado, pero vuelve | Mantener la página, marcarlo como agotado y ofrecer alternativas |
| Descatalogado con sustituto claro | Redirección 301 al sustituto |
| Descatalogado sin sustituto, con visitas o enlaces | Mantenerla informando y enlazando a su categoría |
| Descatalogado y sin valor | 404 o 410 |

Lo que no haría es redirigir todo a la portada. No ayuda al usuario, y Google puede tratarlo como un error.

Para enterarte a tiempo, puedes [monitorizar el stock con Google Analytics](https://emirodgar.com/monitorizar-stock-ecommerce-analytics).

## Datos estructurados y Merchant Center

Marca las fichas con [`Product`](https://developers.google.com/search/docs/appearance/structured-data/product), con precio, moneda y disponibilidad, y añade valoraciones solo si las tienes. `BreadcrumbList` ayuda a entender la jerarquía, y `LocalBusiness` tiene sentido si hay tienda física.

Dos avisos:

* **Lo marcado tiene que coincidir con lo que se ve.** Un precio en el código y otro en la página da problemas.
* **Las preguntas frecuentes ya no dan resultado enriquecido.** Google dejó de mostrarlo en mayo de 2026. Tener preguntas útiles sigue siendo buena idea, pero hazlo por tus clientes.

Sube también tu catálogo a **Google Merchant Center**. No es solo para anuncios: los productos pueden aparecer en resultados gratuitos.

Más detalle en [datos estructurados para SEO](https://emirodgar.com/datos-estructurados).

## Imágenes

En moda, decoración o recambios mucha gente busca con los ojos. Usa fotos propias, nombres de archivo descriptivos, texto alternativo y un peso razonable. Aquí tienes la guía de [optimización de imágenes](https://emirodgar.com/optimizacion-imagenes-seo).

## Si también tienes tienda física

Tu [ficha de Google](https://emirodgar.com/perfiles-google-business) y el [SEO local](https://emirodgar.com/posicionamiento-seo-local) atraen a quien busca cerca y quiere recogerlo hoy.

## Qué cambia con la IA

Parte de la comparación ya ocurre dentro de un asistente. Cambia menos de lo que parece en la web y más en la información de producto, que tiene que ser completa y coherente en todas partes.

* [GEO para ecommerce](https://emirodgar.com/geo-ecommerce), cómo aparecer en las compras con IA
* [Cómo compra la gente con IA](https://emirodgar.com/compradores-ia-demanda-dificil-de-keywordizar)
* [Google AP2](https://emirodgar.com/google-ap2-protocolo-compras-online-ia), el protocolo para que un agente pueda pagar

## Medir ventas

El tráfico de una tienda puede subir mientras bajan las ventas. Separa por tipo de página y mira en qué paso se pierde la gente, con un [funnel de compra en Google Analytics](https://emirodgar.com/funnel-compra-ecommerce).

## Casos reales

* [Un ecommerce con más de 250.000 URLs](https://emirodgar.com/caso-exito-seo-ecommerce) que llevaba un año cayendo.
* [La caída de Nike](https://emirodgar.com/analisis-seo/caida-de-nike), comparada con Adidas y otras marcas.

¿Tu tienda está en Shopify? Tengo una [guía específica](https://emirodgar.com/shopify-seo). Y si vas a cambiar de plataforma, lee antes cómo [planificar la migración](https://emirodgar.com/migracion-seo).
