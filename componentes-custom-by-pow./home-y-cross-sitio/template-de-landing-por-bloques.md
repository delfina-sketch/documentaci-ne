# 📌 Template de landing por bloques

## Descripción

Este desarrollo permite crear diferentes landings partiendo de un mismo template que cuenta con los siguientes bloques:&#x20;

1. Top Banner
2. Slider de promociones
3. Infocards - Banners
4. Slider de categorías
5. Módulos editorial (texto + imagen)
6. Bloque de texto
7. Carruseles de productos
8. Newsletter + contador

La ventaja de este template, es que podrán agregarse la cantidad necesaria de estos bloques y reordenarlos según conveniencia.&#x20;

## Pasos para la configuración

{% hint style="warning" %}
En esta sección se explicará cómo crear una nueva landing a partir del template desde cero.
{% endhint %}

1. Ingresamos por **Storefront -> Páginas** y hacemos click en **Crear Nueva.**

<figure><img src="../../.gitbook/assets/image (32).png" alt=""><figcaption></figcaption></figure>

2. Al ingresar debemos colocar el nombre del template, lo que autocompletará la URL de la landing. Podemos dejar el nombre que genera VTEX y modificarlo en el campo URL.

<figure><img src="../../.gitbook/assets/image (33).png" alt="" width="563"><figcaption></figcaption></figure>

3.  Scrolleamos hasta el campo template y seleccionamos el que se llama **equusio.lyr-moda@9.x:store.custom.landings#landing-custom** y le damos click a **Guardar.**<br>



    <figure><img src="../../.gitbook/assets/image (35).png" alt=""><figcaption></figcaption></figure>
4. Una vez creada la página, nos dirigimos a **Storefront -> Site Editor** e ingresamos en el buscador la URL que creamos. Para este ejemplo, voy a ingresar a **/landing-custom** que se creó para hacer el desarrollo

<figure><img src="../../.gitbook/assets/image (36).png" alt=""><figcaption></figcaption></figure>

5. Dentro de **"Landing Custom"** los bloques que ya se encuentran creados y se pueden usar en la landing son:

* Slider de imágenes (Top Banner) o "carrusel de imagenes"
* Slider 2 (banner con título, texto y CTA) o "carrusel de imagenes 2 "
* Slider 3 (video con autoplay + título, texto y CTA) o "carrusel de imagenes 3"
* Facilitadores
* Grid de categorías (infocards)
* Slider de categorías (carrusel de categorías)
* Contenido informativo (módulo editorial texto + imagen e imagen + texto) o "Display de contenido"
* Contenido informativo 2 (grilla de imagenes y texto)  o "Display de contenido 2"
* Bloque de texto (título texto y CTA)
* Banner + productos
* Tabs de productos (carrusel con pestañas)
* Newsletter + contador

<figure><img src="../../.gitbook/assets/image (30).png" alt=""><figcaption></figcaption></figure>

6. Al abrir e ingresar a cada uno de estos bloques, podremos editar los textos, imágenes, colecciones como en el resto del sitio.

(adjunto video con ejemplo de uso donde se verán distintas funcionalidades)

{% file src="../../.gitbook/assets/Grabación de pantalla - Jul 1, 2025-VEED.mp4" %}

7. Si hacemos click en **Landing Custom,** podremos reordenar los bloques, haciendo click en los 6 puntitos que se encuentran a la izquierda y arrastrando el bloque hasta la posición deseada.

{% hint style="warning" %}
En el ejemplo verán los nombres de los bloques como "bloque 1, 2, 3" , sin embargo, pueden colocar el nombre que cada uno desee según lo mostrado en la landing.
{% endhint %}

<figure><img src="../../.gitbook/assets/image (31).png" alt=""><figcaption></figcaption></figure>

8. También podremos eliminar bloques, haciendo click en los 3 puntitos ubicados a la derecha y haciendo click en **Eliminar**.

<figure><img src="../../.gitbook/assets/image (172).png" alt=""><figcaption></figcaption></figure>

9. Si queremos editar alguno de estos bloques ya creados, debemos hacer click en **Editar** (esta acción es únicamente para editar el nombre del bloque o el bloque asignado).

<figure><img src="../../.gitbook/assets/image (173).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (174).png" alt="" width="266"><figcaption></figcaption></figure>

10. Por último, para poder agregar nuevos bloques debemos hacer click en **Agregar,** asignarle un nombre y elegir entre los tipos de bloques disponibles.

<figure><img src="../../.gitbook/assets/image (175).png" alt="" width="563"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (176).png" alt="" width="244"><figcaption></figcaption></figure>

11. Una vez creado el nuevo bloque, podemos editarlo como se detalla en el punto 6.
12. Cuando ya tenemos toda la información completa de la landing, hacemos click en **Guardar** para que se apliquen en el sitio en producción.

## Aclaraciones importantes:

* **Slider 3 (video con autoplay + título, texto y CTA) o "carrusel de imagenes 3" -->** Para modalidad mobile, es conveniente corroborar cómo se visualiza el video subido. De ser necesario adaptar el formato para que se vea correctamente y no disminuya su tamaño.
* **Facilitadores y Bloque de texto -->** Es posible modificar el color de fondo de los primeros y color de fuente de texto del segundo.
* **Slider 2 (banner con título, texto y CTA) o "carrusel de imagenes 2 " -->** Tendrá dentro de su confirguración la siguiente clase de bloque: **"**&#x63;arousel-image-landing, <mark style="background-color:blue;">**full-width**</mark>, overlay". Es importante no cambiar la clase ya que al tener un layout diferente a los otros banner este debe decir "full-with"
* **Bloque de Contador de eventos + Newsletter -->**  Es posible encencer o apagar alguno de los componentes de ese bloque. Es decir si quiero dejar solo el contador sin disponibilizar el newsletter o viceversa, es posible hacerlo desde acá.&#x20;

{% hint style="info" %}
Si se apaga el newsletter, el **título del formulario** debe dejarse vacío para evitar confusiones
{% endhint %}

Además desplegando cada bloque podrán configurar detalles de cada uno de ellos

<figure><img src="../../.gitbook/assets/image (177).png" alt=""><figcaption></figcaption></figure>

{% hint style="success" %}
Se tuvo que armar un nuevo trigger en Master Data para quienes se suscriban en este newsletter de la landing, diferente al existente para el Footer.

Tiene el siguiente nombre > **Form newsleter-especial From Application 02**

Ingresando al siguiente link podrán ver quienes se suscriben al mismo > [https://equusio.vtexcrm.com.br/#RHluYW1pY0Zvcm0jSW5kZXgjZm9ybUlkPTE1NWQ1MTVhLTlkYzUtNDFkZi1iM2RlLTBkMzgxNTkzMjAyMCZjdXJyPTE0NTMyNyMjI0R5bmFtaWNGb3JtX0luZGV4X0xvYWRfU3VjZXNzI0FqYXhSZXF1ZXN0RXJyb3IjY29udGVudA==](https://equusio.vtexcrm.com.br/#RHluYW1pY0Zvcm0jSW5kZXgjZm9ybUlkPTE1NWQ1MTVhLTlkYzUtNDFkZi1iM2RlLTBkMzgxNTkzMjAyMCZjdXJyPTE0NTMyNyMjI0R5bmFtaWNGb3JtX0luZGV4X0xvYWRfU3VjZXNzI0FqYXhSZXF1ZXN0RXJyb3IjY29udGVudA==)
{% endhint %}

