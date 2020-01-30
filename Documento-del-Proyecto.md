# Introducción
En el presente documento se especifica la arquitectura de manera organizada para el desarrollo de un Sistema de parqueadero, con el uso de multiples vistas. 
•	La vista lógica describe el modelo de objetos del diseño cuando se usa un método de diseño orientado a objetos. Para diseñar una aplicación muy orientada a los datos, se puede usar un enfoque alternativo para desarrollar algún otro tipo de vista lógica, tal como diagramas de entidad-relación. 
•	La vista de procesos describe los aspectos de concurrencia y sincronización del diseño. 
•	La vista física describe el mapeo del software en el hardware y refleja los aspectos de distribución.
•	La vista de desarrollo describe la organización estática del software en su ambiente de desarrollo
Para cada vista se define un conjunto de elementos (componentes, contenedores y conectores), la forma y los patrones con que trabajan.
Al proporcionar esta arquitectura se puede dar una futura solución para implementar, consiguiendo asi resolver el problema de los parqueaderos.
# Problemática
Debido que en la Ciudad de Loja se encuentra en continuo crecimiento, se evidencia la falta de espacios disponibles de parqueo, llevando consigo el trafico vehicular especialmente en el centro de la ciudad. Este problema ha empezado a ser cubierto por los parqueaderos privados, pero aun no se ha implentado una solucion que ayude tanto los conductos a encontrar un parqueadero sin perder tanto tiempo de buscar si tienen espacios disponibles o no, como a los parqueaderos a proporcionar información de sus espacios disponibles y los servicios que ofrecen.
# Solución
Para dar la solución al siguiente problema se vio la necesidad de implementar el  Modelo de Vistas 4 + 1, ya que este modelo se tata de especificar abstracciones, descomposición y composición del sistema. Para dar a conocer al usuario los requerimientos, funcionalidades que tiene este sistema. 
Como se puede ver en la Figura  se demuestran las cuatro vistas del modelo: vista lógica, vista de desarrollo, vista de proceso y vista física. Ademas de los casos de uso o escenarios, mismo que ilustran la arquitectura usada como una vista mas.

# Modelo Vista 4+1

## Vista de Escenarios

En esta vista se va a representar los casos de uso y va a tener la función de unir y relacionar las otras 4 vistas, con lo que tendremos una coherencia de componentes, clases, paquetes, etc. para realizar cada caso de uso.

## Diagrama de Casos de Uso

Como se refleja en la Figura es el diagrama de casos de uso realizado en UML, en el cual se muestra a manera general la vista del sistema de parqueadero, definido desde la perspectiva del usuario.
![](https://github.com/ketorres10/Sistema-Parqueadero/blob/master/Imagenes/Scenarios.png)
## Vista Lógica 

En esta vista se proporciona la descomposición del sistema en una serie de abstracciones, tomadas del dominio del problema en forma de objetos o clases. Aquí se aplican los principios de abstracción, encapsulamiento y herencia. 
Diagrama de Clases 

En este diagrama hemos descompuesto en Entidades y los Casos de uso, lo cuales estan relacionados, en las clases incluimos los atributos y metodos correspondientes. En los casos de uso definimos los que se ha implementado, como son: Inicial Sesión y Crear Cuenta, Crear Espacio, Eliminar Espacio, Modificar Espacio, Visualizar Espacio.


En la Figura 3 ya se puede identificar los patrones de diseño que hemos considerado importantes debido a sus características, tales como: 
Patrón Estructural 
Decorador: permite extender funcionalidades, si se realiza el alquiler de un espacio va a ser un precio fijo, pero si se le agrega un servicio adicional el precio del alquiler varia.
Patrón de Comportamiento 






