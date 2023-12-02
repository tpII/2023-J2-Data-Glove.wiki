# 2023-J2-Data-Glove wiki

## Septiembre
### 14/09/2023
Se recibieron los materiales:
* WeMos D1 R2
* MPU 6050
* 2 Potenciómetros
* 6 Cables macho-hembra

***

### 18/09/2023
* Se creó el proyecto en PlatformIO
* Prueba del funcionamiento de WeMos D1 R2 a través del programa Blinky.
* Prueba del funcionamiento de MPU6050 con un código de ejemplo.

***

### 22/09/2023
* Investigación acerca de la creación del servidor web
* Investigación sobre el desarrollo de APIs con NodeJS
* Investigación sobre la interfaz gráfica
* Investigación con la librería Three.js para la creación de figuras 3D interactivas

***

### 23/09/2023
* Investigación sobre el MPU, comunicación I2C, filtro de Kalman.
* Investigación sobre Cuaterniones y operaciones entre ellos.
* Investigación de librerías para el manejo de MPU. 

***

### 2/10/2023
* Desarrollo del código para iniciar servidor web y atender peticiones
* Lectura de datos crudos de aceleración y rotación del MPU6050
* Desarrollo de un socket para poder comunicar el servidor web con el objeto 3D (que vivirá en el navegador)
* Elaboración del informe de avance 1

***

### 3/10/2023
* Desarrollo del código para la interfaz gráfica, la cual contiene una figura 3D y muestra los angulos recibidos
* Comunicación entre el server y la interfaz para la recepción de los angulos de rotación mediante WebSocket

***

### 5/10/2023
* Cambios en el codigo de la interfaz grafica, la conversion de los angulos ahora se hace en el server
* Prueba de la webapp utilizando Postman para simular el envio de requests con datos de rotación
* Finalización del informe de avance 1

***

### 12/10/2023
* Planning del desarrollo hasta el segundo informe de avance

***

### 16/10/2023
* Instalación de librería Adafruit_MPU6050 para la lectura de datos del sensor

***

### 19/10/2023
* Analisis de como seguir con el filtro para el MPU (freeRTO, filtro, cuaternion)
* Decisiones de diseño estructural
* Consulta presencial

***

### 21/10/2023
* Inserción del código del filtro 
* Escritura del archivo de cabecera del filtro

***

### 2/11/2023
* Implementación final del filtro
* Primera integración de las partes del proyecto
* Inicio de la escritura del informe de avance 2

***

### 6/11/2023
* Diseño del esquemático para el informe de avance
* Escritura del informe de avance 2

***

### 9/11/2023
* Finalización de la escritura del informe de avance 2

***

### 16/11/2023
* Rediseño de la vista del webserver
* Solución del problema de la conexión wifi. 

***

### 17/11/2023
* Reestructuración del código del Firmware
* Merge a master de la comunicación WiFi

***
### 24/11/2023
* Agregar botón para cambiar escenas
* Cambios en la interfaz gráfica

***
### 28/11/2023
* Empezar escritura del informe final

***
### 1/12/2023
* Corrección de ejes del MPU
* Diseño de la impresión 3D para el Wemos

***
### 2/12/2023
* Correción del memory leak
* Integración del potenciómetro en el sistema
* Diseño de la impresión 3D para el MPU
* Cambio en el evento del potenciómetro de otra figura al ancho de la misma
* Corrección del parámetro Beta del filtro