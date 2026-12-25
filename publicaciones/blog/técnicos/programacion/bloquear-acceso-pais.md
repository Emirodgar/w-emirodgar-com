---
title: ¿Cómo bloquear el acceso a una web a determinados países?
description: 
lang: es_ES
author: emirodgar
sitemap: 1
feed: 1
folder: programacion
layout: emirodgar_post
date: 27/01/2022
date_modified: 25/12/2026
permalink: bloquear-acceso-pais

---

Dentro de la vertical de turismo es bastante habitual que los visitantes -dependiendo de su geolocalización- sean redireccionados a una versión idiomática y con unos **precios establecidos para su mercado**, impiendo que puedan cambiar estos valores. En este caso no buscamos una redirección sino más bien un bloqueo. 

Aunque es algo atípico, en ciertos momento podemos requerir limitar o **bloquear el acceso a nuestra página web a visitantes de ciertos países**. He visto algunas prácticas -a mi juicio erróneas- a nivel SEO por las que se busca bloquear el acceso a ciertos países donde la experiencia de carga de nuestra web es baja, para que los valores globales de las Core Web Vitals salgan reforzados. Para obtener las CWV, Google hace uso de los datos de campo (*field data*) basados en los accesos reales al sitio; si bloqueas los lentos, mejoras la puntuación global.

> Esto no se trata de bloquear el rastreo e indexación a Google, sino de bloquear el acceso de usuarios de ciertos países -con conexión lenta- para que no sean contabilizados en las CWV. 

Como he comentado antes, a nivel SEO implementar un bloqueo por país no es recomendable. Además, si bloqueas rangos de IP sin cuidado puedes dejar fuera a Googlebot, que rastrea principalmente desde IPs de Estados Unidos, así que conviene [verificar y permitir sus IPs](https://emirodgar.com/detectar-googlebot). No obstante, voy a explicar cómo podríamos llevarlo a cabo ya que el conocimiento no ocupa lugar.

## Bloquear a través de archivo de configuración del servidor

Prácticamente todos los servidores web (Apache, Nginx, CIDR, Juniper, Web.config, MikroTik, etc) disponen de un archivo de configuración desde el cuál podemos permitir o denegar el acceso por IP. 

Bastará con que sepamos cuál es el código a incluir y el rango de IPs asociados a un país. Existen multitud de listados con los [rangos por país](https://lite.ip2location.com/spain-ip-address-ranges). 

Si lo queremos más fácil, podemos hacer uso de la herramienta [visitor blocker](https://www.ip2location.com/free/visitor-blocker) donde tendremos que seguir los siguientes pasos:

1. Seleccionar el país o países a bloquear
2. Seleccionar la versión de IP (Ipv4 o Ipv6)
3. Seleccionar el servidor web (para generar el código adaptado al mismo)

El código exportado deberemos añadirlo al final del archivo de configuración.
Aunque dependerá del servidor que hayamos seleccionado, el código resultante será similar al siguiente:

    <RequireAll>
    Require all granted
    Require not ip 5.0.1.0/24
    Require not ip 5.0.2.0/23
    Require not ip 5.0.8.0/21
    Require not ip 5.0.32.0/19
    Require not ip 5.1.0.0/24
    Require not ip 5.1.2.0/23
    ... 

## Bloquear de forma dinámica

Otra opción es extraer la IP del visitante en el momento de acceso a nuestra página web, obtener el país de forma dinámica a través de alguna API ([GeoPlugin](http://www.geoplugin.net), [IP-API](https://ip-api.com/), [IP registry](https://ipregistry.co/), etc) y aplicar una redirección evitando que el usuario pueda interactuar con nuestro sitio.

Este proceso es más costoso que el anterior a nivel de recursos puesto que por cada petición de acceso tenemos que hacer una validación a través de un script. De la otra forma es el propio servidor quién hace la comprobación y además se ahorra el tiempo de conexión con la API.

Si lo que quieres frenar son bots y no países, mira [cómo segmentar el bloqueo](https://emirodgar.com/segmentar-bloqueo-bots).

<!--stackedit_data:
eyJoaXN0b3J5IjpbMTcxNjgyNDkwLC00NjYxODg3ODIsNzQzNz
E5NDg4XX0=
-->