# 🧩 Integración Link Up | Picking List | WMS Arianne

A continuación se detalla el proceso de integración entre Link Up | Picking List | WMS Arianne, el cual utilizaremos para la obtención de etiquetas desde el WMS y el posterior cambio de estado de los pedidos en Vtex.&#x20;

{% hint style="warning" %}
Esta integración sólo se realizó en la cuenta de **depósito central**, NO en Locales.
{% endhint %}

## Flujo de integración

<figure><img src="../../.gitbook/assets/image (128).png" alt=""><figcaption></figcaption></figure>

1. **Vtex le informa órdenes** con estado “Listo para preparación” a la Link Up (no entran pedidos cancelados, ni pendientes de pago).
2. **Link Up informa estos pedidos a la Picking List.**&#x20;

Al ingresar se genera automáticamente la etiqueta correspondiente al OOLL del pedido y queda disponible para su uso.

3. **El WMS consulta a la Picking List la etiqueta** de los pedidos que desea procesar:

* La Picking List disponibilizó un endpoint para que el WMS consuma dichas etiquetas.
* Las pide con el Nº de pedido correspondiente.
* La etiqueta debe disponibilizarse como archivo y no como URL.

4. **La Picking List informa a Link Up que ya se despachó el pedido** en el momento que el WMS consulta las etiquetas:

* El trigger que se usará como despacho de los pedidos en la Picking List será la búsqueda exitosa del WMS sobre la etiqueta de cada pedido.
* Picking List debe tomar esta acción como disparador para avisarle a Link Up que tal pedido se despachó.
* El pedido pasar a Historial de pedido

5. **Link Up informa a Vtex los pedidos que fueron despachados** en la Picking List:

* Cambia el estado del pedido a “Facturado” en Vtex
* Se impacta el Nº de seguimiento correspondiente

