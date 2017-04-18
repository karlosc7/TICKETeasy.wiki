_**¿Por qué es importante la seguridad en el aula del proyecto?**_

La seguridad en la oficina donde tendremos los equipos y el material es muy importante ya que la entrada de los empleados y de gente externa a la empresa (puede suceder que entren clientes o gente no autorizada ). Debido a esto cada usuario tiene una forma de tratar los equipos, diferentes cuentas y formas de acceso a los equipos. Además puede haber material sensible como software, aplicaciones,  bbdd del proyecto Ticketeasy y se debe cuidar la E/S a Internet. Todo esto es lo más habitual en Ticketeasy y puede haber otro tipo de riesgos que veremos.

_**Normas de empresa para los empleados de Ticketeasy**_ 

1.  Respetar normas básicas en todo momento (no permitir comer, beber o fumar en los espacios donde se encuentran los equipos…). 
1.  Limpieza de los equipos (paños y productos adecuados). 
1.  Sólo acceso de personal autorizado en el CPD. 
1.  Evitar entrar a páginas de Internet poco seguras (el centro puede tener un proxy o utilizar uno externo). 
1.  De cara al usuario de los equipos: Prevención de riesgos laborales (Posición correcta, protector de pantalla, cuidar que los cables estén en buen estado).

_**Seguridad con las contraseñas y datos de Ticketeasy**_

1.  Una de esas técnicas que podemos utilizar es el uso adecuado de contraseñas que estén compuestas por números, mayúsculas, minúsculas y símbolos. 
1.  Mínimo 8 caracteres 
1.  El uso de software de seguridad informática como firewall, proxy… 
1.  Encriptación de los datos. 
![security]( https://1.bp.blogspot.com/-XLan_fHLysw/V4jGGZUTqDI/AAAAAAAAHyk/5qFImljEiSED6MBZ8-DY7JpgtLrkhurjwCLcB/s1600/seguridad_informatica.jpg)

_**Seguridad física**_

1. Control de acceso a la sala CPD y a los departamentos donde trabajamos: Personas y equipos autorizados tendrán llave para entrar a trabajar en cada departamento o sala CPD.
1. Seguridad de equipos y periféricos que utilizaremos en el proyecto. Los servidores, cables y demás hardware a utilizar en el CPD están guardados con llave en los armarios o asegurados con llave en los racks. La sala CPD está videovigilada.
1. Seguridad de la red interna, conexiones y cableado (switches, patch panel, regletas, cables Ethernet, etc.).
1. Extintores antiincendios homologados.
1. Doble filtro para controlar la electricidad del local con dos cuadros.
1. Implementación del SAI.
1. Copias de Seguridad en almacenamiento o soporte físico con los servidores (uso de NAS, Almacenamiento Conectado en Red). * Volcamos las copias de seguridad en un periodo de tiempo al servidor.

_**Seguridad Lógica en Servers Ticketeasy (Ubuntu Server 16.04. Almacenamiento de copias de seguridad)**_

1. Contraseña de login (acceso por todos los equipos).
1. Configuraciones DNS, IP.
1. Comprobación de la disponibilidad del sistema (comprobación de puertos, escuchas... con nmap).
1. Cifrar copias de seguridad y guardarlas.
1. Firewall → squid 3
1. Contraseña de login (acceso por todos los equipos).
1. Comprobar la integridad del sistema con rkhunter.
1. Seguridad Web con ZAP para nuestra página web.
1. Certificado SSL
1. Apache 2
1. Contraseña de login en BBDD (mysql)
1. Permisos FTP (no permitir anónimos).
1. Actualizaciones automáticas.
1. Auditoría de seguridad con Lynis.

![kit](https://www.gestion.org/wp-content/uploads/2012/07/rootkit.jpg)