**Hardware**

La idea principal del proyecto es crear un servicio al que puedan acceder una alta cantidad de usuarios sin que el sistema caiga y cumpla con todos los requisitos de seguridad.

•	Tener un buen hardware pero sobre todo una buena configuración de apache
•	Controlar cuanta RAM consumo en el proceso apache cuando entra un usuario al sistema de venta de entradas.
•	Cada conexión consume valores diferentes  Sacar media de las conexiones para obtener un valor.
•	Sumar al resto de servicios que están corriendo en el sistema.
•	Ejemplo con 8 GB de RAM: (8192-800)/10= 740 conexiones
•	Esto sería utópico porque estaríamos consumiendo el 100% de la RAM

Servidor encontrado

Servidor DELL para rack PowerEdge R430. Especificaciones:
Chasis de hasta 4 unidades de disco duro de 3,5" con procesador Intel® Xeon® E5-2603, RAM de 8 GB, unidad SATA de 1 TB a 7200 rpm.

