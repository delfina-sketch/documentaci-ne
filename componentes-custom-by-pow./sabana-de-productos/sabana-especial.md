# 📌 Sabana especial

## Descripción

Esta landing custom nos permite comunicar de forma eficiente los productos del sitio especialmente para nuevos lanzamientos o eventos, pudiendo administrar el encendido y apagado de distintos banners y su posición dentro de la landing.&#x20;

El template de esta landing se puede reutilizar para crear nuevas páginas seleccionándolo desde el administrador.

<figure><img src="../../.gitbook/assets/Grabación de pantalla 2026-04-21 a la(s) 11.55.29 a.gif" alt=""><figcaption></figcaption></figure>

#### Pasos para la configuración <a href="#pasos-para-la-configuracion" id="pasos-para-la-configuracion"></a>

1. Ingresar a **Storefront > Site editor.**&#x50;ara ingresar a la landing, nos dirigimos a la URL a la que le hayamos asignado el template **#sabana-especial.** Para este caso, usaremos la URL **/sabana-especial.**

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-04-21 a la(s) 12.14.50 p. m..png" alt=""><figcaption></figcaption></figure>

2. Al ingresar a la landing, vamos a buscar el bloque llamado **Layout flexible para resultados de búsquedas personalizadas** y al hacer click le indicamos a que colección aplica

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-04-21 a la(s) 12.17.54 p. m..png" alt=""><figcaption></figcaption></figure>



* Para configurar una <mark style="background-color:$primary;">**colección**</mark>, en **"Query"** se debe colar el id de colección y en **"Maps"** se colca ProductClusterIds
* Para configurar una <mark style="background-color:$primary;">**categoría**</mark>, en **"Query"** se coloca la ruta de la categoría y en **"Maps"** se colocan los niveles de categorías, en este caso son 2, ya que es categorias/pantalon

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-04-22 a la(s) 2.53.22 p. m. (1).png" alt="" width="259"><figcaption></figcaption></figure>

3. Al desplegar  **Layout flexible para resultados de búsquedas personalizadas** encontramos el bloque **Sabana Gallery.**&#x20;

En esta sección se define la estructura visual de la grilla de productos.

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-04-21 a la(s) 12.23.16 p. m..png" alt=""><figcaption></figcaption></figure>

**Configuración de patrón (layout)**

Se puede asignar un patrón que controla cómo se distribuyen las cards en la grilla.

* **Desktop:**\
  Ejemplo: `3,2,4,3,3,4`
* **Mobile:**\
  Ejemplo: `1,2,1,1,2,2`

<figure><img src="../../.gitbook/assets/equus sab.gif" alt=""><figcaption></figcaption></figure>

👉 ¿Qué hace esto?\
Este patrón define la cantidad de columnas o el tamaño relativo de cada bloque en la grilla, generando una composición visual más dinámica (tipo mosaico).

4. Para sumar los banners  ir a la sección de '**Gallery Banners'**&#x20;

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-04-21 a la(s) 12.24.10 p. m..png" alt=""><figcaption></figcaption></figure>

Dentro de **Gallery Banners**, además de cargar la imagen, se puede definir el ancho que ocupará el banner dentro de la grilla.

<figure><img src="../../.gitbook/assets/image (188).png" alt=""><figcaption></figcaption></figure>

* **Desktop:** En desktop la grilla trabaja con **4 columnas base** (valores: `1, 2, 3, 4`).
  * **4** → ocupa el **100% del ancho** (full width)
  * **2** → ocupa el **50% del ancho**
  * **1 o 3** → ocupan proporciones menores/intermedias dentro de la grilla

<figure><img src="../../.gitbook/assets/image (189).png" alt="" width="203"><figcaption></figcaption></figure>

{% hint style="info" %}
👉 Ejemplo:

* Si querés un banner full width → asignar valor **4**
* Si querés un banner mitad de grilla → asignar valor **2**
{% endhint %}

* &#x20;**Mobile:** En mobile la grilla trabaja con **2 columnas base** (valores: `1, 2`).
  * **2** → ocupa el **100% del ancho**
  * **1** → ocupa el **50% del ancho**

{% hint style="info" %}
👉 Ejemplo:

* Banner full width en mobile → valor **2**
* Banner mitad de pantalla → valor **1**
{% endhint %}

**Consideración importante**

Estos valores representan la cantidad de “cards” que ocupa el banner dentro de la grilla, por lo que siempre deben pensarse en relación a la estructura definida en el patrón de la **Sabana Gallery**.

<figure><img src="../../.gitbook/assets/Grabación de pantalla 2026-04-07 a la(s) 5.20.57 p.gif" alt=""><figcaption></figcaption></figure>

5. Una vez configurados los bloques, hacemos click en **Guardar** para que se actualicen los cambios.&#x20;
