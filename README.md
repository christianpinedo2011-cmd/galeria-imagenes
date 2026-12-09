## Descripcion del proyecto


Este proyecto consiste en el desarrollo de una página web de galería de imágenes, diseñada para mostrar diferentes fotografías de manera organizada, atractiva y visualmente agradable.

Las imágenes están distribuidas mediante una estructura de filas y columnas, formando una cuadrícula que permite visualizar el contenido de forma ordenada y sencilla.

La página cuenta con un diseño adaptable (Responsive Design), que permite ajustar la distribución y el tamaño de las imágenes según el dispositivo utilizado, ya sea una computadora, una tableta o un teléfono móvil.



## Explicación de conceptos de CSS y justificación de su uso en el código


Los selectores en CSS son elementos que permiten identificar y seleccionar las etiquetas HTML a las que queremos aplicar estilos.

Existen diferentes tipos:

- Selector de etiqueta: selecciona todos los elementos de un tipo. Ejemplo: p selecciona todos los párrafos.
- Selector de clase: utiliza un punto (.) para seleccionar elementos que comparten una clase. Ejemplo: .galeria.
- Selector de ID: utiliza el símbolo # para seleccionar un elemento con un identificador específico. Ejemplo: #principal.
- Selector universal: utiliza * para seleccionar todos los elementos de la página.
  
Justificación de su uso: Los selectores permiten organizar y aplicar estilos de manera precisa a cada parte de la página, como el encabezado, las imágenes, los títulos y los contenedores de la galería, evitando tener que modificar cada elemento individualmente.

Modelo de caja (Box Model)
El modelo de caja es un concepto fundamental de CSS que establece que cada elemento HTML se representa como una caja rectangular.

Justificación de su uso: Se utiliza para controlar el tamaño, la separación y la distribución de los elementos de la página. En una galería de imágenes permite evitar que las imágenes estén demasiado juntas y ayuda a conseguir una presentación ordenada.

FR
fr es una unidad de medida de CSS Grid que representa una fracción del espacio disponible dentro de un contenedor.

Por ejemplo:
.galeria {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}

GAP
gap es una propiedad de CSS que establece el espacio de separación entre filas y columnas en diseños realizados con CSS Grid o Flexbox.

Ejemplo:

.galeria {
    display: grid;
    gap: 20px;
}


SPAN

span es una etiqueta HTML que permite agrupar una parte específica de un texto o contenido en línea para aplicarle estilos sin crear un salto de línea.

Ejemplo:

(HTML)
<h2>Galería de <span>imágenes</span></h2>

(CSS)
span {
    color: blue;
    font-weight: bold;
}


OBJECT-FIT
object-fit es una propiedad de CSS que controla cómo se adapta una imagen o un video al espacio establecido dentro de su contenedor.

Sus valores más utilizados son:

cover

La imagen cubre todo el espacio disponible, conservando sus proporciones, aunque algunas partes pueden quedar recortadas.

contain

Muestra la imagen completa dentro del contenedor, conservando sus proporciones, aunque pueden quedar espacios vacíos.

fill

Estira la imagen para ocupar todo el espacio, aunque puede deformarla.



Ejemplo de código:





## Datos del autor


Nombre: christian ivan.  #15
Curso: 4toD informatica.
Módulo: Diseño y Desarrollo de Portales Web.
Proyecto: Galería de Imágenes.




