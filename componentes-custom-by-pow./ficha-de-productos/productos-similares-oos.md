# 📌 Productos similares OOS

## Descripción

Se desarrolló un **componente** que permite visualizar productos similares cuando un SKU se encuentra sin stock dentro de la ficha de producto.\
El objetivo es **promover artículos alternativos** en casos donde la curva de talles está rota, ofreciendo al usuario opciones relacionadas y evitando la pérdida de la venta.

### ¿Cómo se va a visualizar en el sitio?

* **Desktop y Mobile:**
  * En el selector de talles, únicamente sobre los talles que estén **sin stock**, se mostrará la leyenda **“Ver Similares”**.
  * Al hacer clic en esa leyenda, se abrirá un **pop-up modal** con el listado de productos sugeridos.

<figure><img src="../../.gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>

* **Pop-up modal:**
  * Contiene un carrusel/grid de productos sugeridos.
  * Cada producto tendrá su imagen, nombre, precio y botón **“Agregar al carrito”**.
  * Al hacer clic en la imagen o el nombre también se redirige al usuario a la ficha de producto del artículo seleccionado.

{% hint style="success" %}
Los productos se mostrarán dentro del modal siempre y cuando tengan stock en el talle sobre el que se consultan los similares, y además no se deben ver otros talles sin stock.
{% endhint %}

<figure><img src="../../.gitbook/assets/image (26).png" alt=""><figcaption></figcaption></figure>

* Si un talle no tiene cargado productos sugeridos en Vtex, no figurará con la leyenda "Ver similares" en el selector, ya que no hay productos para mostrar dentro del modal. Ejemplo:

<figure><img src="../../.gitbook/assets/image (178).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
La experiencia aplica tanto para desktop como para mobile.
{% endhint %}

### ¿Cómo configurar desde el admin de VTEX?

El modal puede configurarse para obtener los productos similares a partir de distintas fuentes definidas en el admin de VTEX:

* SIMILARES (hoy Equus usa este campo para el componente de color picker en ficha, para mostrar variantes de color)
* ACCESORIOS
* **SUGERENCIAS (Actualmente se usará este campo en los productos para que el componente tome lo cargado para mostrar como recomendaciones cuando una variante se queda sin stock)**

#### **Para completar este campo seguir el siguiente paso a paso:**

1. Ingresar al **admin de VTEX**&#x20;
2. Entrar a Catálogo > Productos y SKUs e ingresar al SKU deseado

<figure><img src="../../.gitbook/assets/image (27).png" alt=""><figcaption></figcaption></figure>

3. Dentro del bloque de "Recomendaciones de cross-sell y  up-sell" seleccionar "Sugerencias"

<figure><img src="../../.gitbook/assets/image (28).png" alt=""><figcaption></figcaption></figure>

4. Se deben agregar los SKU que se desea mostrar como sugerencias cuando la variante no tiene stock y seleccionar "Aplicar"

{% hint style="success" %}
**Importante:** colocar somo sugerencia de un SKU otros que correspondan al **mismo talle**, entendiendo que el usuario necesitará opciones relacionadas a la talla que busca.
{% endhint %}

<figure><img src="../../.gitbook/assets/image (29).png" alt="" width="277"><figcaption></figcaption></figure>

#### Carga masiva

Recordar que este proceso se puede completar de forma masiva, a través de la importación de planillas, completando el campo correspondiente a Sugerencias.

Revisar el siguiente bloque para ello > [Importaciones](../../modulo-de-catalogo/importacion-exportacion.md)
