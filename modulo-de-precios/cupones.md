---
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
---

# 💸 Cupones

{% hint style="warning" %}
Desde Pow aconsejamos ante la habilitación del modulo Cupones, el exhaustivo, minucioso y periódico control de este bloque dado que la creación de un Cupón es estar creando dinero para utilizar en la web. Asimismo recomendamos la revisión de los perfiles y sus roles asignados para evitar y/o disminuir acciones que comprometan la integridad del sitio tanto como acciones mal intencionadas de terceros.

Lo aconsejable en este punto es que **solo un grupo muy reducido de perfiles** cuenten con acceso a este nuevo módulo.
{% endhint %}

## Cupones

Para crear un cupón de descuento, es necesario dirigirse al módulo **Promociones -> Cupones.**&#x20;

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-25 a la(s) 14.29.57.png" alt=""><figcaption></figcaption></figure>

\
Una vez allí, tendremos un listado de los cupones actuales y la opción de "Crear cupón". Le haremos click.

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-25 a la(s) 14.30.37.png" alt=""><figcaption></figcaption></figure>

## Uso del cupón y promociones asociadas

Desde esta sección podremos ver tanto la cantidad de veces que se utilizó este cupón, como la cantidad y las promociones que están asociadas a este cupón.

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-25 a la(s) 14.32.09 (1).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Para que el cupón funcione, sí o sí debe estar asociado a una promoción. Para ello, se puede crear directamente la promoción o asociarla manualmente. Para más información revisar[ Asociar cupón a promoción.](cupones.md#asociar-cupon-a-promocion)
{% endhint %}

## General

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-25 a la(s) 14.32.46.png" alt=""><figcaption></figcaption></figure>

En las configuraciones generales, tendremos en principio el código del cupón. Este código será el que tenga que ingresar el cliente, por lo que debe reflejar la intención del cupón. En el caso de generarse cupones en lote, será el prefijo de todos los códigos.

Ejemplo, si nuestro código del cupón es "Cupónprueba" y generamos en lote, los códigos podrán ser "Cupónprueba-15sgds56fa", "Cupónprueba-542fds54" y así.

Fuente UTM y Campaña UTM son parámetros de la URL para poder rastrear el alcance del cupón. Si bien no se necesitan ambas, es obligatorio tener al menos una configurada.

* **utm\_source:** el origen del tráfico, es decir, de qué sitio, anunciante o publicación vino el usuario.
* **utm\_campaign:** el nombre de la campaña que define determinado contexto de marketing (ejemplos: natal, lanzamiento, promo01).

La generación de cupones en lote permitirá que podamos tener distintos subcupones para el mismo cupón, y así poder diferenciar de repente dentro de un mismo cupón general, cual sí se usó y cual no, o poder repartir varios cupones que puedan utilizarse una sola vez. 1000 es el máximo permitido.

Al habilitar restricciones, estaremos limitando el uso de cada cupón.

## Restricciones

Al habilitar restricciones, estaremos limitando el uso de cada cupón.&#x20;

<p align="center"><img src="https://pow-ecommerce.gitbook.io/vtex-clientes/~gitbook/image?url=https%3A%2F%2F3709566463-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F72B6lE7Nn0jKtcyB10gI%252Fuploads%252FLCCRVOX1qfFnjdYZi8FI%252Fimage.png%3Falt%3Dmedia%26token%3D2908472c-fc48-4cb3-984e-dd11830d20d5&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=faccf9ce&#x26;sv=2" alt=""></p>

{% hint style="danger" %}
Si se generan cupones en lote, la restricción aplica a cada subcupón de forma individual. Esto quiere decir que, si generamos 5 cupones en lote y asignamos una restricción de 2 usos máximos, cada cupón se podrá usar 2 veces, dando un total de 10 usos (Por ejemplo: 5 cupones X cada 2 usos = 10 total // 5 x 2 = 10).

Normalmente si se quiere generar un lote y que se utilice 1 vez cada uno, esta opción de restricción quedará en 1 máximo.
{% endhint %}

## Cupón generado

Una vez generado el cupón, en caso de haber activado la generación en lote, podremos entrar al cupón mismo y tendremos la posibilidad de copiar o exportar la **lista de cupones generados con su correspondiente código aleatorio.**

## Asociar cupón a promoción

Para que el cupón esté activo, es necesario asignarlo a una promoción existente o crear una. Para ello existen varias formas:

### Asociar a promoción existente

Si la promoción ya existe, vamos directamente a la promoción y asignamos el mismo UTM que hayamos aplicado en el cupón. Si por ejemplo, nosotros configuramos el UTM de campaña "promoprueba", vamos a la promoción que queramos asignar y colocamos el mismo UTM.

<figure><img src="https://lh7-us.googleusercontent.com/YlWyE3IexShn3y-iHSgOmsRtiC42g6HfGI0BRWA1deTJuI5XyRmR6pTmf7-DcGRSdaRWoyW-mWU89LpSY3U__Rr2-jAkzusbeo-Ids355ieSyLA4eR4Vwv7A6c4WFuOCAaabvJETk9-cD7-BjZDhAeg" alt=""><figcaption></figcaption></figure>

Al ir a la promoción y asignar el mismo UTM y tipo (no confundir UTM source y UTM campaign) ya nos dará la lista de códigos a las que aplica:

<p align="center"><img src="https://pow-ecommerce.gitbook.io/vtex-clientes/~gitbook/image?url=https%3A%2F%2F3709566463-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F72B6lE7Nn0jKtcyB10gI%252Fuploads%252Fqfx8VW6EMKkIf3n8JtS8%252Fimage.png%3Falt%3Dmedia%26token%3Dd57d642a-dc05-48e6-96eb-86967f501a73&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=de558414&#x26;sv=2" alt=""></p>

### Crear promoción en base al cupón

Si no tenemos la promoción creada, desde el recuadro "0 promociones asociadas" podremos directamente crear la promoción:

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-25 a la(s) 14.33.49.png" alt=""><figcaption></figcaption></figure>

Desde esta misma opción podremos crear directamente la promoción en base a nuestras necesidades para ese cupón específico:

<figure><img src="../.gitbook/assets/Captura de Pantalla 2024-03-25 a la(s) 14.34.14.png" alt=""><figcaption></figcaption></figure>

### Crear cupón en base a la promoción

Si ya tenemos la promoción pero aún no tenemos el cupón, desde la misma pantalla de Promociones podremos crear un cupón en base a la UTM seleccionada.

<figure><img src="https://pow-ecommerce.gitbook.io/vtex-clientes/~gitbook/image?url=https%3A%2F%2F3709566463-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F72B6lE7Nn0jKtcyB10gI%252Fuploads%252FP3GVirkLERMjY3M8pQzX%252F7.png%3Falt%3Dmedia%26token%3D7a46269f-1934-4510-9135-84f1a418ca3e&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=c67c47f3&#x26;sv=2" alt=""><figcaption></figcaption></figure>

De esta forma nos llevará directamente a la creación del cupón en base al UTM o los UTMs seleccionados en la configuración de la promoción.

<figure><img src="https://pow-ecommerce.gitbook.io/vtex-clientes/~gitbook/image?url=https%3A%2F%2F3709566463-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F72B6lE7Nn0jKtcyB10gI%252Fuploads%252F7hUvGzbtnUbtzs7uVKoy%252Fimage.png%3Falt%3Dmedia%26token%3D6d7753ef-66f7-4475-83f0-634237690af1&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=bdfc8c33&#x26;sv=2" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Es posible utilizar en un cupón un utm source y un utm campaign al mismo tiempo.&#x20;

Lo que NO es posible es no utilizar ninguno, ya que requiere al menos uno.
{% endhint %}
