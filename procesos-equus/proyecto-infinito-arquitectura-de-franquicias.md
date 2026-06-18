# 🧩 Proyecto Infinito - Arquitectura de Franquicias

A continuación se detalla la arquitectura de franquicias implementada en la cuenta de Equus. El fin de este proyecto es poder ofrecer una mayor cantidad de stock a través de la tienda, poniendo a disposición el stock de las sucursales (tiendas físicas) de Equus.&#x20;

Proyecto Infinito cuenta con:

* Una cuenta principal (depósito central) que es quien va a recibir todos los pedidos.&#x20;
* Una o más cuentas franquicias (tiendas físicas) que pondrán a disposición su stock, y a quienes también se les asingará pedidos para abastecer.

### ¿Cómo encender o apagar una franquicia?

Para encender o apagar una franquicia, debemos ingresar a la cuenta principal de Equus y dirigirnos a Marketplace > Gestión o ingresar por este link: [https://equusio.myvtex.com/admin/sellers](https://equusio.myvtex.com/admin/sellers).&#x20;

Una vez allí, tendremos un resumen de todos los sellers creados y cual es su estado actual.&#x20;

<figure><img src="../.gitbook/assets/image (77).png" alt="" width="563"><figcaption></figcaption></figure>

Haciendo click en el estado podremos elegir Activarlo o Pausarlo según corresponda.&#x20;

Actualmente  (may-25)  se encuentra configurada la

* Cuenta principal [Equus IO](https://equusio.myvtex.com/admin)&#x20;
*   y  franquicias:&#x20;

    * [Florida](https://equusflorida.myvtex.com/admin/)
    * [Gurruchaga](https://equusgurruchaga.myvtex.com/admin)
    * [Armenia](https://equusarmenia.myvtex.com/admin/)
    * [Herrera](https://equusherrera.myvtex.com/admin)&#x20;
    * [Lacroze](https://equuslacroze.myvtex.com/admin/orders).&#x20;
    * [Nine](https://equusnine.myvtex.com/admin)
    * [Quilmes](https://equusquilmes.myvtex.com/admin)
    * [San Justo](https://equussanjusto.myvtex.com/admin)



_Las mismas conforman el stock unificado de Equus Online._&#x20;

De la cuenta principal, las franquicias **heredan el catálogo** (por lo que si se crea un nuevo producto, solo debe crearse en el sitio principal), los precios y métodos de pago.&#x20;

Al agregar una nueva franquicia, se deben integrar y configurar los operadores logísticos que vayan a utilizarse en dicha franquicia como así también, las promociones, puntos de retiro, estrategias de envío, muelles, almacenes, etc.&#x20;

Todos los pedidos ingresarán a la cuenta principal y, en caso de que el pedido se divida, también ingresará el pedido a la franquicia correspondiente (sólo la parte del pedido que se haya dividido).&#x20;

### ¿Cómo podemos identificar si se dividió un pedido?

Tenemos varias formas para poder identificar si un pedido se ha dividido:

* En primer lugar, desde el administrador de VTEX de la cuenta principal, vamos a poder identificarlo al ingresar a **Pedidos >Todos los pedidos**, ya que el número de pedido no va a variar, pero tendrá su terminación en **02, 03**, etc dependiendo en cuántos pedidos se haya dividido.&#x20;

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXegIVzId4GcfV20oQgcyb7iaC-IDKp1GamdJl-URbjzipo0yBFN00KXTwWlpZ2V_7RP0XUgV5nWFeRap2OeuzsZGi1iYgnrZHMXbR3TZHWrughkPBBibAzFoyEpoCFeccUVQ4W6aeZLra7OefvwdmHEuITb?key=Erf19rXFF-YPTlKsgm-Mlw" alt=""><figcaption></figcaption></figure>

*   Otra forma de identificar estos pedidos es utilizando los filtros de búsqueda y **filtrando por el seller**.&#x20;

    <br>

    <figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXcHo14eOXxQW-ByW_19OIORZqW-FUXmswHzxSzgJkuarTkozbqLW2m0wkXpXxq7LvhDJROtnF1uL8zoV_2Oi6YX9YgGcOsIHAb5srLpwrWUeZfW92kM8Ad63TYnG_mVWYpd4NAItIVx7ynhLNdrucY2nZ5-?key=Erf19rXFF-YPTlKsgm-Mlw" alt="" width="375"><figcaption></figcaption></figure>


*   También al ingresar a la orden, podremos corroborar si la misma será enviada por el depósito central o por alguna de las franquicias.

    <br>

    <figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXekr_-F0M1FQL7dfYLv0_C-kXms7vLsYjXA0iUwls8A3VNckrBiwUpujlZ5O0XGme0WGdMVOuExn9hUXqHxo7lCOeAeMI2NxiDg76ihifvsdnme5whFqXrWAs7Qx4fIL5JM1Xpn7QYPpeBUaTQ6dxTBIz0?key=Erf19rXFF-YPTlKsgm-Mlw" alt=""><figcaption></figcaption></figure>

### Cuentas de Picking List para los Sellers

Cada seller tiene una cuenta propia de Picking List donde visualiza y gestiona los pedidos que le fueron asignados.&#x20;

En la siguiente [sección](integraciones/integracion-vtex-meli-or-link-up-or-picking-list.md) podrán encontrar los datos de accesos y detalles del flujo de integración&#x20;

