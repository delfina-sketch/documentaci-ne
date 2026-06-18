# 📌 Búsqueda guiada

## Descripción

Este componente permite brindarle un asesoramiento más personalizado al cliente mediante una serie de preguntas configurables desde el admin de VTEX.&#x20;

{% hint style="warning" %}
Para que el desarrollo funcione correctamente, es necesario que la categoría padre que elijamos no sea la categoría  global, por ejemplo: **Categorías**

![](<../../.gitbook/assets/categorias (1).png>)
{% endhint %}

## **Pasos para la configuración**

1. Acceder al administrador de VTEX.
2. Ingresar por **Storefront** → **Site Editor**.
3. Una vez allí, podemos configurarlo desde la home y al ingresar, haremos click en **Seach Guieded - Busqueda Guiada**

<figure><img src="../../.gitbook/assets/Busqueda guiada 1.jpg" alt=""><figcaption></figcaption></figure>

4.  Al ingresar, vamos a visualizar las siguientes opciones:<br>

    <figure><img src="../../.gitbook/assets/image (79).png" alt="" width="219"><figcaption></figcaption></figure>

* **¿Desea mostrar el componente?:** Esta opción nos permite mostrar o no el componente en el sitio.&#x20;
* **Imagen banner:** Desde esta opción podemos cargar la imagen que se visualizará en el componente. **Tamaño imagen desktop y mobile:** 688 x 250 px
* **Texto principal:** Esta opción nos permite cargar la primer línea de texto del componente
* **Texto secundario:** Esta opción nos permite cargar la segunda línea de texto del componente
* **Texto del botón:** Esta opción nos permite cargar el texto que se visualizará en el botón para comenzar la búsqueda.

{% hint style="info" %}
Estas configuraciones iniciales se verán reflejadas en el componente que se visualizará en el sitio.
{% endhint %}

<figure><img src="../../.gitbook/assets/Busqueda guiada 2.jpg.png" alt=""><figcaption></figcaption></figure>



5. Si quisiéramos agregar una nueva búsqueda guiada para otra sub-categoría, debemos ingresar por la opción **Agregar.**

<figure><img src="../../.gitbook/assets/image (169).png" alt="" width="256"><figcaption></figcaption></figure>

5. En este caso, ingresaremos por la opción de **Búsqueda guiada en jeans categorías,** haciendo click en los 3 puntitos y eligiendo la opción de **Editar.**

<figure><img src="../../.gitbook/assets/Busqueda guiada 3.jpg" alt="" width="233"><figcaption></figcaption></figure>

8. Al ingresar tendremos las opciones de preguntas para este grupo:

* **Nombre identificador:** Aquí deberemos asignar un nombre al grupo de preguntas que se mostrará en esta sub-categoría que refleje de qué se trata la búsqueda.
* **Nombre de la categoría padre:** Aquí debemos cargar la categoría principal de manera que las sub-categorías puedan heredar el componente. Para este ejemplo: Categorías.
* **Nombre de la sub-categoría:**  Aquí debemos cargar la sub-categoría donde se visualizará este conjunto de preguntas. De no cargar este ítem, se tomara de referencia la categoría padre para mostrar el componente. Para este ejemplo: Jeans
* **Ingrese la primera pregunta:** Aquí debemos ingresar la primer pregunta que se cargará en este grupo de preguntas. Desde aquí sólo debemos cargar la primera pregunta. Ej: ¿Qué corte estás buscando?

<figure><img src="../../.gitbook/assets/image (170).png" alt="" width="234"><figcaption></figcaption></figure>

9. Más abajo, encontraremos otra sección que nos permite agregar las respuestas o editarlas

<figure><img src="../../.gitbook/assets/image (113).png" alt="" width="215"><figcaption></figcaption></figure>

{% hint style="warning" %}
Es **importante** saber que es posible plantear **un nivel** de preguntas y respuestas. En caso de requerir sumar más niveles para complejizar la búsqueda y resultados, se debe solicitar como **mejora por formulario**.
{% endhint %}

10. Al ingresar por alguna de ellas, veremos en primer lugar una de las respuestas a la primer pregunta con los datos del nombre del ítem, la imagen, el titulo que se visualizará en la card de la opción y el texto:

{% hint style="danger" %}
Es importante aclarar que por las medidas diseñadas del bloque con las respuestas, se visualizará en el front **hasta tres renglones de texto en front**. Si se agregan más caracteres pasando al cuarto renglón los mismos no se verán dentro de la respuesta.
{% endhint %}

<figure><img src="../../.gitbook/assets/image (114).png" alt="" width="219"><figcaption></figcaption></figure>

Esto permitirá que en el componente, se vea la respuesta de esta manera:<br>

<figure><img src="../../.gitbook/assets/image (117).png" alt="" width="563"><figcaption></figcaption></figure>

El **Link el resultado** donde se desea que te lleve esta opción se debe completar en el campo "Link directo a la categoría"

<figure><img src="../../.gitbook/assets/Busqueda guiada 6.jpg" alt="" width="214"><figcaption></figcaption></figure>

**Campos que no aplican y no serán utilizados:**

* "2. Pregunta"
* Link de la redirección
* Campos para agregar sub-preguntas

<figure><img src="../../.gitbook/assets/image (116).png" alt="" width="218"><figcaption></figcaption></figure>

