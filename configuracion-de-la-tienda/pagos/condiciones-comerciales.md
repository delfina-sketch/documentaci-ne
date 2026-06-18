# 🔧 Condiciones comerciales

## Descripción

La condición comercial es un agrupador de SKUs que servirá para crear escenarios diferentes de pago.

La configuración de la condición comercial se realiza en tres partes:

1. Crear condición comercial.
2. Asociar SKU.
3. Asociar condición de pago.

### Crear condición comercial <a href="#crear-condicion-comercial" id="crear-condicion-comercial"></a>

1. En el Admin VTEX, acceder a **Configuración de la tienda**.
2. En **Productos**, haga clic en **Condiciones comerciales**.
3.  Haga clic en el botón **Nueva condición comercial**.&#x20;

    <figure><img src="../../.gitbook/assets/image (202).png" alt=""><figcaption></figcaption></figure>
4. En el campo **Nombre**, escriba el nombre de la condición comercial que se va a crear.
5.  Defina si esta condición será predeterminada seleccionando el campo **Default**

    <figure><img src="../../.gitbook/assets/image (203).png" alt=""><figcaption></figcaption></figure>
6. Haga clic en el botón **Guardar**.

Si la condición comercial se establece de forma predeterminada, los nuevos productos que se registran en la tienda estarán con esta condición predeterminada.

### Asociar SKU <a href="#asociar-sku" id="asociar-sku"></a>

1. En el Admin VTEX, acceder a **Catálogo**.
2. Hacer clic en **Productos y SKUs**.
3.  Busque el SKU que desea asociar y haga clic en él.

    <figure><img src="../../.gitbook/assets/image (204).png" alt=""><figcaption></figcaption></figure>
4.  Al editar el SKU, seleccione la condición comercial deseada en el campo **Condición comercial**.

    <figure><img src="../../.gitbook/assets/image (205).png" alt=""><figcaption></figcaption></figure>
5. Haga clic en el botón **Guardar**.

### Asociar condición de pago <a href="#asociar-condicion-de-pago" id="asociar-condicion-de-pago"></a>

1. En el Admin VTEX, acceder a **Configuración de la tienda**.
2. En **Pago**, hacer clic en **Configuración**.
3.  Hacer clic en la pestaña **Condiciones de pago**.

    <figure><img src="../../.gitbook/assets/image (206).png" alt=""><figcaption></figcaption></figure>
4. Hacer clic en la condición de pago que desea incluir en la condición comercial.
5. Hacer clic en el botón **Condición Especial**.
6. Seleccionar la opción **Condición Comercial**.

<figure><img src="../../.gitbook/assets/image (207).png" alt=""><figcaption></figcaption></figure>

7. Seleccionar la condición comercial deseada.
8.  Se puede definir un criterio para que esta condición de pago aparezca en el checkout. \
    Este criterio es el porcentaje de ítems con esta condición comercial incluidos en el carrito. Para ello, basta con llenar el campo **Cuando el porcentaje de SKUs de esa condición es mayor que** con el porcentaje deseado.&#x20;

    <figure><img src="../../.gitbook/assets/image (208).png" alt=""><figcaption></figcaption></figure>
9. Hacer clic en el botón **Guardar**.
