# Introducción
Bienvenido al repositorio de jorge-mendiola-whatsapp en este wiki encontrara todo lo necesario para poder comprender la solucion implementada. A su vez se detallara cuestiones de diseño y desiciones tomadas. 

## Diseño
Dado que se esta considerando realizar un grupo donde los usuarios recibiran alertas cada vez que alguien envie un mensaje se considera desarrollar la solucion utilizando websockets. 

## Compilación
Para la compilacion de esta aplicacion sera necesario previamente tener instalado OpenJDK 11 y maven 3.8.5 luego situarce en la raiz del proyecto y ejecutar el siguiente comando:

`$ mvn clean install`

El cual descargara todas las dependecias necesarias y si todo funciona correctamente se deberia tener una pantalla de exito como la siguiente.

![image](https://user-images.githubusercontent.com/2183911/173189894-654a3e29-7820-4ca7-af12-929bedeaafde.png)

## Ejecución
Para la ejecucion del proyecto se requiere tener liberado el puerto 8080 y ejecutar el siguiente comando:

`$ mvn spring-boot:run`

## Base de Datos
Para el guadado de la informacion se utilizara una base de datos H2 por la facilidad de intaciar y configurar. 
A continuacion se detalla como acceder a la interfaza de la base de datos h2.

URL: localhost:8080/h2-ui

JDBC URL: jdbc:h2:mem:whatsapp

user: sa

password:

![image](https://user-images.githubusercontent.com/2183911/173189531-08ce776f-a794-4cc0-a1ca-e5c85fc8479d.png)

## Diagrama de clases
A continuacion se presenta la primera version del diagrama de clases.

![Whatsapp drawio](https://user-images.githubusercontent.com/2183911/173197174-aea8594b-d508-4290-955b-fe708dfcf590.png)

## Pruebas
Si desea realizar pruebas de los diferentes elementos que componen la solucion ingrese a la siguiente URL:

http://localhost:8080/swagger-ui/index.html

