# 🧩 Nueva integración de órdenes con BAS

### Descripción

Con el objetivo de implementar la lógica de **Omnitex** para la **asignación inteligente de depósitos** dentro del proyecto _Infinito_ (estrategia de omnicanalidad), primero fue necesario realizar ajustes en la integración existente entre **VTEX/Linkup** y **BAS** (ERP utilizado por Equus).

Uno de los principales requerimientos fue **modificar la forma en que se informan los pedidos** hacia BAS, ya sean de depósito central como de locales.

### **Nuevo esquema de envío de pedidos (Informe de “Factura”)**

#### **Objetivo:**

Asegurar que **los pedidos se informe una única vez** a BAS (es decir de forma unificada ya sea pedido dividido en más de un depósito o no).

#### **Lógica aplicada:**

**✔ Pedidos asignados únicamente al depósito Central**

* Se informan exactamente igual que antes, sin cambios.

**✔ Pedidos con participación de locales (pedido omnicanal)**

* La orden se informa **como una única orden** (como si fuese una orden de central)
* Dentro del array de **items**, cada SKU debe indicar **desde qué depósito se despacha**:

| Situación                                    | Código a informar |
| -------------------------------------------- | ----------------- |
| Sale de depósito Central                     | `100`             |
| Sale de cualquier local (no importa de cuál) | `102(siempre)`    |

#### **Ejemplo de ítem dentro del JSON enviado a BAS:**

```json
"Items": [{
    "CodigoItem": "08000065.013XXL",
    "CantidadPrimeraUnidad": "1",
    "NumeroUnidadMedida": "1",
    "PrecioUnitario": "83495.00",
    "ImporteGravado": "69004.13",
    "ImporteIva": "14490.87",
    "ImporteTotal": "83495.00",
    "PendienteRemitirFacturar": "N",
    "Deposito": "100",
    "TipoEntrega": "E",
    "CentroApropiacionA": "005",
    "TasaIva": "21"
}]
```

#### **Endpoint utilizado (sin cambios):**

```
POST /api/v2/ComprobantesVenta
```

Sobre la misma WebApi de BAS CS que se utiliza hoy.

### **Reporte de salida de mercadería desde sucursales (Remito de Egreso)**

Para los pedidos omnicanales en los que un local participa del despacho, ahora es necesario **informar a BAS cuando el local realiza la salida de mercadería**, mediante un **remito de egreso**.

#### **Nuevo endpoint por sucursal**

Cada sucursal posee su propio endpoint (cambia el número de puerto).\
Ejemplo:

```
http://equuscentralbk.ddns.net:37069/index.html
```

#### **Flujo para emitir remito:**

1.  **Solicitar token**

    ```
    POST /auth/token
    ```
2.  **Enviar remito de egreso**

    ```
    POST /api/REMITOEGRESO
    ```

#### **Ejemplo de JSON de remito de egreso:**

```json
{
  "header": {
    "codsuc": "69",
    "codemp": "4",
    "etiqueta": "REMITOS DE EGRESO",
    "fecha": "10/09/2025"
  },
  "remitoEgreso": {
    "fecha": "10/09/2025",
    "prefijo": "00069",
    "destino": "S",
    "codigoCuentaCorriente": "",
    "concepto": "ECO",
    "observacionComprobante": "",
    "items": [
      {
        "codigoItem": "14000205.01100L",
        "cantidadPrimeraUnidad": 1,
        "numeroUnidadMedida": "1"
      }
    ]
  }
}
```

***

## **Entornos de Prueba**

#### **1. Pruebas de envío de pedidos (facturas)**

* Se debe enviar a la instancia de Producción, usando talonario “999” (no mueve stock).
* Ejemplo:

```
"Prefijo": "00999"
```

* El resto del JSON se envía **sin modificaciones**.

#### **2. Pruebas de remito de egreso**

* Se utilizará una **sucursal de test** configurada para QA:

```
http://equuscentralbk.ddns.net:37999/index.html
```

***

## **Resumen de impacto**

* Se mantiene el flujo actual de información para pedidos simples.
* Se adopta una nueva estructura por ítem para pedidos omnicanal.
* Se incorpora por primera vez el mecanismo formal de **remitos por sucursal**.
* Todo el flujo permite habilitar Omnitex y la lógica de asignación por depósitos.
