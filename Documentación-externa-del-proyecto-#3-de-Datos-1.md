# **Descripción del problema**

Una empresa ha decidido implementar un sistema para contribuir con la solución del problema de disponibilidad de espacios de estacionamiento en su sede central. Para esto, ha iniciado un proyecto que consiste en una aplicación móvil que tiene por fin motivar el Carpooling entre sus empleados y disminuir la cantidad de vehículos en el recinto. Esta aplicación debe permitir que los empleados que cuentan con un vehículo para trasladarse a la empresa indiquen si cuentan con espacios disponibles y que los empleados que requieren transporte registren su requerimiento. Con base en esta información, el sistema debe seleccionar dos opciones:

La aplicación determina cuáles empleados estarán en la ruta para que el empleado-conductor los pueda recoger.
El conductor selecciona los pasajeros que trasladará con base en la información que tiene registrada. El sistema calcula la mejor ruta para pasar por los empleados y llegar a la empresa.
Como parte del proyecto, la empresa ha solicitado la implementación de un prototipo que simule el funcionamiento de la aplicación. Lo anterior tiene por fin validar con los empleados aspectos de usabilidad de la versión final del producto. Este prototipo estará compuesto por los siguientes elementos:

* EmployeeApp: Aplicación móvil para uso de los empleados sin vehículo.
* DriverApp: Aplicación móvil que usan los empleados que tienen vehículos.
* CarpoolingServer: Encargado de gestionar toda la lógica del sistema.
* La comunicación entre los elementos anteriores debe ser utilizando archivos JSON y toda la información que sea almacenada debe ser utilizando archivos XML.

## EmployeeApp:

Esta es una aplicación para dispositivos móviles que utilizan los empleados para activar la opción de carpooling y que algún empleado con vehículo pueda pasar por ellos. Puede ser desarrollada en Android o iOS, queda a criterio de cada grupo. EmployeeApp debe permitir las siguientes funcionalidades:

* Registrarse en el sistema: Se debe permitir el registro de nuevos empleados en el sistema. El registro en la aplicación debe realizarse creando un nuevo perfil. Como parte de la información del perfil, se debe registrar el número de carnet de empleado (supongamos que la empresa asigna un identificador único a cada empleado). También, el empleado debe indicar dónde vive, es decir, seleccionar alguno de los puntos existentes en el mapa.

* Habilitar opción de carpooling: Los empleados que deseen solicitar el servicio de carpooling para que un empleado pase por ellos deben ingresar al sistema y habilitar esta opción. Para habilitar esta opción pueden hacerlo con dos opciones: que pase un amigo o que pase cualquier empleado.

* Mostrar el desplazamiento del conductor asignado: Debe mostrar el tiempo de espera restante y el desplazamiento en tiempo real del chofer en el mapa.

* Calificar a los choferes: Al finalizar cada viaje, la aplicación debe habilitar la opción de calificar al chofer con una puntuación de 1 a 5, donde 5 es el mayor grado de satisfacción.

* Visualizar calificación promedio: Debe permitir visualizar la calificación promedio que ha recibido de los choferes con los que ha realizado viajes.

* Visualizar relaciones de amistad con choferes: La aplicación debe notificar al empleado cuando un chofer lo ha agregado como amigo y permitir visualizar la lista de choferes amigos y la puntuación promedio de cada uno.

## DriverApp:

Esta es una aplicación para dispositivos móviles que utilizan los empleados para obtener la ruta que deben utilizar para trasladarse a la empresa y ajustar su viaje para llevar a otros empleados. Puede ser desarrollada en Android o iOS, queda a criterio de cada grupo. DriverApp debe permitir las siguientes funcionalidades:

* Registrarse en el sistema: Se debe permitir el registro de nuevos empleados choferes en el sistema. Al igual que en EmployeeApp, debe registrarse el identificador de empleado y seleccionar dónde vive.

* Agregar amigos: Se debe permitir que los empleados agreguen amigos para luego poder pasar por ellos cuando se haga un viaje hacia la empresa.

* Mostrar la ruta del viaje para el conductor: Debe mostrar la ruta que debe seguir el empleado y mostrar en tiempo real el desplazamiento del vehículo en el mapa. Al iniciar el viaje, el empleado debe indicar la cantidad de espacios que lleva en el vehículo y, en caso de que lleve espacios disponibles, debe escoger entre dos modalidades: Viajes sin desvíos (el sistema busca en la ruta de viaje a los empleados que puede pasar recogiendo sin alterar la ruta previamente establecida) o Viaje de amigos (el empleado debe seleccionar los amigos que desea pasar recogiendo de la lista previa de amigos que había definido. El sistema calculará la ruta más corta considerando los puntos donde se encuentren los amigos).

* Calcular ETA: Debe mostrar el tiempo estimado para llegar a la empresa.

* Calificar a los empleados: Al finalizar cada viaje, la aplicación debe habilitar la opción de calificar a los empleados con los que compartió el viaje, con una puntuación de 1 a 5, donde 5 es el mayor grado de satisfacción.

* Visualizar calificación promedio: Debe permitir visualizar la calificación promedio que ha recibido de los empleados con los que ha compartido viajes.

* Visualizar relaciones de amistad con empleados: Debe permitir visualizar la lista de empleados amigos y la puntuación promedio de cada uno.

## CarpoolingServer (RESTAPI):

Este es el encargado de gestionar la red de Carpooling, siendo el responsable del manejo de toda la lógica del sistema. Dentro de sus responsabilidades se encuentran:

* Gestionar el mapa del prototipo: Al iniciar el sistema, CarpoolingServer debe crear un mapa con al menos 30 posibles destinos, donde uno de ellos debe identificarse como el recinto de la empresa. De forma aleatoria, el servidor determinará los destinos que tienen vías de comunicación entre ellos y asignará también de forma aleatoria las distancias entre destinos asignando valores de 1 segundo hasta 10 segundos.

* Gestionar los usuarios: Debe permitir el registro de empleados y choferes.

* Gestionar rutas: Debe calcular las rutas más cortas para los dos modos de viaje.

* Top 5: Debe mostrar los 5 empleados con vehículos con más viajes realizados. El ordenamiento debe realizarse por medio de Insertion Sort diseñado por los estudiantes.
