# 📌 Carrusel de productos recomendados en carrito

## **Descripción** <a href="#descripcion" id="descripcion"></a>

Este componente permite ofrecer en el carrito productos recomendados para completar la compra, pudiendo agregarlos directamente desde allí, sin necesidad de volver a la ficha.

<figure><img src="../../.gitbook/assets/image (118).png" alt="" width="375"><figcaption></figcaption></figure>

## **Pasos para la configuración** <a href="#pasos-para-la-configuracion" id="pasos-para-la-configuracion"></a>

1. Acceder al administrador de VTEX.
2. Ingresar por **Configuración de la tienda > Storefront > Checkout**

<figure><img src="../../.gitbook/assets/image (86).png" alt="" width="162"><figcaption></figcaption></figure>

3.  Al ingresar, debemos hacer click en la ruedita que se encuentra junto al nombre de la tienda<br>

    <figure><img src="../../.gitbook/assets/image (88).png" alt="" width="254"><figcaption></figcaption></figure>
4. Una vez allí, hacemos click en la pestaña **Código** y en el archivo llamado **context-components.json**

<figure><img src="../../.gitbook/assets/image (89).png" alt=""><figcaption></figcaption></figure>

5. Al ingresar, debemos situarnos en esta porción de código:

```
"carouselSuggestedProducts": {
    "isActive": true,
    "titleText": "¿Te gustaría agregar algo más a tu carrito?",
    "collectionId": "313"
  }
```

6. Allí podremos editar si el carrusel se encuentra activo o no, el título del carrusel y la colección que levanta.

## Campos

* **"isActive"**: se colocará <mark style="background-color:blue;">true</mark> en caso de que esté activo y <mark style="background-color:red;">false</mark> en caso de querer apagarlo.
* **"titleText"**: se colocará entre comillas (" ") el título del carrusel como se visualiza en el ejemplo de arriba.&#x20;
* **"collectionId"**:  se colocará entre comillas (" "), el id de la colección que queremos mostrar

7. Luego de modificar la colección, debemos hacer click en **Guardar** para que se actualicen los cambios.

<figure><img src="../../.gitbook/assets/image (90).png" alt="" width="155"><figcaption></figcaption></figure>

{% hint style="info" %}
Tener en cuenta que puede demorar unos minutos en impactar el cambio de colección en el carrito. También debemos asegurarnos que la colección asignada cuenta con productos y se encuentra activa, caso contrario el carrusel no se mostrará.&#x20;
{% endhint %}
