4. Entregables
Usted debe crear una sección en su wiki, en la cual incluya:

Entregable1. Implementar un análisis OLAP, de los propuestos por el cliente.

Parte1. Describir el proceso que siguió para construir el análisis OLAP seleccionado, incluir los retos que tuvo que afrontar y las decisiones más importantes que tuvo que tomar.

Para el desarrollo se contemplo la metodología Kimball, con la definición de los requerimientos del negocio, el modelado dimensional y el desarrollo ETLs. El proceso inicio considerando como requerimiento analítico el comportamiento de vuelos y aeropuertos en Colombia 2010 y 2013, los procesos de negocio tráfico y capacidad de carga aérea en aeropuertos de Colombia y tráfico e infraestructura de aeropuertos. Como retos a afrontar fue el diseño del análisis OLAP dados los propuestos por el cliente y el cruce de datos, como llevar a cabo los requerimientos analíticos del tráfico de pasajeros y carga aérea en los aeropuertos de Colombia, así como la visualización de la relación entre la infraestructura de aeropuertos y el número de vuelos, dados los datos vuelos 2010 y 2013 y aeropuertos construidos antes del 2013. Como decisión más importante fue la selección de las dimensiones periodo de tiempo, aeropuerto, rol (origen o destino) y la geografía.
 
Para construir el análisis OLAP seleccionado en Visual Studio se conecto a la base de datos, se realizo la configuración de la fuente de datos, configurando las relaciones y seleccionando las tablas de hechos y dimensiones a incluir en la vista. Se crearon campos calculados y se asignaron los atributos a incluir dentro de las tablas de dimensiones. Por último se creo el cubo seleccionando la tabla de hechos y especificando sus medidas.

Parte2. Explicar cómo el resultado del análisis soporta los objetivos de la organización. En este punto debe definir la empresa u organización a la que le está realizando el análisis.
Una empresa facilitar el acceso 

Parte3. Describir dos decisiones o acciones que puede tomar un analista en el negocio con la información brindada en el análisis implementado.

Parte4. Enunciar un nuevo análisis que es posible realizar con el OLAP construido.

Entregable2. Crear un cubo OLAP para consumir los datos que va a utilizar en el análisis sobre excel.
El archivo excel donde creó el análisis OLAP.
Backup de la base de datos utilizada.

Entregable3. Preparar un video de máximo 5 minutos, para la junta directiva de la empresa donde presente la solución propuesta en esta etapa del proyecto.
Detallar el análisis construido, evidenciando las acciones y decisiones que puede tomar gracias a su uso y el posible beneficio que esto traería para la organización.
Dejar en la sección de la wiki la url del video
Registrar el video en el padlet "Resultados de análisis Grupo X": (recuerde que debe utilizar el padlet del grupo asignado al principio del curso como valor X)