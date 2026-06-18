# 📌 Barra de envío gratis en carrito desplegable

## Descripción

Le permite al usuario visualizar cuánto dinero le falta para obtener el envío gratis, desde el carrito desplegable.

<figure><img src="../../.gitbook/assets/image (72).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
El componente cuenta con una barra que se va completando a medida que se acerca al valor del mínimo de compra para obtener envío gratis. La misma es opcional, pero debe comentarla o no el desarrollador, no lo puede administrar el cliente.&#x20;

Se puede modificar el monto mínimo para el envío gratis desde el componente.
{% endhint %}

## **Pasos para la configuración**

1. Acceder al administrador de VTEX.
2.  Ingresar por **Configuración de la tienda > Storefront > Checkout**\
    <br>

    <figure><img src="../../.gitbook/assets/image (73).png" alt="" width="122"><figcaption></figcaption></figure>
3.  Al ingresar, debemos hacer click en la ruedita ubicada al lado del nombre de la tienda.

    <figure><img src="../../.gitbook/assets/image (110).png" alt="" width="254"><figcaption></figcaption></figure>

    Una vez allí, hacemos click en la pestaña Código y en el archivo llamado context-components.json

    <figure><img src="../../.gitbook/assets/image (111).png" alt=""><figcaption></figcaption></figure>

    5. Aquí debemos configurar el monto correspondiente a ""minValueForFreeShipping". El mismo debe coincidir con el seteado dentro de [Barra de beneficios en el carrito](barra-de-beneficios-en-el-carrito.md)

    ```json
    {
      "freeShippingContext":{
        "props":{
          "minValueForFreeShipping": 120000
        }
    ```
