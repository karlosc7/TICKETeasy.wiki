**Hardware**

La idea principal del proyecto es crear un servicio al que puedan acceder una alta cantidad de usuarios sin que el sistema caiga y cumpla con todos los requisitos de seguridad.

1. 	Tener un buen hardware pero sobre todo una buena configuración de apache
1. 	Controlar cuanta RAM consumo en el proceso apache cuando entra un usuario al sistema de venta de entradas.
1. 	Cada conexión consume valores diferentes. Sacar media de las conexiones para obtener un valor.
1. 	Sumar al resto de servicios que están corriendo en el sistema.
1. 	Ejemplo con 4 GB de RAM: (4096-800)/10= 329 conexiones
1. 	Esto sería utópico porque estaríamos consumiendo el 100% de la RAM y el servidor se caería.

La idea principal del proyecto es optimizar este hardware para ofrecer un buen servicio.

_**Servidores encontrados**_

_Servidor DELL para rack PowerEdge R430. Especificaciones:_
Chasis de hasta 4 unidades de disco duro de 3,5" con procesador Intel® Xeon® E5-2603, RAM de 8 GB, unidad SATA de 1 TB a 7200 rpm.

Ampliable con vistas a un futuro:
* 12 ranuras DIMM: Memoria DDR4  
* 10 discos duros de 2,5" de alto nivel
* 2 ranuras PCIe Gen3

_Servidor DELL Poweredge R230 | Better. Especificaciones:_
Intel® Xeon® E3-1220 v5 3.0GHz, 8M cache, 4C/4T, turbo (80W)
RAM de 4GB UDIMM, 2133MT/s, unidad SATA 1TB 7200 rpm.

Ampliable con vistas a un futuro:
* 4 ranuras DIMM: Memoria DDR4  
* 10 discos duros de 2,5" de alto nivel
* 2 ranuras PCIe Gen3

Precio: 1107€ / 863€

