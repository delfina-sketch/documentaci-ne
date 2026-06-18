# Banner de categorías (top banner)

## Descripción

Los banner de categoría son piezas gráficas que nos permiten darle a ciertas páginas de listado de productos un agregado visual.

Es la imagen que se visualiza al inicio de una sábana de producto (si está maquetado por IT).

<figure><img src="../../.gitbook/assets/Captura de Pantalla 2024-03-25 a la(s) 10.30.04.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
Es importante aclarar que esta funcionalidad de Banner de categorías **no aplica para landings custom**. Si se desea agregar un top banner en ese tipo de landings, se deben hacer por código y maquetarlas con la intervención del equipo de IT.
{% endhint %}

## Cambio de banners

Para hacer uso del sistema de gestión de contenido, debemos ir al administrador de VTEX y buscar el módulo llamado **Storefront**. Allí, ingresamos a la opción de **Multimedia**.

<figure><img src="../../.gitbook/assets/Captura de Pantalla 2024-03-25 a la(s) 10.30.49.png" alt=""><figcaption></figcaption></figure>

Si ya tenemos cargada la imagen por la cual queremos hacer el cambio, haremos click en los 3 puntitos de la imagen y seleccionaremos la opción de **Copiar URL**

<figure><img src="../../.gitbook/assets/Captura de Pantalla 2024-03-25 a la(s) 10.31.53.png" alt=""><figcaption></figcaption></figure>

En cambio, si aún no hemos cargado la imagen, ingresamos por **Agregar nuevo** y subiremos la imagen desde nuestro dispositivo.

<figure><img src="../../.gitbook/assets/Captura de Pantalla 2024-03-25 a la(s) 10.32.32.png" alt=""><figcaption></figcaption></figure>

Una vez subida la imagen, copiaremos la URL como  se indicó en el paso anterior.&#x20;

Luego, nos dirigiremos a **Storefront -> Banners.** Allí visualizaremos que ya tenemos creados los bloques de banners para las categorías que deseemos.&#x20;

<figure><img src="../../.gitbook/assets/Captura de Pantalla 2024-03-25 a la(s) 10.33.37.png" alt=""><figcaption></figcaption></figure>

Para modificar el banner de alguna de estas categorías, debemos ingresar por los 3 puntitos que se encuentran en la columna **Acciones** y seleccionar la opción **Editar.**

<figure><img src="../../.gitbook/assets/Captura de Pantalla 2024-03-25 a la(s) 10.34.43.png" alt=""><figcaption></figcaption></figure>

Cuando ingresemos, debemos dirigirnos al bloque de HTML donde copiaremos la URL a modificar.&#x20;

<figure><img src="../../.gitbook/assets/Captura de Pantalla 2024-03-25 a la(s) 10.35.28.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Tener en cuenta que si optamos ingresar por la opción Imagen, se cargará la misma imagen para todas las resoluciones (desktop y mobile)
{% endhint %}

Una vez allí debemos reemplazar las imágenes existentes por las URLs que copiamos anteriormente.&#x20;

Por ej: Para el caso de "Outlet" vamos a encontrarnos este pedazo de código:

```html
<div class="banner-cat">
     <picture>
        <source srcset="https://equusio.vtexassets.com/assets/vtex.file-manager-graphql/images/f44e0938-2b2f-4869-b42c-5e54b0f1278c___d0905a095b0a3523592ef24e957d433c.jpg"
            media="(min-width: 720px)">
        <source srcset="https://equusio.vtexassets.com/assets/vtex.file-manager-graphql/images/4ec88a4a-3a01-432e-9cb4-ee8d7bd9d10f___e97204f374853e472a8661396bea0f72.jpg"
            media="(max-width: 720px)">
        <img class="banner-cat-image" src="https://equusio.vtexassets.com/assets/vtex.file-manager-graphql/images/f44e0938-2b2f-4869-b42c-5e54b0f1278c___d0905a095b0a3523592ef24e957d433c.jpg"
            alt="Equus" />
    </picture>
    [...] el código sigue
```

Dónde:

1. &#x20;La primer etiqueta source, tendrá la URL de la imagen para desktop.&#x20;
2. La segunda etiqueta source, tendrá la URL de la imagen para mobile
3. La etiqueta image, tendrá también la URL de la imagen para desktop (imagen por default).&#x20;

Es importante que únicamente editen el tramo que dice **srcset=**"URL de la imagen".&#x20;

## Eliminar banners

{% hint style="danger" %}
Para esto debe tenerse en cuenta que si eliminamos un banner, estaremos eliminando el bloque y no solamente la imagen.&#x20;
{% endhint %}

Nos dirigiremos a **Storefront -> Banners**, haremos click en los tres puntitos del banner que queremos eliminar y seleccionamos la opción **"Eliminar".**

<figure><img src="../../.gitbook/assets/Captura de Pantalla 2024-03-25 a la(s) 10.38.02.png" alt=""><figcaption></figcaption></figure>

Hecho eso, el banner dejará de visualizarse.

## Crear un banner

Para crear un banner, debe insertarse un código en HTML para ajustar la posición y los estilos de la categoría. Recomendamos solicitarlo al equipo de IT de Pow. para evitar inconvenientes, pero en caso que quisieran crearlo, pueden copiar el código HTML de alguna de las otras categorías ya creadas por Pow.

Al momento de realizada esta documentación, el código HTML es el siguiente:

```
<div class="banner-cat">
     <picture>
        <source srcset="https://equusio.vtexassets.com/assets/vtex.file-manager-graphql/images/f44e0938-2b2f-4869-b42c-5e54b0f1278c___d0905a095b0a3523592ef24e957d433c.jpg"
            media="(min-width: 720px)">
        <source srcset="https://equusio.vtexassets.com/assets/vtex.file-manager-graphql/images/4ec88a4a-3a01-432e-9cb4-ee8d7bd9d10f___e97204f374853e472a8661396bea0f72.jpg"
            media="(max-width: 720px)">
        <img class="banner-cat-image" src="https://equusio.vtexassets.com/assets/vtex.file-manager-graphql/images/f44e0938-2b2f-4869-b42c-5e54b0f1278c___d0905a095b0a3523592ef24e957d433c.jpg"
            alt="Equus" />
    </picture>
    <div class="banner-cat-texts">
        <h1 class="banner-cat-title"></h1>
        <h2 class="banner-cat-subtitle"></h2>
    </div>
</div>
<style>
    .banner-cat {
        position: relative;
        width: 100%;
    }

    .banner-cat-image {
        width: 100%;
    }

    .banner-cat-texts {
        position: absolute;
        left: 0;
        top: 0;
        width: 100%;
        height: 100%;
        display: flex;
        flex-direction: column;
        justify-content: center;
        text-align: center;
    }

    .banner-cat-title {
        font-family: "Maven Pro", sans-serif;
        color: #fff;
        font-size: 58px;
        margin-bottom: 30px;
    }

    .banner-cat-subtitle {
        font-family: "Maven Pro", sans-serif;
        color: #fff;
        font-size: 21px;
        margin-top: 0;
        text-align: center;
    }

    @media screen and (max-width:720px) {

        .banner-cat,
        .banner-cat-image {
            width: 100%;
        }

        .banner-cat-texts {
            padding-left: 0;
            align-items: center;
        }

        .banner-cat-title {
            font-size: 42px;
        }

        .banner-cat-subtitle {
            font-size: 15px;
            max-width: 100vw;
        }
    }
</style>
```

## Medidas

* **Desktop:** 2880x260px
* **Mobile**: 750x170px

{% hint style="info" %}
VTEX requiere de aproximadamente 30 minutos para que impacte el cambio correctamente, es normal que no se vea al instante.
{% endhint %}
