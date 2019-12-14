Welcome to the Sistema-Parqueadero wiki!

## Descripción General de Módulos 

***
Gestión de Información: Son los conductores los que deben estar informados por ello se les generará diferentes registros de la disponibilidad de los parqueaderos. Para ello no debe existir algún registro del conductor.

Gestión del parqueadero: Es el administrador del parqueo, quien podrá gestionar: la cuenta del parqueadero (crear cuenta), los espacios de parqueo, la gestión de alquiler de espacios, entre otras gestiones como los servicios adicionales que ofrece el parqueadero.

Gestión de cobro: Son las diferentes formas de pago para el que reserva el espacio del parqueadero, tales como: efectivo, tarjeta de crédito, tarjeta de débito y por tarjetas recargables.

## Requisitos funcionales

### Módulo: Gestión de información 

***

FR-001 El conductor podrá consultar la disponibilidad de los parqueaderos


Id. Requerimiento: FR-001
Descripción:Es el proceso que debe realizar el conductor, para estar informado sobre los parqueaderos que tienen espacios disponibles.
Entradas:Parqueaderos registrados, estado del parqueadero. 
Salidas:Todos los parqueaderos disponibles

***


FR-002 El conductor podrá consultar el tiempo de espacios disponibles

Id. Requerimiento:FR-002
Descripción:Es el proceso que debe realizar el conductor, para estar informado del tiempo en el que generalmente se liberan espacios de parqueo.
Entradas:Registro de reservas del parqueadero
Salidas:Informe de tiempo de espacios disponibles

***

FR-003 El conductor podrá consultar el tiempo de espacios no disponibles

Id. Requerimiento:FR-003
Descripción:Es el proceso que debe realizar el conductor, para estar informado acerca del tiempo en el que el parqueadero seleccionado se queda sin espacios disponibles, así este podrá conocer si cuenta con el tiempo necesario para adquirir un espacio.
Entradas:Registro de reservas del parqueadero
Salidas:Informe de tiempo de espacios no disponibles

***
FR-004 El conductor podrá crear reserva de espacio en un parqueadero

Id. Requerimiento: FR-004
Descripción: Es el proceso que debe realizar el conductor, para poder adquirir un espacio en un parqueadero. Cuando se realice la reserva el espacio seleccionado, no podrá aparecer como disponible. Además la reserva tiene una validez de 10 minutos, si no se hace uso de la misma, el estado del espacio pasa a estar disponible.
Entradas: Disponibilidad de parqueadero
Salidas: Reserva de espacio creada, estado del parqueo (disponible/no disponible).

***
FR-005 El conductor podrá modificar reserva 

Id. Requerimiento: FR-005
Descripción: Es el proceso que debe realizar el conductor, para poder modificar cualquier atributo de la reserva.
Entradas: Datos de la reserva a modificar
Salidas: Datos de reserva actualizados en la BD

***
FR-006 El conductor podrá eliminar reserva

Id. Requerimiento: FR-006
Descripción: Es el proceso que debe realizar el conductor, para poder eliminar la reserva creada..
Entradas: Reserva a eliminar
Salidas: Reserva eliminada de la BD

***
FR-007 El conductor podrá visualizar la reserva realizada

Id. Requerimiento: FR-007
Descripción: Es el proceso que debe realizar el conductor, para estar informado de las reservas que ha creado.
Entradas: El conductor debe crear reserva
Salidas: Visualización de la reserva 

***
FR-008 El conductor podrá ingresar el código de la tarjeta 

Id. Requerimiento: FR-008
Descripción: Es el proceso que debe realizar el conductor o la persona que cuente con una tarjeta, con la cual se podrá realizar diferentes actividades de la tarjeta.
Entradas: Código de tarjeta
Salidas: Visualizar estado, visualizar saldo de la tarjeta

***







