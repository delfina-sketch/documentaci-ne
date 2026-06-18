# 🧩 Integración Vtex/Meli | Link Up | Picking List

A continuación se detalla el proceso de integración entre Vtex | Link Up | [Picking List](https://app.gitbook.com/o/YqXgoQkfPbRYP7oDCRpr/s/jkZeQI1wDsSfrDXTh1h8/), el cual utilizaremos para eficientizar el proceso de armado y despacho de pedidos. El cliente puede visualizar en la Picking List, todas las órdenes ingresadas, ver los detalles de cada una, obtener etiquetas de envío, pickear los SKU y despachar la orden al finalizar.

Flujo de integración<br>
------------------------

<figure><img src="../../.gitbook/assets/image (74).png" alt=""><figcaption></figcaption></figure>

1. **Según la plataforma son los estados que Link Up toma de las órdenes en cada caso:**

* **Vtex >** le informa órdenes pagadas y con estado “Listo para preparación” a la Link Up (no entran pedidos cancelados, ni pendientes de pago).
* **Meli >** le informa órdenes con estado de pago aprobado. Aquellos pedidos que tienen como depósito  “Full”  asignado, Link Up no los toma.

2. Link Up le informa a la Picking List las órdenes que recibió de Vtex y Meli
3. Picking List almacena la información de estas órdenes y se las informa a Operadores Logísticos.
4. Operadores Logísticos con esa información genera etiqueta de envío y Nº de seguimiento y se lo devuelve a la Picking List
5. Cuando se despacha la orden en Picking List, se informa a Link Up este cambio de estado junto con el Nº de seguimiento,.
6. Link Up informa a Vtex y Meli el despacho de la orden provocando el cambio de estado de la misma:

* **En Vtex >** pasa de “Lista para preparación” a “Facturado”  e impacta el Nº de seguimiento correspondiente.
* **En Meli >** pasa de “En preparación” a “Enviado”.&#x20;

## Información de pedidos a Picking List con estado "Ready for Handling (Listo para preparación)"

Debido a que el periodo de cancelación de los pedidos en Vtex de Equus es de 30min, Link Up espera que termine ese periodo para recién informar a BAS y a la PL el pedido que ingresó en Vtex con pago aprobado. De esta manera se aseguran que el mismo no será cancelado y así evitan la vuelta atrás de la facturación y preparado del pedido.

Luego del periodo de cancelación el estado del pedido pasa automáticamente a Listo para preparación (Ready for handling) estado en el cual Link Up debe informar a la Picking List y a BAS.

Para comprender bien el proceso, presentamos a continuación un caso real:

[https://equusio.myvtex.com/admin/orders/1444161048292-01](https://equusio.myvtex.com/admin/orders/1444161048292-01)

* 1er estado que adquiere la orden → Pago pendiente 20:55 (2/7)
* 2do estado → Pago aprobado 20:55 (2/7)
* 3er estado → Periodo de cancelación 20:55 (todo pasa con diferencia de segundos) (2/7)
* **4to estado → Listo para preparación 21:25 (exactamente 30 min después) (2/7) > Debería informarse en este momento a la Picking List y a BAS**
* 5to estado → Preparando envío 8:15 (3/7)  > _<mark style="color:blue;">Este cambio se produce cuando la PL despacha el pedido y Link Up informa el cambio en Vtex</mark>_
* 6to estado → Facturado 8:17 (3/7) > _<mark style="color:blue;">2min después que verifica factura pasa a Facturado cerrando el ciclo</mark>_

<figure><img src="../../.gitbook/assets/image (76).png" alt=""><figcaption></figcaption></figure>

Para saber más sobre cómo utilizar y operar con la Picking List, deberas dirigirte a nuestro manual de Picking List -> Consultalo en[Picking List](https://app.gitbook.com/o/YqXgoQkfPbRYP7oDCRpr/s/jkZeQI1wDsSfrDXTh1h8/ "mention")
