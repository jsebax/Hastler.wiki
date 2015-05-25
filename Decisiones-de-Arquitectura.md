# Decisiones de Arquitectura

##Decisiones Escalabilidad

 - Se opto por un servidor Amazon para hacer el despliegue del server y de la base de datos data la gran escalabilidad que este nos da por un costo muy bajo. Además de que se puede añadir mayor capacidad a la maquina por un bajo costo gracias a La filosofía de precios de AWS.

- Se opta por utilizar una base de datos MongoDB que ayuda en la compresión de objetos al guardarlos como archivos bson, lo que ayuda a que se pueda guardar más información en un menor espacio.

##Decisiones Autenticidad

 - Se toma el email como atributo clave al momento de autenticar. Dado esto se puede tomar los datos y la información de una persona y enlazarlos a un email único.

##Decisiones Desempeño

 - Se decide utilizar el framework spring para la implementación del servidor. Esto se puede ver como un

##Decisiones Confidencialidad

 - a

##Decisiones Usabilidad

 - a

##Decisiones Disponibilidad

 - a


●	http://www.javahispano.org/portada/2013/5/7/interesante-y-detallada-comparativa-de-rendimiento-de-framew.html
●	http://en.wikipedia.org/wiki/Comparison_of_web_application_frameworks
●	http://zeroturnaround.com/rebellabs/the-curious-coders-java-web-frameworks-comparison-spring-mvc-grails-vaadin-gwt-wicket-play-struts-and-jsf/2/
●	http://www.netmarketshare.com/operating-system-market-share.aspx?qprid=8&qpcustomd=1&qpct=6&qptimeframe=Y
●	http://www.netmarketshare.com/operating-system-market-share.aspx?qprid=9&qpcustomb=1
●	http://www.suratica.es/aplicaciones-moviles-nativas-vs-web-apps/
●	https://geekytheory.com/es-el-momento-de-saltar-a-android-studio/
●	http://www.carlosrobles.com/blog/2014/02/eclipse-o-android-studio/

➔	Plataforma a trabajar: Móvil.
Solo móvil dado que se tendrá como cliente una persona que tiene acceso a un smartphone y se encuentra en cualquier lugar con acceso a internet.

➔	Sistema operativo móvil: Android.
Android es el sistema operativo para móviles más usado según las estadísticas de NetMarketShare.

➔	Integración con redes sociales: No es necesario.
Aun así se puede tener la facilidad de que el usuario se conecte con redes sociales para facilitar el proceso de registro y el de logeo. 


➔	Facilidades a través de Lenguajes.
Algunos de los frameworks de java permiten la auto-generación de código, lo que nos permite crear algunas funcionalidades de manera fácil y rápida.

➔	Limitaciones.
Algunos de los frameworks que facilitan la vida pueden ser difíciles de manejar o requieren mucho tiempo para aprender a usar.
Además de esto, se tiene un tiempo limitado para la entrega de resultados, lo que genera la necesidad de aprender herramientas que sean fáciles de usar y rápidas de aprender.

➔	Uso de Frameworks: Si. 
Entre algunos frameworks que encontramos para la facilidad del aprendizaje y la funcionalidad (rendimiento y herramientas) encontramos por parte del back end (servidor) a spring y a play en Java. Y por la parte del desarrollo de la aplicación móvil encontramos que android studio es de los mejores, sino el mejor.

➔	 Base de datos: NoSQL.
Dado la gran cantidad de búsquedas aproximadas que debemos de hacer en nuestra aplicación, además de la falta de necesidad en el tema de trazabilidad, se decidió que sería una mejor idea trabajar con una base de datos no sql, aunque no hemos tenido experiencia con estas.

➔	 Tipo de Aplicación Móvil: Nativa. 
Ante la necesidad de utilizar el hardware (posible uso del GPS) del dispositivo con mayor eficiencia, se acordó que se haría una aplicación móvil nativa.

