# Maven
Para realizar esto, lo primero que hicimos fue instalar Maven y configurar todo lo necesario para su correcto funcionamiento.
# Versión de Java
La versión de Java que decidimos utilizar es la de Java 23.
# Spring
Utilizamos el Spring Initializer que nos ayudará a crear la estructura del proyecto y el fichero pom.xml.
# Prueba de todo lo instalado
Tras haber instalado todo lo mencionado anteriormente, lo que haremos será crear los web controllers y las plantillas html en este caso las que están
subidas en la plataforma del Campus Virtual, y una vez realizado probamos el funcionamiento de todo primero con el comando "mvn clean install" el cual borra todo los archivos de compilaciones anteriores y compila los archivos actuales terminando de ejecutarlos y empaquetándolos en el tipo de archivo
que nosotros hayamos indicado. Y por último, el comando que usaremos será el de "mvn spring-boot:run" el cual ejecutará el proyecto y para comprobar si funciona tendremos que acceder a nuestro navegador web con la siguiente url: http://localhost:8080.