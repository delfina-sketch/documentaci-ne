# 🧩 Integración Vtex | Link Up | BAS | Producteca

## Descripción

A continuación se detalla la integración de la plataforma de Vtex de Equus con su ERP (BAS) y la conexión con Producteca.

### Flujo de la integración

<figure><img src="../../.gitbook/assets/image (119).png" alt="" width="563"><figcaption></figcaption></figure>

1. BAS deja el archivo de stock en el FTP (el archivo únicamente tiene el stock DISPONIBLE, es decir que descuenta el stock reservado).
2. Producteca toma este archivo y actualiza stock en Vtex y Meli

**Orden proveniente de Vtex:**

3. La orden se genera en Vtex y Link Up la toma.
4. Link Up informa esa orden a BAS haciendo que este reserve stock (esto evita que tengamos diferencias de stock cuando genera el archivo).

{% hint style="info" %}
Hay un [worker ](integracion-vtex-or-link-up-or-bas-or-producteca.md#worker-y-validador-para-volver-a-informar-ordenes-a-bas)(job) que corre cada 1 hora y revisa órdenes que no se pasan y las reenvía para evitar reinformarlas manualmente.
{% endhint %}

{% hint style="warning" %}
Los pedidos provenientes de depósito central son i[nformados a BAS CS](integracion-vtex-or-link-up-or-bas-or-producteca.md#pedidos-de-deposito-central-se-informan-a-bas-cs) y no a BAS QP a donde se informan hoy los pedidos asignados a los sellers de infinito.
{% endhint %}

5. **Actualización de stock de locales por FTP:**

Link Up toma el stock de BAS correspondiente a los depósitos de Florida, Gurruchaga, Armenia y Herrera (y los sellers que se vayan sumando a la arquitectura de franquicias).&#x20;

Se recibirá en el FTP un archivo CSV por cada local que se deba actualizar el stock en Vtex:

* Equus debe dejar el archivo en el root y luego cuando Link Up lo tome lo va a mover a la carpeta "processed"
* El CSV básicamente tendrá 3 columnas: “Código BAS”, “Código Lince o Alternativo”, “Stock”.
  * [_Ejemplo CSV actualización Full_](https://drive.google.com/file/d/1jzv151naePeaiYNueBiPax564jD-h2qs/view?usp=drive_link) _-> Nomenclatura: \[No.Deposito]\_Fecha-Hora\_Full.CS_
  * [_Ejemplo CSV actualización Novedades_](https://drive.google.com/file/d/16YYPsJERQJpOWSs3nEjtvMUjROF-w2Rv/view?usp=drive_link) _-> Nomenclatura: \[No.Deposito]\_Fecha-Hora\_Inc.CSV_

**Las actualizaciones se harán:**

* Por novedades únicamente > Cada 1hs
* Full stock > Cada 12hs (2 veces al día, a las 10AM y a las 10PM)
* Esto es por local, es decir que cada local enviará de forma independiente.
* La actualización se hará de forma paralela (no lineal). Es decir, más de un local se va a ir actualizando al mismo tiempo.
* Quizás tener 3 workers y que cada uno tome 2 depósitos.
* Como Link Up para actualizar en Vtex el Stock tiene que consultar primero por el ID de Vtex correspondiente al SKU que está actualizando:
  1. Primero consultará con el SKU Nativo de BAS (1º columna del CSV)
  2. En caso de que Vtex no encuentre el ID, recién ahí se debe pasar a consultar por el segundo SKU, alternativo Lince (2º columna del CSV)

**Jobs creados:**

Se usan los mismos 2 jobs en paralelo y en cada uno se actualizar distintos depósitos de locales. Actualiza de a 2000 SKUs a la vez (para hacerlo más agil)

* DownloadStockEquusCsvAJob
* DownloadStockEquusCsvBJob

**Se crea una tabla para guardar códigos y no tener que consultarlos siempre a Vtex**

* La misma contiene columna ID, client ID y vtex ID.
* A medida que se encuentran se guardar en la table
* Únicamente si no se encuentran ahí se consultan a Vtex

6. Link Up actualiza en Vtex el stock de los depósitos nombrados anteriormente.

&#x20;**Orden proveniente de Mercado Libre:**

7. Producteca recibe la orden de Mercado Libre.
8. Producteca informa la orden a BAS (este aviso hace que BAS reserve stock)
9. Producteca actualiza stock Vtex

## Proceso de actualización de stock por novedades - Producteca

* Todos los días a las 02:30 de la mañana el sistema informa el stock total como lo venía haciendo hasta ahora, pero por única vez en el día.
* El resto del día, informará cada 30 minutos, solo las novedades entre un momento y otro.
* El nuevo archivo que queda en el FTP de Producteca, se llama stock\_nov.csv, el mismo, es un archivo distinto al stock.csv que informa el total a la madrugada.&#x20;
* Las posiciones del nuevo archivo stock\_nov.csv son exactamente las mismas que el de stock.csv. Sin embargo, si no hay modificaciones de stock entre envío y envío sale sin datos.

## Worker y validador para volver a informar órdenes a BAS

A veces BAS devuelve el error indicado a continuación:

<details>

<summary>{"codigoEstado":200,"codigoEstadoBAS":1024,"cuerpo":"Transaction (Process ID 157) was deadlocked on lock resources with another process and has been chosen as the deadlock victim. Rerun the transaction.(dbo.QPAPI_PEDIDOSVENTA_ALTA)","pdf":null,"pdFerror":null,"informacionProximaConsulta":null} </summary>



</details>

Para solucionar esto se sumó un validador para que en estos casos espere 5 minutos y vuelva a intentar.&#x20;

También desarrolló un worker que cada una hora toma los pedidos que no pasaron a BAS y los vuelve a reinformar, para evitar tener que hacerlo manualmente.

## Información de pedidos BAS con estado "Ready for Handling (Listo para preparación)"

Debido a que el periodo de cancelación de los pedidos en Vtex de Equus es de 30min, Link Up espera que termine ese periodo para recién informar a BAS y a la PL el pedido que ingresó en Vtex con pago aprobado. De esta manera se aseguran que el mismo no será cancelado y así evitan la vuelta atrás de la facturación y preparado del pedido.

Luego del periodo de cancelación el estado del pedido pasa automáticamente a Listo para preparación (Ready for handling) estado en el cual Link Up debe informar a la Picking List y a BAS.

**Para comprender bien el proceso, presentamos a continuación un caso real:**

[https://equusio.myvtex.com/admin/orders/1444161048292-01](https://equusio.myvtex.com/admin/orders/1444161048292-01)

* 1er estado que adquiere la orden → Pago pendiente 20:55 (2/7)
* 2do estado → Pago aprobado 20:55 (2/7)
* 3er estado → Periodo de cancelación 20:55 (todo pasa con diferencia de segundos) (2/7)
* **4to estado → Listo para preparación 21:25 (exactamente 30 min después) (2/7) > Debería informarse en este momento a la Picking List y a BAS**
* 5to estado → Preparando envío 8:15 (3/7)  > _<mark style="color:blue;">Este cambio se produce cuando la PL despacha el pedido y Link Up informa el cambio en Vtex</mark>_
* 6to estado → Facturado 8:17 (3/7) > _<mark style="color:blue;">2min después que verifica factura pasa a Facturado cerrando el ciclo</mark>_

<figure><img src="../../.gitbook/assets/image (88) (2).jpg" alt=""><figcaption></figcaption></figure>

**Situación con pedidos correspondientes a Sellers:**

Los pedidos que se crean en los distintos sellers, desde el Vtex Central solo llegan a tener estado de "Pago Aprobado" y solo pasan a "Listo para preparación" desde el admin de cada seller

Para solucionar esto y respetar el periodo de cancelación en pedidos de locales:

* Cuando la orden tiene 1 parte de central y otra de un seller se linkean los tiempos del seller al de central (recordar que el de central si tiene el estado de ventana de cancelación por lo que todo funciona correctamente desde este admin)
* Cuando la orden NO tiene parte de central creamos una ventana de cancelación interna en Link Up para no informarlo antes del periodo correspondiente<br>

**Pedidos RMA (UNDO)**

Link Up también informa a BAS y a la Picking List los pedidos que ingresan de UNDO, como RMA a Vtex. Los mismos deben estar en Ready for handling para ser enviados.

## Pedidos con monto en $0 se deben informar a BAS con $1

Debido a que la AFIP no admite comprobantes en cero, si un pedido al presentar descuento, queda con valor final en $0 no pueden facturarlo desde BAS.

Es por eso que Link Up a los pedidos que cumplen esas condiciones, lo informan a BAS con $1.

El ajuste que se debe hacer en el json es el siguiente: _**El total de la cabecera y el total del medio de pago deben ser de $1.**_

Se marca en los siguientes print los campos a modificar:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdz8VswFPXvmOYhnZCZXltXKnmhlQy0IcwxjD1brm_iyDn2z9CNOIz8lpRKeuB4OwFseVgTl3QDXTqPGNLS5HOnugUxpHrr-NXcDMFsgmvGc3jqTDDrR_RQej6G7aYIxT-NACrCsut63VkF22TPJyel-HQ?key=y0W1T_C0vLhtvfEZfR8MEA)

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeqsf3qq2Qh1dkaqAheSEJIpHIGaeKt1gAD-bi0WEY0HlgeRtA37YzG-cq9rn0ijI62F2714e3m5gZL7xodl3OA_jTwrfFo9e6K8PcpkSivYLtdUgDWIm2PrU5J_uHfrkhF6ke3WymSX440WTHOebSihJ4?key=y0W1T_C0vLhtvfEZfR8MEA)

## Pedidos de Depósito Central se informan a BAS CS

Debido a la necesidad de implementar un WMS en Equus, la marca solicita un cambio en la forma de informar pedidos a BAS, cambiando el circuito de alguno de ellos.

Los pedidos de Depósito Central únicamente se informan a BAS CS y no a BAS QP como los pedidos de Infinito (franquicias)

Para ello se tuvieron en cuenta los siguientes detalle en los json enviados a BAS:

**JSON de envío de Pedidos**

* Solo se usa Clientes de Tipo B, dado que VTEX no esta trabajando por ahora con clientes tipo A en la cuenta de Equus (tema no definido por EQUUS que en tal caso se solicitará en el futuro).
* Esto es válido para pedidos de Central como de Infinito (en este ultimo caso en la línea se detalla el depósito origen tal como se hace hoy en día).

**JSON de consulta de Despachos**

* Para TODOS los pedidos se consulta por cada línea de Artículo, si corresponde o no poner número de despacho.
* Si devuelve que SI tiene despacho se consigna el mismo en el campo “DESPACHO” del pedido de FC que se envía. Esto ya se realizaba previo a la modificación.

**Sincronización de Stock Central**&#x20;

Continua igual, la modificación será del lado de Equus ya que enviarán, el mismo Archivo con la misma regularidad, pero será extraído de otra plataforma, invisible a POW (Enviado por Producteca).

**Sincronización de Stock Infinito**

La consulta de Stock se hará apuntando a BAS CS y además a los depósitos de los Sellers de infinito.

{% hint style="info" %}
Si tenes dudas sobre esta integración, contactate con el equipo de Producto de Pow.
{% endhint %}

## Integración de Stock de Locales BAS <> VTEX por FTP

Desde noviembre del 2024, se implementó una nueva forma de actualizar stock de locales en Vtex, a través de FTP (en vez de API).

{% hint style="info" %}
Debido a los inconveniente (demoras y errores de timeout) a la hora de actualizar stock de locales en Vtex, se decide empezar a hacerlo a través de un FTP.
{% endhint %}



**Se recibirá en el FTP un archivo CSV por cada local que se deba actualizar el stock en Vtex:**

* Equus debe dejar el archivo en el root y luego cuando Link Up lo tome lo va a mover a la carpeta "processed"
* El CSV básicamente tendrá 3 columnas: “Código BAS”, “Código Lince o Alternativo”, “Stock”.
  * [Ejemplo CSV actualización Full](https://drive.google.com/file/d/1jzv151naePeaiYNueBiPax564jD-h2qs/view?usp=drive_link)
  * Nomenclatura:
    * \[No.Deposito]\_Fecha-Hora\_Full.CSV
  * [Ejemplo CSV actualización Novedades](https://drive.google.com/file/d/16YYPsJERQJpOWSs3nEjtvMUjROF-w2Rv/view?usp=drive_link)
  * Nomenclatura:
    * \[No.Deposito]\_Fecha-Hora\_Inc.CSV



**Las actualizaciones se harán:**

* Por novedades únicamente > Cada 1hs
* Full stock > Cada 12hs (2 veces al día a las 10AM y a las 10PM)
* Esto es por local, es decir que cada local enviará de forma independiente.
* La actualización se hará de forma paralela (no lineal como está hoy en día). Es decir, más de un local se va a ir actualizando al mismo tiempo.

\
**Como Link Up para actualizar en Vtex el Stock tiene que consultar primero por el ID de Vtex correspondiente al SKU que está actualizando:**

1. Primero consultará con el SKU Nativo de BAS (1º columna del CSV)
2. En caso de que Vtex no encuentre el ID, se debe pasar a consultar recién ahí por el segundo SKU, alternativo Lince (2º columna del CSV)

**Crear tabla para guardar códigos y no tener que consultarlos siempre a Vtex**

* Tabla que tenga columna ID, client ID y vtex ID.
* A medida que se encuentran se guardar en la table
* Únicamente si no se encuentran ahí se consultan a Vtex

## Archivo CSV con pedidos no informados a BAS por algún error  + Motivo&#x20;

Debido a la necesidad de conocer la causa del error por la que a veces no pasan pedidos a BAS se hizo un desarrollo para:

* Armar un CSV con pedidos que no pudieron enviarse correctamente a BAS y se sube al FTP de Equus
* Indicar en el mismo > Nº de pedido + error + body
* Subir este archivo cada una hora
* Nombrar la carpeta dentro del FTP como "Pedidos no enviados"

## Nº de pedido reducido al informar órdenes a BAS

Debido a que a veces BAS nos da time out y se informan de forma **repetida** algunos pedidos se hace un ajuste en el JSON al informar pedidos a BAS (tanto para central como para locales).

* Hay un campo que es numero externo de documento sobre el que BAS tiene control de repetidos
* Se requiere incluir en este campo el numero de pedido
* Tiene limitación de 8 caracteres.

Por lo tanto, si el numero de pedido es:

* **Pedidos normales > 1537101191558-01** tendría que enviarse a BAS **19155801**

&#x20;`"Fecha": "2025-03-18",`

&#x20;       `"Comprobante": "FB",`

&#x20;       `"Prefijo": "00021",`

&#x20;       `"Numero": "0",`

&#x20;       **`"NumeroComprobanteExterno":"19155801",`**

&#x20;       `"Cliente": "56413776",`

&#x20;       `"ImputacionContable": "900000",`

&#x20;       `"vendedor": "997",`

&#x20;       `"Empresa": "2",`

&#x20;       `"MetodoPago": "D",`

&#x20;       `"CondicionVentaCompra": "001",`

\
\- **Pedidos RMA> RMA-55149** debería enviarse "**00055149**"

| <p>⚠️Este campo debe agregarse en la cabecera del JSON, dentro de:</p><p></p><p>         <strong>"NumeroComprobanteExterno":""</strong></p> |
| ------------------------------------------------------------------------------------------------------------------------------------------- |

### **Pedido RMA con formato RMA-XXX\_"V2"**

Algunos pedidos RMA ingresan a Vtex con el mismo número que un pedido ya generado pero en una segunda versión, ejemplo > [**RMA-55851\_v2**](https://equus.myvtex.com/admin/orders/RMA-55851_v2)

Al informar de esta manera el nº de pedido a BAS genera conflicto por la letra "v". Por lo tanto, desde Link Up se hace un pequeño desarrollo para que todos los pedidos que ingresen con este formato dejen de informarse con la letra y solo se informen con números luego de la sigla RMA, ejemplo > **RMA-55851\_2**
