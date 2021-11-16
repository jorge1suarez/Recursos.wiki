![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-15%20at%204.13.50%20PM.png)

Entregable1. Implementar un análisis OLAP, de los propuestos por el cliente.

Parte1. Describir el proceso que siguió para construir el análisis OLAP seleccionado, incluir los retos que tuvo que afrontar y las decisiones más importantes que tuvo que tomar.

Para el desarrollo se contempló la metodología Kimball, con la definición de los requerimientos del negocio, el modelado dimensional y el desarrollo ETLs. El proceso inicio considerando como requerimiento analítico el comportamiento de vuelos y aeropuertos en Colombia 2010 y 2013, los procesos de negocio tráfico y capacidad de carga aérea en aeropuertos de Colombia y tráfico e infraestructura de aeropuertos. Como retos y decisiones a afrontar fue el diseño del análisis OLAP dados los propuestos por el cliente y el cruce de datos, como llevar a cabo los requerimientos analíticos del tráfico de pasajeros y carga aérea en los aeropuertos de Colombia, con el hecho vuelos, el rol (origen o destino) y las dimensiones aeropuerto, tiempo y geografía, teniendo en cuenta la integridad de las jerarquías dentro de las dimensiones antes de cargar el cubo OLAP y evitar la sobreescritura de atributos. Como decisión importante en cuanto a las dimensiones se considero incluir la geografía dentro de la dimensión aeropuertos, siendo otras opciones tenerla como una dimensión aparte con jerarquía o dimensiones aparte.
 
Para construir el análisis OLAP seleccionado en Visual Studio se conecto a la base de datos, se realizo la configuración de la fuente de datos, configurando las relaciones y seleccionando las tablas de hechos y dimensiones a incluir en la vista. Se crearon campos calculados y se asignaron los atributos a incluir dentro de las tablas de dimensiones. Por último se creo el cubo seleccionando la tabla de hechos y especificando sus medidas.

A continuación esta el diseño del cubo y del modelo estrella. El hechovuelo y la dimensión aeropuerto tiene las relaciones origen y destino. En la dimensión aeropuerto esta la geografía como atributos departamento y municipio.

![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-15%20at%206.48.03%20PM.png)

![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-15%20at%206.56.02%20PM.png)

![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-15%20at%206.55.38%20PM.png)

Parte2. Explicar cómo el resultado del análisis soporta los objetivos de la organización. En este punto debe definir la empresa u organización a la que le está realizando el análisis.

Este tipo de análisis ayudaría por ejemplo a una aerolínea en su proceso comercial, mediante la facilidad y el rendimiento OLAP para generar reportes mediante consultas y visualización de la información almacenada en el cubo. Como ventajas esta la la velocidad, el volumen que se puede analizar y la selección de diferentes perspectivas según el usuario. Teniendo información inmediata para tomar decisiones relacionada a tráfico de pasajeros y capacidad de carga aérea según un periodo de tiempo por geografía y aeropuerto de Colombia.

Parte3. Describir dos decisiones o acciones que puede tomar un analista en el negocio con la información brindada en el análisis implementado.
- Al tener la información de conteo de vuelos por mes, un analista de negocio de una aerolínea podría estudiar las tarifas para promover la venta en las temporadas bajas y aumentar el número de vuelos.

- Con la información de desaprovechamiento podría decidir que tipo de aviones usa según las ruta origen y destino, enviar aviones de menor tamaño según la ocupación y disminuir costos en el desplazamiento de los aviones de mayor tamaño.  

Parte4. Enunciar un nuevo análisis que es posible realizar con el OLAP construido.

- Otro análisis qué es posible realizar es la distribución de vuelos por tipo de avión y las características del aeropuerto como la categoría (internacional, nacional), el ancho y longitud de pista. Esto permite tomar una decisión sobre la elección del tamaño por ruta o necesidad cambio de la infraestructura del aeropuerto.

Entregable2. Crear un cubo OLAP para consumir los datos que va a utilizar en el análisis sobre excel.
El archivo excel donde creó el análisis OLAP.
Backup de la base de datos utilizada.

Salidas de los reportes:

- Análisis del tráfico de pasajeros aéreos en los aeropuertos de Colombia. Esto incluye Número de pasajeros transportados, desaprovechamiento, cantidad de pasajeros entrantes y salientes, entre otros análisis.

![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-15%20at%207.04.02%20PM.png)

- Análisis del tráfico de carga aérea en los aeropuertos de Colombia. Esto incluye carga total transportada, desaprovechamiento, carga entrantes y salientes, entre otros análisis.

![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-15%20at%207.04.52%20PM.png)

- Visualizar la relación entre las características de infraestructura de cada aeropuerto y el número de vuelos.

![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-16%20at%206.38.03%20PM.png)

Relación número de vuelos, tipo equipo y categoría del aeropuerto, también se puede realizar por características como longitud o ancho de pista.

https://github.com/jorge1suarez/Recursos/blob/main/olap2.xlsx

https://github.com/jorge1suarez/Recursos/blob/main/olap4.xlsx

https://github.com/jorge1suarez/Recursos/blob/main/Master2.cub

https://github.com/jorge1suarez/Recursos/blob/main/InfraestructuraVisible.zip

Entregable3. Preparar un video de máximo 5 minutos, para la junta directiva de la empresa donde presente la solución propuesta en esta etapa del proyecto.
Detallar el análisis construido, evidenciando las acciones y decisiones que puede tomar gracias a su uso y el posible beneficio que esto traería para la organización.
Dejar en la sección de la wiki la url del video
Registrar el video en el padlet "Resultados de análisis Grupo X": (recuerde que debe utilizar el padlet del grupo asignado al principio del curso como valor X)

https://uniandes.padlet.org/miadvirtualmde/n8xfi7ygws6ka5u