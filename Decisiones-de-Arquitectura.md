# Decisiones de Arquitectura

##Decisiones Escalabilidad

 - Se opto por un servidor Amazon para hacer el despliegue del server y de la base de datos data la gran escalabilidad que este nos da por un costo muy bajo. Además de que se puede añadir mayor capacidad a la maquina por un bajo costo gracias a La filosofía de precios de AWS.

- Se opta por utilizar una base de datos MongoDB que ayuda en la compresión de objetos al guardarlos como archivos bson, lo que ayuda a que se pueda guardar más información en un menor espacio.

- Se opta por hacer uso de un balanceador de carga con un esquema de direccionamiento round-robin para varios servidores proporcionados por amazon, que se conectan a la misma base de datos.

- Dada la posibilidad de expansión en un momento dado, se tiene en cuenta que la base de datos se puede migrar, para esto se opta por hacr uso de un modelo repository para la fácil migración a una base de datos diferente.

##Decisiones Autenticidad

 - Se toma el email como atributo clave al momento de autenticar. Dado esto se puede tomar los datos y la información de una persona y enlazarlos a un email único.

##Decisiones Desempeño

 - Se decide utilizar el framework spring para la implementación del servidor. Entre algunos frameworks que encontramos para la facilidad del aprendizaje y la funcionalidad (rendimiento y herramientas) encontramos por parte del back end (servidor) a spring en Java.

- Dado la gran cantidad de búsquedas aproximadas que debemos de hacer en nuestra aplicación, además de la falta de necesidad en el tema de trazabilidad, se decidió que sería una mejor idea trabajar con una base de datos no sql como lo es mongo.

- Se decide utilizar angular js para el desarrollo de la aplicación, y de esta manera obtener las ventajas de poder hacer uso de los modulos que proporciona.

##Decisiones Confidencialidad

 - Se opta por mostrar a todos los usuario pocos datos de las personas con las que interactuan, para así mantener al mínimo la cantidad de información que las personas conocen de los demás dentro de la aplicación

##Decisiones Usabilidad

- Se opta por el desarrollo híbrido para cubrir la demanda en android y en aplicaciones web,dado que Android es el sistema operativo para móviles más usado según las estadísticas de NetMarketShare.

- Se opta por utilizar un doble login (propio y facebook) para la facilidad de que el usuario se conecte con redes sociales y agilizar el proceso de registro y el de login. 

- Se utiliza ionic como framework para el mvc.

##Decisiones Disponibilidad

 - Algunos de los frameworks que facilitan la vida pueden ser difíciles de manejar o requieren mucho tiempo para aprender a usar. Además de esto, se tiene un tiempo limitado para la entrega de resultados, lo que genera la necesidad de aprender herramientas que sean fáciles de usar y rápidas de aprender como lo son spring y mongoDB.

##Decisiones Mantenibilidad

- Se decide utilizar la arquitectura por capas para que en caso de que exista algún error o la necesidad de algún cambio obligatorio, solo sea necesario cambiar el nivel en cuestión, sin afectar el correcto funcionamiento del resto del sistema.


## Bibliografía

-	http://www.javahispano.org/portada/2013/5/7/interesante-y-detallada-comparativa-de-rendimiento-de-framew.html
-	http://en.wikipedia.org/wiki/Comparison_of_web_application_frameworks
-	http://zeroturnaround.com/rebellabs/the-curious-coders-java-web-frameworks-comparison-spring-mvc-grails-vaadin-gwt-wicket-play-struts-and-jsf/2/
-	http://www.netmarketshare.com/operating-system-market-share.aspx?qprid=8&qpcustomd=1&qpct=6&qptimeframe=Y
-	http://www.netmarketshare.com/operating-system-market-share.aspx?qprid=9&qpcustomb=1
-	http://www.suratica.es/aplicaciones-moviles-nativas-vs-web-apps/
-	https://geekytheory.com/es-el-momento-de-saltar-a-android-studio/
-	http://www.carlosrobles.com/blog/2014/02/eclipse-o-android-studio/
-       http://www.ecured.cu/index.php/Arquitectura_de_tres_niveles
-       http://geeks.ms/blogs/jkpelaez/archive/2009/05/29/arquitectura-basada-en-capas.aspx
