**Hardware**

La idea principal del proyecto es crear un servicio al que puedan acceder una alta cantidad de usuarios sin que el sistema caiga y cumpla con todos los requisitos de seguridad.

1. 	Tener un buen hardware pero sobre todo una buena configuración de apache
1. 	Controlar cuanta RAM consumo en el proceso apache cuando entra un usuario al sistema de venta de entradas.
1. 	Cada conexión consume valores diferentes  Sacar media de las conexiones para obtener un valor.
1. 	Sumar al resto de servicios que están corriendo en el sistema.
1. 	Ejemplo con 8 GB de RAM: (8192-800)/10= 740 conexiones
1. 	Esto sería utópico porque estaríamos consumiendo el 100% de la RAM

_**Servidor encontrado**_

_Servidor DELL para rack PowerEdge R430. Especificaciones:_
Chasis de hasta 4 unidades de disco duro de 3,5" con procesador Intel® Xeon® E5-2603, RAM de 8 GB, unidad SATA de 1 TB a 7200 rpm.

Ampliable con vistas a un futuro:
* 12 ranuras DIMM: Memoria DDR4  
* 10 discos duros de 2,5" de alto nivel
* 2 ranuras PCIe Gen3

