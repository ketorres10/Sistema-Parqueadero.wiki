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

## Diagrama de Clases 

En este diagrama hemos descompuesto en Entidades y los Casos de uso, lo cuales estan relacionados, en las clases incluimos los atributos y metodos correspondientes. En los casos de uso definimos los que se ha implementado, como son: Inicial Sesión y Crear Cuenta, Crear Espacio, Eliminar Espacio, Modificar Espacio, Visualizar Espacio.

![](https://github.com/ketorres10/Sistema-Parqueadero/blob/master/Imagenes/Logical%20View.jpg)

En la Figura 3 ya se puede identificar los patrones de diseño que hemos considerado importantes debido a sus características, tales como: 
Patrón Estructural 
Decorador: permite extender funcionalidades, si se realiza el alquiler de un espacio va a ser un precio fijo, pero si se le agrega un servicio adicional el precio del alquiler varia.
### Patrón de Comportamiento 
Iterator: este permite acceder a los elementos de una colección.  En este caso los estacionamientos y servicios. Este algoritmo permite acceder a los contenidos de los objetos incluidos sin exponer su estructura.
Patrón Creacional
Factory Method: permite que las subclases decidan qué clase del método aplicar. En este caso, existen múltiples formas de pago, es por ello que el uso de este patrón para facilitar la implementación de cualquier mecanismo de pago.  

## Diagrama de Secuencia

En esta vista se trata de representar una sucesión de interacciones entre las clases o instancia de objetos. En las siguientes Figuras 4, 5, 6, 7, 8 se ilustra el procesamiento descrito en los escenarios de algunos casos de uso.

![](https://github.com/ketorres10/Sistema-Parqueadero/blob/master/Imagenes/SequenceCrearCuenta.jpg)


![](https://github.com/ketorres10/Sistema-Parqueadero/blob/master/Imagenes/SequenceCrearEspacios.jpg)


![](https://github.com/ketorres10/Sistema-Parqueadero/blob/master/Imagenes/SequenceModificarEspacio.jpg)

## Vista de Despliegue

En esta vista se muestra el sistema desde la perspectiva del programador, mostrando como esta dividido el sistema en componentes y las dependencias que hay entre los mismos.
Diagrama de Componentes

Aquí se presenta como un sistema de software ya dividido en componentes, demostrando las dependencias entre estos. 
Aquí se utilizo los principios de componentes: para los componentes de cohesión y acoplamiento de componentes: 
•	Principio de reutilización común: asegurar que las clases de un componente son inseparables. Además, ayuda a no depender de clases que no se utilice.
•	Principio de dependencias estables: evaluar métricas de estabilidad. Fan-in / Fan-out.
•	Principio de estación estable: evaluar medidas de atracción.

![](https://github.com/ketorres10/Sistema-Parqueadero/blob/master/Imagenes/Development%20View.jpg)


Luego de terminar con el diagrama, se evalúa las métricas de abstracción y la inestabilidad obtenidas en cada componente.
Para sacar la abstracción, se utiliza la siguiente ecuación: 
A=  Na/Nc
Na: El número de clases abstractas dentro del componente
Nc: El número de clases dentro del componente
Para sacar la inestabilidad, se utiliza la siguiente ecuación: 
I=  Ce/(Ca+Ce)
De acuerdo con las ecuaciones, obtuvimos como resultado lo siguiente: 

![](https://github.com/ketorres10/Sistema-Parqueadero/blob/master/Imagenes/Tabla.PNG) 

Por lo tanto, se puede observar que cada uno de los componentes está dentro del rango [0, 1] de estabilidad y de abstracción. 
## Vista de Procesos
En esta vista se muestran los procesos que hay en el sistema y la forma en que se comunican estos procesos es decir representa desde la perspectiva de integrador de sistema, el flujo de trabajo. 
## Diagrama de Actividad

En la Figura 9 se ilustra el flujo de trabajo que tiene Crear Cuenta y Crear Espacios, estas se encuentran en el diagrama de casos de uso definidas anteriormente.

![](https://github.com/ketorres10/Sistema-Parqueadero/blob/master/Imagenes/ActivityCrearCuenta.jpg)

![](https://github.com/ketorres10/Sistema-Parqueadero/blob/master/Imagenes/ActivityEspacio.jpg)

# Vista Física 

En esta vista se muestra los componentes físicos del sistema, así como las conexiones entre los componentes que forman parte de la solución (incluyendo los servicios).
## Diagrama de Despliegue 

En este diagrama se ha identificado un principio de dependencias acíclicas, que trata de dividir el entorno en componentes liberables, permite convertir los componentes en unidades de trabajo que pueden ser desarrolladas por un grupo de desarrolladores. Cuando el componente funcione se lo libera para que otros puedan utilizarlo.

![](https://github.com/ketorres10/Sistema-Parqueadero/blob/master/Imagenes/Physical%20View.jpg)

# Modelo de base de datos

Este modelo  representa las entidades utilizadas para la implementacion de Crear Cuenta y de Crear Estacionamiento, se incluye las relaciones y las limitaciones que se determinan como se almacenan los datos.

![](https://github.com/ketorres10/Sistema-Parqueadero/blob/master/Imagenes/MOdelo%20de%20datos.PNG)

