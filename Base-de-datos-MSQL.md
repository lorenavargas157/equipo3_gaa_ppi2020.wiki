![TRADUCCION](https://github.com/lorenavargas157/equipo3_gaa_ppi2020/blob/master/traduccio.jpg)

# USE bsmwaitvppld2zvczdec;
# DROP TABLE IF EXISTS usuario_destino;
# DROP TABLE IF EXISTS usuario;
# DROP TABLE IF EXISTS tipo_usuario;
# DROP TABLE IF EXISTS rutas;
# DROP TABLE IF EXISTS destino_hotel;
# DROP TABLE IF EXISTS destino_restaurante;
# DROP TABLE IF EXISTS destino;
# DROP TABLE IF EXISTS hotel;
# DROP TABLE IF EXISTS restaurante;
# DROP TABLE IF EXISTS sitios_de_interes;

# CREATE TABLE tipo_usuario(
# id INT UNSIGNED AUTO_INCREMENT UNIQUE,
# nombre VARCHAR(50),
# descripcion VARCHAR (100),    
# PRIMARY KEY (id));

# CREATE TABLE usuario(
# id INT UNSIGNED AUTO_INCREMENT UNIQUE,
# correo VARCHAR(50),
# nombre VARCHAR(50),
# contraseña VARCHAR(50),
# tipo_usuario INT UNSIGNED,
# PRIMARY KEY (id),
# FOREIGN KEY (tipo_usuario) REFERENCES tipo_usuario(id));



# CREATE TABLE destino(
# id INT UNSIGNED AUTO_INCREMENT UNIQUE,
# tiempo FLOAT UNSIGNED,
# nombre VARCHAR (100),    
# PRIMARY KEY (id));

# CREATE TABLE usuario_destino(
# id INT UNSIGNED UNIQUE,
# usuario INT UNSIGNED UNIQUE  ,
# destino INT UNSIGNED UNIQUE ,
# calificacion float ,
# PRIMARY KEY (id),
# FOREIGN KEY (usuario) REFERENCES usuario(id),
# FOREIGN KEY (destino) REFERENCES destino(id));

# CREATE TABLE rutas(
# id INT UNSIGNED AUTO_INCREMENT UNIQUE,
# nombre VARCHAR(50),
# descripcion  TEXT,
# id_destino INT UNSIGNED,
# PRIMARY KEY (id),
# FOREIGN KEY (id_destino) REFERENCES destino(id));

# CREATE TABLE hotel(
# id INT UNSIGNED AUTO_INCREMENT UNIQUE,
# nombre VARCHAR(50),
# descripcion TEXT,
# dirreccion VARCHAR(50),
# PRIMARY KEY (id));

CREATE TABLE destino_hotel(
# hotel INT UNSIGNED UNIQUE,
# destino INT UNSIGNED UNIQUE,
# FOREIGN KEY (hotel) REFERENCES hotel(id),
# FOREIGN KEY (destino) REFERENCES destino(id),
# PRIMARY KEY (hotel,destino));

# CREATE TABLE restaurante(
# id INT UNSIGNED AUTO_INCREMENT UNIQUE,
# nombre VARCHAR(50),
# descripcion TEXT,
# dirreccion VARCHAR(50),
# ubicacion VARCHAR(50),
# PRIMARY KEY (id));

# CREATE TABLE destino_restaurante(
# id INT UNSIGNED AUTO_INCREMENT UNIQUE,
# restaurante INT UNSIGNED UNIQUE,
# destino INT UNSIGNED UNIQUE,
# PRIMARY KEY (id),
# FOREIGN KEY (restaurante) REFERENCES restaurante(id),
# FOREIGN KEY (destino) REFERENCES destino(id));

# CREATE TABLE sitios_de_interes(
# id INT UNSIGNED AUTO_INCREMENT UNIQUE,
# nombre VARCHAR(50),
# descripcion TEXT,
# dirreccion VARCHAR(50),
# ubicacion VARCHAR(50),
# destino INT UNSIGNED UNIQUE,    
# PRIMARY KEY (id),
# FOREIGN KEY (destino) REFERENCES destino(id));