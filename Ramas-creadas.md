# Master 
Rama en la cual se lanzarán las versiones finales de nuestro proyecto. En nuestro caso serán 2 versiones (primera y segunda entrega).
# Desarrollo 
Rama principal en la cual se van realizando merge de las distintas funcionalidades que se van desarrollando a lo largo del proyecto para que el resto de personas puedan tener el trabajo actualizado con el trabajo de las otras personas.
# Test
Esta rama la decidimos crear para poder utilizar el tutorial dado en las 3 primeras prácticas, en las cuales estuvimos hablando de la creación del proyecto, la organización y la creación de la base de datos. 
Por lo tanto, creamos esta rama para familiarizarnos con el entorno y entender como funciona todo un poco antes de empezar a realizar el proyecto.
Para la creación del proyecto hicimos uso de Spring boot que corresponde con una extensión de Spring la cual utiliza Maven para gestionar las dependencias y construir el proyecto. La función de Spring boot es simplificar la configuración y la creación de aplicaciones Java.
# Pre-release
Esta rama será en la que haremos merge para probar el código dias antes de la salida final en master. Si detectasemos algún problema, se corregiría en esta misma pero si no ya haríamos merge sobre la de Master indicando que está todo listo para lanzarlo a los usuarios finales.
# Registro-Log in
Desarrollo de la rama en la cual el usuario puede iniciar sesión si tiene una cuenta creada, y según el rol que este tenga le llevará a un menú u otro para poder realizar las funciones que su rol tiene que cumplir. 
En el caso de ser un usuario nuevo, este podrá elegir el tipo de rol que querrá cumplir dentro de la aplicación, es decir, si es un cliente tendrá la capacidad de realizar pedidos y buscar restaurantes; si es un restaurante, tendrá las opciones de crear el restaurante con los respectivos datos, sus menús y a su vez será capaz de modificar esto incluso llegar a eliminarlos, y si es un repartidor, tendrá que rellenar con sus datos los campos correspondientes y tras ello ya podrá realizar la función de recoger un pedido, avisando de que el pedido ya lo ha recogido y cuando este se lo entregue al cliente lo mismo, es decir, avisar de que ya se lo ha entregado al cliente.
# Funcionalidad-BuscarRestaurantes
En esta rama nos centraremos en la funcionalidad de buscar restaurante. En esta funcionalidad el cliente puede seleccionar las distintos restaurantes ofrecidos en el servicio web, implementando una funcionalidad que nos permite marcar restaurantes como favoritos. Una vez seleccionado el restaurante elegido pasaremos a Realizar Pedido, donde se listarán los menús disponibles del restaurante. 
# DarAlta-modificar-menú
# Realizar-Pedido
El cliente seleccionará el menú deseado y un desplegable procederá a mostrar todos los ítems del menú. Estos ítems presentarán su tipo y precio correspondiente, además dispondrán de un botón para poder seleccionarlos como parte de nuestro pedido. Una vez escogidos los ítems deseados se mostrarán en la parte izquierda de nuestra pantalla. En ella se mostrará de nuevo la información de los ítems además de un botón de borrado por si seleccionamos erróneamente uno de los productos. Una vez tengamos el pedido listo pasaremos a realizar el pago. Para ello deberemos ingresar nuestros datos de dirección y el método de pago. Se mostrará por pantalla la suma total del costo de nuestro pedido y podremos confirmar el pago. Una vez confirmado podremos volver al menú principal. Cabe recalcar que en todo momento se dispone de un botón que nos permite regresar al paso anterior. Además implementamos una funcionalidad que nos permite consultar los pedidos realizados mostrándonos una factura con datos del pedido como el id, el estado del pedido o la fecha en la que se ha realizado el mismo.
# Funcionalidades-repartidor
# Organizarcodigo_y_css
