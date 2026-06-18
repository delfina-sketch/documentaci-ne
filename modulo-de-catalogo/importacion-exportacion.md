---
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
---

# 👕 Importación/exportación

## Descripción

El módulo de Importación/exportación es muy útil para poder realizar de forma masiva tareas diarias relacionadas al catálogo. Saber dominarlo nos será muy beneficioso para simplificar y acortar tiempos de trabajo.

{% hint style="info" %}
Para no romper el exportador, nunca es recomendable exportar más de 10.000 líneas. El límite de excel de filas es 65.000, por lo que exportar más registros que esos directamente hará que no nos exporte toda la información requerida.
{% endhint %}

## Todos los productos

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.20.54.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Para referencias sobre la edición de la planilla, remitirse a [**Carga masiva** ](carga-de-productos-y-skus.md#carga-masiva)dentro de [**Carga de producto y SKU**.](carga-de-productos-y-skus.md)
{% endhint %}

Dentro de la pestaña, tendremos en primer lugar la posibilidad de **filtrar los resultados**: esto es importante porque de esta forma podemos mantenernos dentro de los límites de líneas ideales para no romper el exportador. Los filtros funcionan exactamente igual que en la página de Productos.

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.21.48.png" alt=""><figcaption></figcaption></figure>

También, si queremos reducir el tiempo de exportación porque requerimos unos pocos datos, podemos elegir los campos a exportar. Menos campos significarán menos tiempo de exportación:

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.22.38.png" alt=""><figcaption></figcaption></figure>

Y por último, estará el botón de Exportación/Importación.

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-02-03 a la(s) 17.35.15.png" alt=""><figcaption></figcaption></figure>

En ambos casos, para exportar o para importar, tendremos que proporcionar nuestro correo para recibir la información del resumen de la importación o exportación a nuestro correo.

De todas formas, debajo de ello tenemos la lista de productos que estamos viendo y que se exportará. Es una fila por SKU, por lo que como podemos ver, actualmente al exportar estaríamos exportando 19086 filas:

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.23.50.png" alt=""><figcaption></figcaption></figure>

A pesar de ser un número bastante grande, podríamos exportarlo sin problemas. Pero si quisiéramos, y de repente sólo necesitáramos exportar la categoría Outlet, directamente podríamos filtrar y el número de SKUs se reduciría drásticamente:

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.26.42.png" alt=""><figcaption></figcaption></figure>

Seleccionamos en Outlet

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.27.27.png" alt=""><figcaption></figcaption></figure>

Y en vez de requerir una exportación de casi 20.000 filas, pasamos a una exportación de 10.801.

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.28.58.png" alt=""><figcaption></figcaption></figure>

En el caso de importación, tenemos la posibilidad de descargar la planilla modelo. Una vez con el archivo correcto, lo seleccionamos y le damos a importar.

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.30.04.png" alt=""><figcaption></figcaption></figure>

## Especificaciones del producto y especificaciones del sku

{% hint style="info" %}
Para referencias sobre la edición de la planilla, remitirse a [**Carga masiva**](especificaciones.md#carga-masiva) dentro de [**Especificaciones**](especificaciones.md).
{% endhint %}

Dentro de Especificaciones de Producto y Especificaciones de SKU, podremos descargar la planilla de especificaciones del departamento, categoría o subcategoría que deseemos.

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.30.49.png" alt=""><figcaption></figcaption></figure>

Por ejemplo, para descargar la planilla de New In, vamos y podemos exportar seleccionando "Exportar" al hacer clic derecho:

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.31.50.png" alt=""><figcaption></figcaption></figure>

Una vez lista la planilla, más abajo seleccionamos el archivo y lo subimos con **"**&#x49;mporta&#x72;**"**:

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.32.42.png" alt=""><figcaption></figcaption></figure>

## Importar imágenes

{% hint style="info" %}
Para referencias sobre la edición de la planilla, remitirse a [**Carga masiva** ](carga-de-imagenes.md#carga-masiva)dentro de [**Carga de imágenes.**](carga-de-imagenes.md)
{% endhint %}

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.33.28.png" alt=""><figcaption></figcaption></figure>

Principalmente en esta pestaña podremos descargar la planilla de ejemplo y cargar el archivo:

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.34.15.png" alt=""><figcaption></figcaption></figure>

## Exportar imágenes

En este módulo se podrá exportar la lista de imágenes actual de todos los productos.

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.35.20.png" alt=""><figcaption></figcaption></figure>

Si bien no hay posibilidad de discriminar por categoría, sí se puede filtrar por algunos campos para no tener una exportación tan pesada en caso de superar los 10.000 registros:

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.36.29.png" alt=""><figcaption></figcaption></figure>

Una vez filtrado de ser necesario, simplemente le damos a exportar a Excel:

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.37.13.png" alt=""><figcaption></figcaption></figure>

## Exportación de comentarios de productos

Si bien no suele utilizarse, también se podrían exportar los comentarios de productos.&#x20;

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.37.56.png" alt=""><figcaption></figcaption></figure>

\
Al igual que especificaciones, funciona haciendo click derecho en la categoría objetivo y clickeando **"**&#x45;xporta&#x72;**".**

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-19 a la(s) 11.38.37.png" alt=""><figcaption></figcaption></figure>
