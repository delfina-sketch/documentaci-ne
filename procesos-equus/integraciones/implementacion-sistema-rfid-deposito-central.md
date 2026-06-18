# 🧩 Implementación sistema RFID Depósito Central

### Introducción

Equus comenzará a utilizar un sistema de control de paquetes basado en tecnología **RFID**, provisto por **Telectrónica**.\
Este sistema permite **leer automáticamente las etiquetas RFID** pegadas en los paquetes durante el proceso logístico, garantizando mayor precisión en la preparación y despacho de pedidos.

Para que esta nueva tecnología se integre correctamente con los flujos actuales de **Picking List (PL)** y **OMS**, se desarrollaron ajustes y nuevos endpoints que permiten **sincronizar los cambios de estado** en tiempo real entre las plataformas.

A continuación se detallan los cambios implementados y las nuevas funcionalidades disponibles.

### **Mejoras implementadas**

#### **Nuevo estado de envío: “Preparado”**

Cuando el WMS Arianne consume la etiqueta de un pedido sobre el endpoint de la PL

* El OMS actualiza automáticamente el estado del envío del pedido a: **“Preparado”**
* Para esto se creó un **nuevo estado de envío** dentro del OMS.

Este estado solo aplica a pedidos preparados desde el **Depósito Central**.

#### &#x20;**Nuevos endpoints en Picking List para integración con Telectrónica (RFID)**

Se crearon **dos endpoints** específicos para que el sistema RFID pueda enviar un **array de órdenes**.\
Importante:<br>

* Solo deben enviar el número de pedido.
* No es necesario enviar SKUs ni otra información.

Los endpoints permitirán que el OMS actualice automáticamente el estado según el tipo de envío.

#### **Endpoints creados:**

**Endpoint para pedidos con envío a domicilio**

Cambia el estado del pedido en el OMS de:\
“Preparado” → “Despachado”

**Endpoint para pedidos con envío a local**

Cambia el estado del pedido en el OMS de:\
“Preparado” → “En tránsito”

{% hint style="success" %}
## 📍 **Alcance >** Este flujo aplica únicamente a pedidos del **DEPÓSITO CENTRAL**
{% endhint %}

[**Documentación generada**](https://pow-ecommerce.gitbook.io/equus-oms/) para utilizar endpoints creados
