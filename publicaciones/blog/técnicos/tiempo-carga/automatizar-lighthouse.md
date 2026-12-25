---
title: Automatizar análisis de Lighthouse para múltiples páginas
description: Optimiza tu tiempo y automatiza el rendimiento de múltiples URLs dentro de tu sitio web
lang: es_ES
author: Emirodgar
sitemap: 1
feed: 1
date: 27/01/2022
date_modified: 25/12/2026
folder: programacion
layout: emirodgar_post
image: https://emirodgar.com/cdn/images/og/estrategia-seo.png
permalink: automatizar-analisis-lighthouse
primary_cluster: web-performance

---

Lighthouse es una  [herramienta gratuita de Google](https://developers.google.com/web/tools/lighthouse/?hl=es)  para poder analizar una web en base a rendimiento, accesibilidad, mejores prácticas y SEO.

> Actualmente podemos utilizar Lighthouse a través de [PageSpeed](https://developers.google.com/speed/pagespeed/insights/?hl=es), [Web.dev](https://web.dev) o como extensión del navegador pero siempre nos limita a analizar URLs de forma individual.

En este artículo os enseñaré cómo podemos **automatizar** el proceso de análisis con Lighthouse **para múltiples URLs**. Los pasos son los siguientes:

 1. [Instalamos Lighthouse en nuestro ordenador](#instalacion)
 2. [Ejecutamos múltiples análisis](#analisis)
 3. [Cargamos los datos para su análisis](#carga)
 4. [Exportamos los datos a la web](#exportar)

Un buen tiempo de carga es un  [factor SEO](https://emirodgar.com/factores-seo)  relevante que nos ayudará a **mejorar posicionamiento web** y favorecer la experiencia de nuestros visitantes, especialmente a aquellos que lo hacen a través de dispositivos móviles.

Lighthouse también es la herramienta que recomiendo para validar y optimizar una [Progressive Web App](https://emirodgar.com/como-crear-una-progressive-web-app). Eso sí, cuidado con usar estos datos para [bloquear el acceso a países con mala conexión](https://emirodgar.com/bloquear-acceso-pais) solo para maquillar la puntuación media de Core Web Vitals: es una práctica que no recomiendo.

Entre las mejoras técnicas que más impactan en tu puntuación de Lighthouse están [descomprimir el CSS](https://emirodgar.com/descomprimir-css-comprimido) para poder editarlo y aplicar [Lazy Load en tus imágenes](https://emirodgar.com/lazy-load-carga-bajo-demanda-imagenes) para no cargar de más.


> Lighthouse ya no solo mide rendimiento: la versión 13.5 añade la auditoría **Agentic Resource Discovery**, que comprueba si tu sitio publica un catálogo de recursos para agentes de IA. Te lo explico en [SEO en la era de la IA](https://emirodgar.com/seo-inteligencia-artificial).

## Lo nuevo en los informes de Lighthouse: navegación agéntica

Además de las cuatro categorías de siempre (rendimiento, accesibilidad, prácticas recomendadas y SEO), los informes de [PageSpeed Insights](https://pagespeed.web.dev/) incluyen ahora una quinta métrica: **Navegación agéntica**. Mide hasta qué punto tu web está preparada para que los agentes de IA la entiendan y naveguen por ella.

Así se ve el informe de esta misma web, analizada el 4 de noviembre de 2026 en móvil:

![Informe de PageSpeed Insights de emirodgar.com con 90 en rendimiento, 94 en accesibilidad, 96 en prácticas recomendadas, 100 en SEO y 1/2 en navegación agéntica](/cdn/images/posts/lighthouse-pagespeed-puntuaciones-emirodgar.png){:class="img-responsive"}

A diferencia del resto de categorías, la navegación agéntica no se puntúa de 0 a 100 sino con una fracción de auditorías superadas (en mi caso, 1/2). Es un buen motivo para analizar tus URLs de forma periódica: los criterios de Lighthouse cambian y conviene detectar cuanto antes qué páginas se quedan atrás.

Si desglosamos el rendimiento, obtenemos un 90 sobre 100. La puntuación se calcula a partir de métricas como FCP, LCP, TBT, CLS y Speed Index, y es aquí donde se ve qué métrica penaliza más. En mi caso el CLS es el que no llega al verde.

![Puntuación de rendimiento 90 en móvil con el detalle de las métricas FCP, LCP, TBT, CLS y SI](/cdn/images/posts/lighthouse-pagespeed-rendimiento-movil-emirodgar.png){:class="img-responsive"}

## 1- <a name="instalacion"></a> Instalamos Lighthouse en nuestro ordenador

El primer paso será instalar en nuestro ordenador Node.js, npm y Lighthouse. Para los dos primeros,  [seguiremos estas instrucciones](https://www.npmjs.com/get-npm).

Aunque en la guía oficial hacen referencia a  **lighthouse**  yo os recomiendo hacer uso de  **lighthouse-batch**  para poder analizar múltiples URLs a la vez.

Una vez que tengamos npm instalado, abrimos una consola de Windows (cmd.exe) y ejecutamos el siguiente comando:

```bash
npm install -g lighthouse-batch

```
Esperamos a que termine la instalación y tendremos todo listo para comenzar a analizar.

## 2- <a name="analisis"></a> Ejecutamos múltiples análisis

Ahora ya podemos generar tantos análisis como queramos. El comando que debemos usar será el siguiente. Os dejo un enlace hacia la  [documentación completa de lighthouse-batch](https://github.com/mikestead/lighthouse-batch).

```bash
lighthouse-batch -s [url1],[url2],[urlN] -g --out C:/[ruta-donde-exportar]

```

Lo que yo he hecho ha sido sacar todas las URLs del  [sitemap XML](https://emirodgar.com/sitemap.xml), después he [preparado el listado separado por comas](https://convert.town/column-to-comma-separated-list)  y por último he creado un [fichero .bat](https://norfipc.com/utiles/tutorialbatch1.html) para ejecutar el comando ```lighthouse-batch```.

> La salida por defecto de los informes es  **JSON**  pero se puede modificar

> Si prefieres no instalar nada en local, también puedes automatizar el análisis con la [API de PageSpeed Insights](https://developers.google.com/speed/docs/insights/v5/get-started), que devuelve el mismo informe de Lighthouse en JSON para cada URL que le pases (necesitarás una clave de API gratuita).

El último paso ha sido dar de alta una [tarea en Windows](https://answers.microsoft.com/es-es/windows/forum/all/aprende-a-usar-el-programador-de-tareas-de-windows/015b8362-95be-4460-ac51-a0917e4a2d4b) para que se ejecute el fichero .bat todos los días a la misma hora. De esta forma todas las URLs serán analizadas diariamente.

## 3- <a name="carga"></a>Cargamos los datos para su análisis

Si todo ha ido bien, los informes han sido generados en nuestro ordenador por lo que el siguiente paso será subirlos a internet de tal modo que sean accesibles para su análisis. Para ello haré uso de Google Sheets.

He creado otro fichero .bat que se lanza 30 minutos después -así me aseguro de que han terminado todos los informes- y que sube los resultados a mi página web [https://emirodgar.com/rendimiento/json/emirodgar_com_.report.json](https://emirodgar.com/rendimiento/json/emirodgar_com_.report.json).

> Existen múltiples formas para subir los informes generados a internet; yo los cargo vía [FTP](https://www.discoduroderoer.es/comando-ftp-en-windows/). 

Una vez accesibles, importo los ficheros JSON en Google Sheets haciendo uso de la librería  [ImportJSON](https://github.com/bradjasper/ImportJSON).

<amp-img alt="Listado de URLs analizadas con Lighthouse"
  src="https://i.imgur.com/IrL1alS.png"
  width="675"
  height="445"
  layout="responsive">
</amp-img>

El resultado es el que podéis ver en la imagen anterior. Cada URL tiene su propio análisis en el que podemos identificar mediante colores su puntuación.

> Dejo el [template de Google Sheets](https://docs.google.com/spreadsheets/d/1whDp-4iFdMzHZiX0zg9_cndFdHpFS1xI_RHINBFr_E8/edit?usp=sharing) que he utilizado para que podáis hacer una copia (Archivo > Crear una copia). Sólo hay que actualizar la pestaña "data" con los enlaces a los JSON de los resultados.

Con esto ya tendríamos diariamente el análisis del rendimiento web de todas y cada una de las URLs que forman nuestro sitio web.

## 4- <a name="exportar"></a>Exportamos los datos a la web

Si quisiéramos mostrar los resultados en nuestra página web podríamos hacerlo importando directamente los ficheros JSON o desde la hoja de cálculo que hemos creado. 

Una vez que tengamos accesible los resultados en formato JSON utilizaremos [getJSON de jQuery](https://api.jquery.com/jquery.getjson/) para recuperarlos y mostrarlos a nuestro gusto.

```javascript
$.getJSON(url, function(data) {

    for (var i = 0, len = data.length; i < len; i++) {

        score = data[i].score.replace("0.", "");
        scoreContent += "URL:" + data[i].url + " / Resultado:" + score;
    }

    $('.results').html(scoreContent);
});
```
Necesitaremos crear el elemento HTML donde se cargará la información.
```html
<div class="results"></div>
```

El código anterior es un ejemplo y sólo muestra una parte de la información que recibimos. A partir de aquí, y con los conocimientos obtenidos, podremos modificar y adaptar este proyecto a nuestras necesidades.


### 4.1- Conectar directamente con Google Sheets

Si en nuestra hoja de cálculo hemos calculado nuevas métricas, podemos conectarla directamente con nuestra web para que ésta sea el flujo de información en JSON.

Para que esto funcione tendremos que [publicar nuestra hoja](https://support.google.com/docs/answer/183965?co=GENIE.Platform%3DDesktop&hl=es) y compartirla para todo el mundo. Una vez lista podrá ser accedida de la siguiente forma:

```
https://docs.google.com/spreadsheets/d/[ID]/gviz/tq?tqx=out:json

```

> El antiguo formato `spreadsheets.google.com/feeds/list/[ID]/1/public/values?alt=json` está obsoleto, así que utiliza el endpoint anterior.

El ID será el que aparezca en nuestra URL y el contenido, en nuestro caso, será exportado de nuevo en JSON.

```
https://docs.google.com/spreadsheets/d/[ID]/edit#gid=0

```

A partir de este momento podremos utilizar dicha URL como fuente de origen de los datos en lugar de los ficheros JSON que habíamos subido inicialmente.

Para interpretar los resultados y saber qué arreglar primero, sigue por [Core Web Vitals, problemas y soluciones](https://emirodgar.com/core-web-vitals-problemas).

<!--stackedit_data:
eyJoaXN0b3J5IjpbLTk3MjMyOTk5MCwtODMxOTU3Njg4LC03Nz
c2NTMwNTFdfQ==
-->