# 📌 Guía de Talles

## Descripción

La Guía de Talles custom permite una mejor visualización y uso de la tabla de talles que se encuentra en la ficha de producto.&#x20;

A través de este componente, se puede ver las medidas de cada uno de los talles, cómo debe medirse el usuario, y también agregar al carrito desde la misma guía de talles.

<figure><img src="../../.gitbook/assets/image (37).png" alt=""><figcaption></figcaption></figure>

Para este desarrollo es indispensable crear una **especificación llamada "Modelo"** a la cual luego se le agregarán valores según la cantidad y tipos de modelos que requiera diferenciar la marca en su guía de talles.

<figure><img src="../../.gitbook/assets/image - 2025-06-11T170540.792.png" alt="" width="563"><figcaption></figcaption></figure>

En esta oportunidad se trabajó de acuerdo a los siguientes modelos de solicitados:

* Prendas superiores - Talles con letra > Modelo: **"Superiores letras"**
* Prendas superiores - Talles con numero > Modelo **"Superiores numero"**
* Ambos y sacos - Talles con numero > Modelo **"Ambos y sacos"**
* Prendas inferiores - Talles con letra > Modelo **"Inferiores letras"**
* Prendas inferiores - Talles con numero > Modelo **"Inferiores numeros"**
* Zapatos y zapatillas - Talles con numero > Modelo **"Calzados"**

<figure><img src="../../.gitbook/assets/image - 2025-06-11T170619.608.png" alt="" width="563"><figcaption></figcaption></figure>

{% hint style="info" %}
Cada uno de los modelos que se creen pueden tener medidas e imagen con detalles de como medirse distinta. Esta información se modifica vía JSON
{% endhint %}

## Configuración

Para configurar la tabla de talles, se debe:

* Agregar el modelo de tabla de talle correspondiente a el/los productos que se deseen
* y crear un JSON.

### Paso a paso para agregar la tabla de talles

1. Acceder a **Catálogo -> Productos y Skus**

<figure><img src="../../.gitbook/assets/image (38).png" alt=""><figcaption></figcaption></figure>

2. Ingresar en el producto el modelo de la tabla que necesiten que se visualice:

<figure><img src="../../.gitbook/assets/image (39).png" alt=""><figcaption></figcaption></figure>

3. Los productos que se mostrarán con la guía de talles disponible serán los que tengan configurado los modelos.

<figure><img src="../../.gitbook/assets/image (40).png" alt="" width="563"><figcaption></figcaption></figure>

### **Cómo crear el JSON**

1. Ingresar en **Configuración de la tienda -> Storefront -> Checkout**.
2. Ingresar a apartado de **"Código" -> customSize.json**

<figure><img src="../../.gitbook/assets/image (42).png" alt=""><figcaption></figcaption></figure>

### Las partes del JSON que se pueden editar son:

* JSON de ejemplo:

```
{
  "tipoTalles": [
    {
      "tipo": "Superiores letras",
      "imagenRef": "https://equusio.vteximg.com.br/arquivos/Prendassuperioress.svg",
      "referencia": [
        {
          "name": "Hombro a hombro",
          "value": "Coloca la cinta de un extremo del hombro al otro, a través de la parte superior de la espalda, por encima de la línea de los hombros."
        },
        {
          "name": "Contorno de pecho",
          "value": "Colocá la cinta alrededor de la parte más ancha de tu pecho, justo por debajo de las axilas."
        },
        {
          "name": "Cuello",
          "value": "Colocá la cinta alrededor de tu cuello manteniendo un dedo entre el centímetro y el cuello."
        },
        {
          "name": "Contorno de cintura",
          "value": "Colocá la cinta alrededor de la parte más estrecha entre tu pecho y cadera."
        }
      ],
      "talles": [
        {
          "valorTalle": "XS",
          "medidas": [
            {
              "item": "Hombro a hombro",
              "value": "42",
              "measure": "cm"
            },
            {
              "item": "Contorno de pecho",
              "value": "90",
              "measure": "cm"
            },
            {
              "item": "Cuello",
              "value": "36",
              "measure": "cm"
            },
            {
              "item": "Contorno de cintura",
              "value": "73",
              "measure": "cm"
            }
          ]
        },
        {
          "valorTalle": "S",
          "medidas": [
            {
              "item": "Hombro a hombro",
              "value": "44",
              "measure": "cm"
            },
            {
              "item": "Contorno de pecho",
              "value": "95",
              "measure": "cm"
            },
            {
              "item": "Cuello",
              "value": "38",
              "measure": "cm"
            },
            {
              "item": "Contorno de cintura",
              "value": "80",
              "measure": "cm"
            }
          ]
        },
        {
          "valorTalle": "M",
          "medidas": [
            {
              "item": "Hombro a hombro",
              "value": "46",
              "measure": "cm"
            },
            {
              "item": "Contorno de pecho",
              "value": "100",
              "measure": "cm"
            },
            {
              "item": "Cuello",
              "value": "40",
              "measure": "cm"
            },
            {
              "item": "Contorno de cintura",
              "value": "88",
              "measure": "cm"
            }
          ]
        },
        {
          "valorTalle": "L",
          "medidas": [
            {
              "item": "Hombro a hombro",
              "value": "48",
              "measure": "cm"
            },
            {
              "item": "Contorno de pecho",
              "value": "105",
              "measure": "cm"
            },
            {
              "item": "Cuello",
              "value": "42",
              "measure": "cm"
            },
            {
              "item": "Contorno de cintura",
              "value": "96",
              "measure": "cm"
            }
          ]
        },
        {
          "valorTalle": "XL",
          "medidas": [
            {
              "item": "Hombro a hombro",
              "value": "50",
              "measure": "cm"
            },
            {
              "item": "Contorno de pecho",
              "value": "110",
              "measure": "cm"
            },
            {
              "item": "Cuello",
              "value": "44",
              "measure": "cm"
            },
            {
              "item": "Contorno de cintura",
              "value": "104",
              "measure": "cm"
            }
          ]
        },
        {
          "valorTalle": "XXL",
          "medidas": [
            {
              "item": "Hombro a hombro",
              "value": "52",
              "measure": "cm"
            },
            {
              "item": "Contorno de pecho",
              "value": "115",
              "measure": "cm"
            },
            {
              "item": "Cuello",
              "value": "46",
              "measure": "cm"
            },
            {
              "item": "Contorno de cintura",
              "value": "112",
              "measure": "cm"
            }
          ]
        }
      ]
    },
    {
      "tipo": "Superiores numero",
      "imagenRef": "https://equusio.vteximg.com.br/arquivos/Prendassuperioress.svg",
      "referencia": [
        {
          "name": "Hombro a hombro",
          "value": "Coloca la cinta de un extremo del hombro al otro, a través de la parte superior de la espalda, por encima de la línea de los hombros."
        },
        {
          "name": "Contorno de pecho",
          "value": "Colocá la cinta alrededor de la parte más ancha de tu pecho, justo por debajo de las axilas."
        },
        {
          "name": "Cuello",
          "value": "Colocá la cinta alrededor de tu cuello manteniendo un dedo entre el centímetro y el cuello."
        },
        {
          "name": "Contorno de cintura",
          "value": "Colocá la cinta alrededor de la parte más estrecha entre tu pecho y cadera."
        }
      ],
      "talles": [
        {
          "valorTalle": "36",
          "medidas": [
            {
              "item": "Hombro a hombro",
              "value": "42",
              "measure": "cm"
            },
            {
              "item": "Contorno de pecho",
              "value": "90",
              "measure": "cm"
            },
            {
              "item": "Cuello",
              "value": "36",
              "measure": "cm"
            },
            {
              "item": "Contorno de cintura",
              "value": "73",
              "measure": "cm"
            }
          ]
        },
        {
          "valorTalle": "38",
          "medidas": [
            {
              "item": "Hombro a hombro",
              "value": "44",
              "measure": "cm"
            },
            {
              "item": "Contorno de pecho",
              "value": "95",
              "measure": "cm"
            },
            {
              "item": "Cuello",
              "value": "38",
              "measure": "cm"
            },
            {
              "item": "Contorno de cintura",
              "value": "80",
              "measure": "cm"
            }
          ]
        },
        {
          "valorTalle": "40",
          "medidas": [
            {
              "item": "Hombro a hombro",
              "value": "46",
              "measure": "cm"
            },
            {
              "item": "Contorno de pecho",
              "value": "100",
              "measure": "cm"
            },
            {
              "item": "Cuello",
              "value": "40",
              "measure": "cm"
            },
            {
              "item": "Contorno de cintura",
              "value": "88",
              "measure": "cm"
            }
          ]
        },
        {
          "valorTalle": "42",
          "medidas": [
            {
              "item": "Hombro a hombro",
              "value": "48",
              "measure": "cm"
            },
            {
              "item": "Contorno de pecho",
              "value": "105",
              "measure": "cm"
            },
            {
              "item": "Cuello",
              "value": "42",
              "measure": "cm"
            },
            {
              "item": "Contorno de cintura",
              "value": "96",
              "measure": "cm"
            }
          ]
        },
        {
          "valorTalle": "44",
          "medidas": [
            {
              "item": "Hombro a hombro",
              "value": "50",
              "measure": "cm"
            },
            {
              "item": "Contorno de pecho",
              "value": "110",
              "measure": "cm"
            },
            {
              "item": "Cuello",
              "value": "44",
              "measure": "cm"
            },
            {
              "item": "Contorno de cintura",
              "value": "104",
              "measure": "cm"
            }
          ]
        },
        {
          "valorTalle": "46",
          "medidas": [
            {
              "item": "Hombro a hombro",
              "value": "52",
              "measure": "cm"
            },
            {
              "item": "Contorno de pecho",
              "value": "115",
              "measure": "cm"
            },
            {
              "item": "Cuello",
              "value": "46",
              "measure": "cm"
            },
            {
              "item": "Contorno de cintura",
              "value": "112",
              "measure": "cm"
            }
          ]
        }
      ]
    }
```

* <mark style="color:blue;">"tipo":</mark> "Superiores letras", : deben ponerlo de acuerdo al modelo que quieran traer, **tal cual lo crearon**
* <mark style="color:blue;">"imagenRef":</mark> en la que deben poner la imagen que guia la toma de medidas que corresponda al "tipo" que está arriba, por ejemplo: "https://equusio.vteximg.com.br/arquivos/Prendassuperioress.svg".&#x20;
* "referencia" > <mark style="color:blue;">"name":</mark> Pueden modificarlo: "Hombro a hombro"  "Contorno de pecho" "Cuello", etc.,  con la leyenda que explica como medirlo,
* "<mark style="color:blue;">value":</mark> Pueden modificar la explicación de cómo tomar la medida: "Coloca la cinta de un extremo del hombro al otro, a través de la parte superior de la espalda, por encima de la línea de los hombros."
* En "talles" pueden modificar "<mark style="color:blue;">valorTalle</mark>": "36" o "XS", y por dentro:&#x20;
  * "<mark style="color:blue;">item</mark>": "Hombro a hombro",&#x20;
  * <mark style="color:blue;">"value":</mark> "42"
  * <mark style="color:blue;">"mesure":</mark> "cm"

#### **Cómo crear un nuevo modelo** <a href="#como-crear-un-nuevo-modelo" id="como-crear-un-nuevo-modelo"></a>

Cada vez que quieran agregar una nueva tabla de talles, podrán hacerlo sin bajar el requerimiento.

Para crearlo deberán:

1. Crear un nuevo modelo con el nombre que deseen.
2. Cargar los productos que necesiten con ese modelo.
3. Crear en el JSON esa nueva tabla de talles, para el cual tendrán que copiar desde "tipo": "", al que le deberán poner el mismo nombre que el modelo. Y luego cargar lo restante del código que se menciona arriba.

{% hint style="info" %}
Recuerden, que antes de empezar a editar el JSON, copiarlo en un word aparte para tener el respaldo por si se rompe.
{% endhint %}
