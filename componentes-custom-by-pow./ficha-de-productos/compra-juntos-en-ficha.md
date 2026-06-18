# 📌 Comprá Juntos en ficha

## Descripción

Este desarrollo permite en la ficha de producto, debajo de las imágenes del mismo, contar con un bloque donde se sugieren productos adicionales, para comprar junto al que se está visualizando.&#x20;

De esta forma se incentiva al usuario a llevar un producto extra al que se observa en ficha, obteniendo un descuento.

<figure><img src="../../.gitbook/assets/image (81).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Al hacer hover en el producto sugerido, se despliega el selector de talles. Por default vendrá un talle seleccionado, y según el tipo de catalogación de la marca podrá elegir otras variantes de colores también, antes de agregar al carrito.
{% endhint %}

## Pasos para la configuración

1. Acceder al administrador de VTEX.
2. Ingresar por **Storefront** → **Site Editor**.
3. Al ingresar, debemos localizar el bloque llamado **Buy Together**, o al dirigirnos a una ficha de producto seleccionar con el puntero el título del componente "Llevalos juntos"

<figure><img src="../../.gitbook/assets/image (82).png" alt=""><figcaption></figcaption></figure>

4. Al ingresar es posible prender o apagar el componente desde el switch, y también modificar la leyenda que figurará como título sobre el componente.

<figure><img src="../../.gitbook/assets/image (83).png" alt=""><figcaption></figcaption></figure>

5. También en mobile, es posible prender o apagar el selector.

<figure><img src="../../.gitbook/assets/image (84).png" alt=""><figcaption></figcaption></figure>

## ¿De dónde tomará el componente, el producto para mostrar como sugerencia?

Se deberá crear una especificación a nivel producto llamada "Buy together" para cargar el SKU que se desea que figure como sugerencia.

{% hint style="info" %}
Dentro de la especificación se debe colocar el ID del SKU. El componente solo toma un ID, por lo que no se debería cargar más de uno.
{% endhint %}

<figure><img src="../../.gitbook/assets/image (85).png" alt=""><figcaption></figcaption></figure>

## Promoción para visualizar el descuento

Además de cargar los productos que figurarán como sugerencia, se debe crear un promoción de tipo "Comprar Juntos" en Vtex. [Link Documentación](https://help.vtex.com/en/tutorial/buy-together--tutorials_323)
