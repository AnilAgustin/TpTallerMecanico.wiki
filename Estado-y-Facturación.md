# Estado de Ordenes

Al momento de interactuar con Ordenes de trabajo, es fundamental saber el estado en que se encuentra la misma, para poder llevar un control efectivo del funcionamiento del taller mecánico. Es por esto, que se ha decidido agregar estados a las ordenes, los cuales van variando a medida que avanza el trabajo. 

Cuando se crea una orden, automáticamente esta recibe el estado _En Progreso_ , luego el técnico puede cambiar de manera manual el estado de la misma mediante un botón Editar que figura cada Orden. 

Estados por los que puede pasar la Orden:
* En Progreso: un técnico se encuentra trabajando en la orden.
* En Espera: la orden se encuentra pausada por algún motivo especifico. 
* Completada: el técnico ya ha terminado de trabajar en la orden y se encuentra lista para ser facturada.
* Facturada: se ha generado la factura electrónica y ya no se puede modificar la información de la orden.  

Aqui se adjunta el diagrama:

![Captura de pantalla 2023-12-14 161655](https://github.com/AnilAgustin/TpTallerMecanico/assets/142526914/bf8bb4ef-fffe-44ef-a2a7-c10f2e306a6a)

***
# Facturación 

Cuando un técnico termina de trabajar en una orden y el cliente se presenta al local para abonar los servicios, la persona encargada debe cambiar el estado de la orden a _Completada_. Aquí es cuando se habilita un botón _Facturar_, el cual va a permitir la impresión de un documento PDF en donde se detalla el nombre de cliente, fecha de emisión del documento, junto a una tabla donde se aclaran los servicios realizados, la cantidad de cada uno y el importe asociado.

Por último se detallan la suma de los importes de los servicios, el impuesto agregado (porcentaje de impuesto relacionado a la marca del vehículo trabajado, el cual permite realizar el cálculo sobre la suma de los importes de los servicios) y el total de todo que incluye la suma de los servicios con el impuesto agregado. 
Solamente se permitirá facturar cuando existan detalles asociados a la orden, y la misma se encuentra en estado _Completada_

Ejemplo de factura:

***
![factura tp](https://github.com/AnilAgustin/TpTallerMecanico/assets/73183262/846cfd0e-d254-416f-b7bd-c76b630cfcdc)
***
### Captura del funcionamiento
A continuación, a modo de ejemplo se mostrará el momento en donde la orden cambia a estado _Completada_, aparece el botón _Facturar_, se realiza la impresión del documento PDF y se cambia el estado de la Orden a _Facturada_

![video_ordenes](https://github.com/AnilAgustin/TpTallerMecanico/assets/73183262/3fc73e06-dee9-475f-8c2c-9f2b2f4295fa)
