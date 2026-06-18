# 📌 Mensaje de promoción en carrito

## Descripción

Este componente permite mostrar en el carrito un mensaje en aquellos productos que cuentan con promoción de tipo más por menos (2x1, 3x2, etc), indicándole al usuario que puede agregar más productos para aprovechar la promoción.&#x20;

### Pasos para la configuración

1.  Ingresar al administrador de **VTEX > Promociones > Promociones > Crear promoción > Más por menos**. <br>

    <figure><img src="../../.gitbook/assets/e1.png" alt=""><figcaption></figcaption></figure>
2.  Una vez creada la promoción, debemos copiar la descripción y guardarlo, ya que debemos declararlo en el archivo del checkout<br>

    <figure><img src="../../.gitbook/assets/e2.png" alt=""><figcaption></figcaption></figure>
3.  Luego ingresamos **Configuración de la tienda > Checkout > EquusIO > Código** y hacemos click en el archivo **context-components.json**<br>

    <figure><img src="../../.gitbook/assets/e3.png" alt=""><figcaption></figcaption></figure>
4. Al ingresar, debemos dirigirnos a esta porción de código para poder agregar la descripción:

```json
"promotionCheckout": [
    "3x2 en jeans",
    "3x2 MEDIAS y BOXERS tanto de FB como de GB"
  ]
```

5. Para agregar una nueva promoción, debemos agregar una coma (,) al final de la última promoción y sumar la descripción entre comillas. Ejemplo:

```json
"promotionCheckout": [
    "3x2 en jeans",
    "3x2 MEDIAS y BOXERS tanto de FB como de GB", 
    "Promo ejemplo"
  ]
```

6.  Por último, hacemos click en Guardar para que se apliquen los cambios:<br>

    <figure><img src="../../.gitbook/assets/e4.png" alt=""><figcaption></figcaption></figure>
