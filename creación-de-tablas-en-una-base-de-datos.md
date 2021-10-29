**1.Modelo dimensional**

**2.Scripts de creación de las tablas**

CREATE TABLE vuelos(
    id INT, 
	ano INT,
    mes INT, 
    origen VARCHAR(255),
    destino VARCHAR(255),
	tipo_equipo VARCHAR(255),
	trafico VARCHAR(255),
	tipo_operacion VARCHAR(255),
	empresa VARCHAR(255),
	vuelos DOUBLE PRECISION, 
	sillas INT,
	pasajeros INT, 
	carga_ofrecida DOUBLE PRECISION,
	carga_bordo DOUBLE PRECISION,
	PRIMARY KEY(id)
);

CREATE TABLE aeropuertos(
	sigla VARCHAR(255),
	iata VARCHAR(255),
	nombre VARCHAR(255),
	municipio VARCHAR(255),
	departamento VARCHAR(255),
	categoria VARCHAR(255),
	latitud DOUBLE PRECISION,
	longitud DOUBLE PRECISION,
	explotador VARCHAR(255),
	longitud_pista DOUBLE PRECISION,
	ancho_pista DOUBLE PRECISION,
	pbmo DOUBLE PRECISION,
	elevacion DOUBLE PRECISION,
	fecha_construccion DATETIME,
	clase VARCHAR(255),
	tipo VARCHAR(255),
	numero_vuelos_origen DOUBLE PRECISION,
	gcd_departamento INT,
	gdc_municipio INT,
	PRIMARY KEY(sigla)
);

CREATE TABLE registrovuelosaeropuertos (
    iata VARCHAR(255),
	id_vuelo INT,
	pasajeros INT, 
	carga_bordo DOUBLE PRECISION,
	ano INT,
	mes INT,
	departamento VARCHAR(255),
	trafico VARCHAR(255),
	sillas INT, 
	carga_ofrecida DOUBLE PRECISION,
	PRIMARY KEY(iata),
	FOREIGN KEY (iata) REFERENCES aeropuertos(sigla),
	FOREIGN KEY (id_vuelo) REFERENCES vuelos(id),

);

**3.Scripts de inserción de datos en las tablas**

BULK INSERT vuelos
FROM 'C:\Users\j.suarez1\Desktop\vuelos.csv'
WITH(
	FIELDTERMINATOR=',',
	ROWTERMINATOR='0x0a',
	TABLOCK
);

BULK INSERT aeropuertos
FROM 'C:\Users\j.suarez1\Desktop\aeropuertos.csv'
WITH(
	FIELDTERMINATOR=',',
	ROWTERMINATOR='0x0a',
	TABLOCK
);