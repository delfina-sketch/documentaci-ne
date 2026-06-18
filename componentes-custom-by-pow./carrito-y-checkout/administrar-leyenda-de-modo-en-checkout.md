# 📌 Administrar leyenda de MODO en checkout

## Descripción

Permite administrar la leyenda que se visualiza en el checkout del sitio de Equus para el medio de pago MODO.&#x20;

<figure><img src="../../.gitbook/assets/EQUUS.png" alt=""><figcaption></figcaption></figure>



### Pasos para la configuración

1.  Ingresar a **Configuración de la Tienda** y en el apartado **Storefront**,  hacer click en **Checkout.**<br>

    <figure><img src="../../.gitbook/assets/image (107).png" alt=""><figcaption></figcaption></figure>
2.  Al ingresar, debemos hacer click en la ruedita que se encuentra al lado de Equusio<br>

    <figure><img src="../../.gitbook/assets/equus1.png" alt=""><figcaption></figcaption></figure>
3.  Una vez allí, debemos hacer click en **Código** e ingresar al archivo llamado **context-components.json**<br>

    <figure><img src="../../.gitbook/assets/equus2.png" alt=""><figcaption></figcaption></figure>
4. Al ingresar al archivo, debemos buscar este fragmento de código que nos permitirá modificar la leyenda. Sólo debemos editar el texto que se encuentra resaltado ("<mark style="background-color:blue;">50% de Reintegro</mark>"), manteniendo las comillas.&#x20;

```json
textModo": {
"text": "50% de Reintegro"
}
```

5. Una vez que hayamos modificado el texto, nos permitirá guardar el archivo con los cambios.&#x20;

<figure><img src="../../.gitbook/assets/guardar.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
Tener en cuenta que los cambios en el checkout suelen demorar entre 10 y 15 minutos en impactar.&#x20;
{% endhint %}
