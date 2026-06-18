# 📌 Menú 100% autoadministrable

## Descripción

Este componente permite agregar, editar y eliminar categorías y subcategorías del menú. Así como armar grupos de subcategorías.

{% hint style="info" %}
Las configuraciones que no se vean en el administrador de VTEX pueden darse por dos motivos:

1. Que falten los estilos por CSS para que eso se pueda ver (en este caso tienen que pedir que lo maqueten)
2. Que no aplique al menú horizontal de Equus esa opción.
{% endhint %}

## **Pasos para la configuración**

1. Acceder al administrador de VTEX.
2. Ingresar por **Storefront** → **Site Editor**.
3. Una vez allí, debemos hacer click en **Componente Menú - Bloques Header.**

<figure><img src="../../.gitbook/assets/image (47).png" alt=""><figcaption></figcaption></figure>

4. Al ingresar, hay dos opciones de prendido y apagado:

* "is Show?" -> Permite ocultar o mostrar las categorías del menú según se prenda o apague&#x20;
* "Mostrar el Sub Menu?" -> No aplica al menú horizontal de Equus

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FQxY9LxT5ASDqvNZFdPmU%2Fuploads%2F3DvejBcCbVqxOBzhgvm1%2Fimage.png?alt=media&#x26;token=e1774e5c-44e0-4dc4-a1f2-9b299dea887a" alt="" width="188"><figcaption></figcaption></figure>

5. Debajo podemos empezar a editar entre las distintas opciones:

* **Color del título de la categoría:** Nos permite modificar el color de todos los títulos del menú. Aplica para todos un mismo color. Se puede elegir entre RGB y código hexadecimal.

<figure><img src="../../.gitbook/assets/image (48).png" alt=""><figcaption></figcaption></figure>



{% hint style="warning" %}
**IMPORTANTE:** Por default cada vez que se crea una categoría (de cualquier nivel) debería hacerse en color negro. Sin embargo, muchas veces no lo toma correctamente y se crea en azul. Por lo tanto, siempre, volver a marcar el color que se desee, por más que figure seleccionado el negro al crearlas.
{% endhint %}

* **Fondo de la categoría:** Nos permite modificar el color del fondo de todos los títulos del menú. Aplica para todos un mismo color.

<figure><img src="../../.gitbook/assets/image (49).png" alt=""><figcaption></figcaption></figure>

* **Fondo de la sub/categoría:** No aplica para el menú horizontal de Equus.
* **Desea cambiar el color del Hover?:** No aplica para el menú horizontal de Equus.

<figure><img src="../../.gitbook/assets/image (50).png" alt="" width="169"><figcaption></figcaption></figure>

* **Tamaño de la fuente de las categorías:** Nos permite modificar el tamaño de la fuente. Aplica para todos un mismo tamaño. Los tamaños se deben fijar en píxeles. Ej:14

<figure><img src="../../.gitbook/assets/image (155).png" alt=""><figcaption></figcaption></figure>



* **Grosor de la fuente de las categorías:** Permite modificar el grosor de los títulos del menú. Aplica para todos los textos un mismo grosor.

<figure><img src="../../.gitbook/assets/image (52).png" alt=""><figcaption></figcaption></figure>

6\. Luego, comenzamos con la sección para administrar las **“Categoría del Primer nivel.”** en la cual van a poder agregar, editar y eliminar categorías principales. Permite además agregar una imagen identificatoria de cada opción del menú.

**Agregar:** Permite agregar una nueva categoría en el menú

<figure><img src="../../.gitbook/assets/image (53).png" alt="" width="192"><figcaption></figcaption></figure>

Para **editar** o **eliminar** una categoría, se debe hacer click en los 3 puntitos ubicados a la derecha de dicha categoría y optar por una de las dos opciones.&#x20;

<figure><img src="../../.gitbook/assets/image (54).png" alt=""><figcaption></figcaption></figure>

7\. Para **modificar la posición de una categoría**, se debe hacer click en los 6 puntitos que se encuentran a la izquierda de cada una y arrastrarla a la posición deseada (el cambio se verá inmediatamente en el orden de las categorías en el menú).

<figure><img src="../../.gitbook/assets/image (55).png" alt=""><figcaption></figcaption></figure>

8. Al hacer click en alguna de las categorías podemos **editar**:

* Nombre categoría principal
* Link de esta categoría

<figure><img src="../../.gitbook/assets/image (58).png" alt="" width="223"><figcaption></figcaption></figure>

* Una sección que permite configurar que ese link abra en una pestaña externa del navegador.
* También un campo que permite agregar el link en caso que haya una opción de VER TODOS.

<figure><img src="../../.gitbook/assets/image (59).png" alt="" width="217"><figcaption></figcaption></figure>

* Una opción que permite subir una imagen para que la misma se muestre como ícono de la categoría.

<figure><img src="../../.gitbook/assets/image (60).png" alt=""><figcaption></figcaption></figure>

En caso de querer modificar el color de esta categoría (y que no aplique al resto) se podrá realizar desde estas opciones:

* **Color del título de la categoría:** Modifica el color del título de la categoría. (Aplica solo a este elemento)

{% hint style="success" %}
El subrayado que figurará al hacer hover sobre las distintas categorías tendrá el mismo color que el color de la fuente elegido.
{% endhint %}

<figure><img src="../../.gitbook/assets/image (156).png" alt=""><figcaption></figcaption></figure>

* Para dejar la categoría sin fondo es requerido tildar la opción:

<figure><img src="../../.gitbook/assets/image (61).png" alt=""><figcaption></figcaption></figure>

* **Fondo de la categoría:** Modifica el color de fondo de la categoría (Aplica solo a este elemento) y es posible administrar el formato del mismo. Se puede definir:
  * Relleno superior que tendrá entre el título y el fondo de la categoría (px)
  * Relleno a la derecha que tendrá entre el título y el fondo de la categoría (px)
  * Relleno inferior que tendrá entre el titítulo y el fondo de la categoría (px)
  * Relleno a la izquierda que tendrá entre el título y el fondo de la categoría (px)
  * Curvatura del borde en px (solo aplica si tiene un color de fondo)

<figure><img src="../../.gitbook/assets/image (62).png" alt=""><figcaption></figcaption></figure>

* Para aplicar cambios al posicionar el mouse sobre el menú, es requerido tildar la opción:

<figure><img src="../../.gitbook/assets/image (63).png" alt=""><figcaption></figcaption></figure>

* **Color del fondo al hacer hover:** Modifica el color del fondo al posicionar el mouse en la categoría (Aplica solo a este elemento)
* **Color del texto hover:** Modifica el color del texto al posicionar el mouse en la categoría  (Aplica solo a este elemento)

<figure><img src="../../.gitbook/assets/image (64).png" alt=""><figcaption></figcaption></figure>

* **Mostrar imágenes en subcategorías:** Es posible agregar imágenes dentro del menú, al desplegar cada categoría. Para ello se deben cargar las mismas y activar el botón de prendido y apagado para que se visualicen:

<figure><img src="../../.gitbook/assets/image (65).png" alt=""><figcaption></figcaption></figure>

**Para agregar las imágenes se deben seguir los siguiente pasos:**

1. Seleccionar el botón "Agregar"

<figure><img src="../../.gitbook/assets/image (66).png" alt="" width="156"><figcaption></figcaption></figure>

2. Se abre un nuevo bloque para completar los siguientes datos:
   * Cargar la imagen deseada
   * Título de la imagen
   * Link de redirección de la imagen/título

<figure><img src="../../.gitbook/assets/image (67).png" alt="" width="188"><figcaption></figcaption></figure>

**Subcategorías**

* Las subcategorías se encuentran dentro de la categoría, al final del bloque:

<figure><img src="../../.gitbook/assets/image (68).png" alt=""><figcaption></figcaption></figure>

* Al ingresar por una **Sub-Categoría**, se podrá editar el tamaño de la fuente, grosor, nombre y el link. En caso de no hacer esto último, **no redirigirá a ninguna subcategoría**.

{% hint style="success" %}
Es posible armar **GRUPOS** **dentro de las categorías**, para cargar dentro de estos las subcategorías deseadas en disposición de columnas, con un "ver todo" al final.
{% endhint %}

{% hint style="danger" %}
**IMPORTANTE:** Por grupo no se debe cargar más de 9 subcategorías, ya que se superaría el máximo que soporta el componete y se romperá. Es decir que se debe respetar la siguiente disposición:&#x20;

* Título de grupo > Ej: "Partes de arriba"
* Categorías de subcategorías > Hasta 9 como máximo
* Botón "Ver todo"
{% endhint %}

**Veamos dentro de "Categorías" como ejemplo:**

Se deben configurar dos grupos: "Partes de arriba" y "Partes de abajo", y luego algunas subcategorías sin grupo asociado.

<figure><img src="../../.gitbook/assets/image (158).png" alt=""><figcaption></figcaption></figure>

Dentro de "Categorías" se crea una **subcategoría** que se llamará **"Partes de Arriba" > La misma será el primer grupo a configurar**

<figure><img src="../../.gitbook/assets/Grabación de pantalla - Mar 12, 2025-VEED (1).gif" alt=""><figcaption></figcaption></figure>

Dentro del **grupo "Partes de Arriba"** se encontrarán los siguientes campos:

* **Botón de encendido o apagado** > "Se crearán los grupos activando esta opción". Al prenderlo la categoría creada de segundo nivel (subcategorías), pasará a ser un grupo sobre la cuál se podrán cargar categorías de tercer nivel (categorías de subcategorías)

<figure><img src="../../.gitbook/assets/image (159).png" alt=""><figcaption></figcaption></figure>

* **Ajuste de la fuente** para "Ver todos" y para el título del grupo. Se debe configurar:
  * Color del título del grupo
  * Color para "Ver todo"
  * Tamaño de la fuente para "Ver todo" en píxeles
  * Grosor de la fuente para "Ver todo"
  * Tamaño de la fuente para el título del grupo ("Tamaño de la fuente de cada item") en píxeles
  * Grosor de la fuente para el título del grupo ("Grosor de la fuente de las categorías")

<figure><img src="../../.gitbook/assets/image (160).png" alt="" width="190"><figcaption></figcaption></figure>



{% hint style="warning" %}
**IMPORTANTE:** Por default cada vez que se crea una categoría (de cualquier nivel) debería hacerse en color negro. Sin embargo, muchas veces no lo toma correctamente y se crea en azul. Por lo tanto, siempre, volver a marcar el color que se desee, por más que figure seleccionado el negro al crearlas.
{% endhint %}

* **Nombre del grupo y link al que redirige**

<figure><img src="../../.gitbook/assets/image (161).png" alt="" width="182"><figcaption></figcaption></figure>

* **Imagen:** se puede cargar una imagen, pero la misma no se mostrará si la subcategoría está prendida como grupo. ´Únicamente se visualizará si la subcategoría tiene apagado el botón de grupo

<figure><img src="../../.gitbook/assets/image (162).png" alt="" width="179"><figcaption></figcaption></figure>



**Categorías de subcategorías**

Para cargar categorías de tercer nivel, es decir, las subcategorías dentro del grupo creado anteriormente, se deben crear "Categorías de la Sub-Categoría" que se encontrarán al final del bloque dentro del grupo creado.&#x20;

<figure><img src="../../.gitbook/assets/image (70).png" alt="" width="193"><figcaption></figcaption></figure>

Por ejemplo: dentro de "Partes de arriba" se ven todas las categorías de subcategorías creadas como "Remeras", "Buzos", "Camperas", etc.<br>

<figure><img src="../../.gitbook/assets/Grabación de pantalla - Mar 12, 2025-VEED (2).gif" alt=""><figcaption></figcaption></figure>

Al crear un categoría de tercer nivel se deben configurar los siguietes puntos:

* **ID del grupo:** Se debe colocar el nombre del grupo (subcategoría) creado. Ej: "Partes de arriba"
* **Link que va a tener el grupo:** No es necesario completarlo, ya que lo está tomando de otro lado. Puede ir vacío.
* **Nombre de la categoría dentro de la Sub-categoría:** Categorías de tercer nivel que van a estar dentro de "Partes de arriba" por ejemplo, "Remeras".
* **Link de la categoría:** Link a donde debe redirigir

<figure><img src="../../.gitbook/assets/image (163).png" alt="" width="176"><figcaption></figcaption></figure>

* **Cucardas en formato texto:** Es posible configurar una cucarda como texto al lado de las distintas subcategorías. Para ello se deben completar todos estos campos:
  * **Botón "Activar esta opción para que se muestre cucarda en el item"** > Debe permanecer prendido.
  * **Texto que se mostrará en la cucarda >** Escribir la leyenda correspondiente
  * **Color de fondo de la cucarda**&#x20;
  * **Color de texto en la cucarda**
  * **Radio del borde en % >** Colocar un % para definir la curvatura del fondo
  * **Espaciado superior e inferior interno de la cucarda**
  * **Espaciado izq y der interno de la cucarda**
  * **Tamaño de la fuente de la cucarda**
  * **Grosor de la fuente de la cucarda** > Puede definirse entre regular
  * **Espacio entre subcategoría y la cucarda (img o texto) >** Se coloca en píxeles el espacio que tendrá el nombre de la subcategoría y la cucarda (ya sea imagen o texto configurado).

<figure><img src="../../.gitbook/assets/image (45).png" alt=""><figcaption></figcaption></figure>



* **Destaque:** Al prender el botón "Desea destacar esta categoría?" es posible asignar un color de fondo y un color de fuente

<figure><img src="../../.gitbook/assets/image (164).png" alt=""><figcaption></figcaption></figure>

* **Tamaño de la fuente de cada ítem:** permite definir en píxeles el tamaño que tendrá la categoría de la subcategoría.
* **Grosor de la fuente**
* **Color de texto**
* **Agregar subrayado al item:** al encender el botón, aparecerá la categoría creada con subrayado&#x20;

<figure><img src="../../.gitbook/assets/image (165).png" alt="" width="165"><figcaption></figcaption></figure>

{% hint style="warning" %}
**IMPORTANTE:** Por default cada vez que se crea una categoría (de cualquier nivel) debería hacerse en color negro. Sin embargo, muchas veces no lo toma correctamente y se crea en azul. Por lo tanto, siempre, volver a marcar el color que se desee, por más que figure seleccionado el negro al crearlas.
{% endhint %}

* **"Suba el ícono a mostrar":** es posible subir imágenes que funcionen como cucardas informativas sobre las subcategorías:

<figure><img src="../../.gitbook/assets/image (44).png" alt="" width="224"><figcaption></figcaption></figure>

**Subcategorías sin creación de grupo**

Para crear subcategorías simples, se debe dejar apagado el primer botón que figura:

<figure><img src="../../.gitbook/assets/image (166).png" alt="" width="158"><figcaption></figcaption></figure>

Luego se deben configurar los siguientes campos:

* **Color para el título del grupo:** color que tendrá la subcategoría
* **Color para "Ver todo":** no aplica, ya que al no haber grupo no estará visible el botón de ver todo.
* **Tamaño de la fuente del "Ver todo":** no aplica, ya que al no haber grupo no estará visible el botón de ver todo.
* **Grosor de la fuente para "Ver todo":** no aplica, ya que al no haber grupo no estará visible el botón de ver todo.
* **Tamaño de la fuente de cada item:** tamaño en píxeles de la subcategoría creada
* **Grosor de la fuente:** grosor de la subcategoría creada

<figure><img src="../../.gitbook/assets/image (167).png" alt="" width="175"><figcaption></figcaption></figure>

* **Nombre de la subcategoría**
* **Link de la subcategoría**
* **Subir imagen:** se puede cargar una imagen como cucarda&#x20;

<figure><img src="../../.gitbook/assets/image (168).png" alt="" width="174"><figcaption></figcaption></figure>



{% hint style="warning" %}
Si se crean **categorías de la subcategoría,** y el botón para activar el grupo está **apagado**, las mismas no se mostrarán en el menú
{% endhint %}

9\. Al finalizar las configuraciones, es importante hacer click en **Aplicar (en categorías y subcategorías)** y **Guardar (en el Componente Menú - Bloques Header)**, de manera que los cambios queden guardados.
