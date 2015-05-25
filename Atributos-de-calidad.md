# Atributos de calidad
ATRIBUTOS DE CALIDAD

##Escenario #01 (Identificación interna del escenario)

**Descripción:**  Cuando un usuario vaya a ingresar a la aplicación, pueda ingresar usando sus redes sociales, con un tiempo de respuesta máximo de 10 segundos.

**Afecta:**  Desempeño, Autenticidad,  Confidencialidad

###Validación del Escenario

**Origen del Estimulo:**  Usuario

**Estimulo:**  El usuario se conecta a la aplicación con Facebook o Google.

**Entorno:**  Condiciones normales.

**Artefacto:**  Sistema de conexión de la aplicación con Facebook o Google.

**Respuesta:**  Acceso a las funcionalidades de la aplicación.

**Medida de la Respuesta:**  Máximo 10 segundos.

Escenario #02 (Identificación interna del escenario)
Descripción: Cuando el usuario haga una búsqueda, el sistema le mostrará la lista de servicios relacionados con la búsqueda, con un tiempo de respuesta máximo de 20 segundos.
Afecta:	Desempeño
Validación del Escenario
Origen del Estimulo	Usuario
Estimulo	El usuario busca en la aplicación un servicio ofrecido por otro usuario. 
Entorno	Condiciones normales.
Artefacto	Sistema de búsqueda en la base de datos de los servicios.
Respuesta	Lista de servicios relacionados con la búsqueda realizada.
Medida de la Respuesta	Máximo 20 segundos.

Juan Pablo Sanchez

Escenario #03 (Identificación interna del escenario)
Descripción: Cuando un usuario realiza la búsqueda de un servicio en condiciones normales, el sistema debe mostrarle las opciones o servicios más óptimos para él, basándose en su ubicación actual. (con un  tiempo máximo de 30 segundos)
Afecta:	Desempeño
Validación del Escenario
Origen del Estimulo	Usuario
Estimulo	El usuario busca en la aplicación un servicio ofrecido por otro usuario. 
Entorno	Condiciones normales.
Artefacto	Sistema de búsqueda en la base de datos de los servicios basándose en la ubicación actual.
Respuesta	Lista de servicios relacionados con la búsqueda realizada.
Medida de la Respuesta	30 segundos máximos.

Escenario #04 (Identificación interna del escenario)
Descripción: Cuando un usuario selecciona un servicio para ver las especificaciones que éste posee, el sistema debe mostrarle la descripción de quién ofrece el servicio y que especificaciones tiene, como una leve descripción del servicio, con un tiempo de respuesta de 5 segundos.
Afecta:	Desempeño, Usabilidad
Validación del Escenario
Origen del Estimulo	Usuario
Estimulo	El usuario selecciona el servicio del que quiere ver las especificaciones. 
Entorno	Condiciones normales.
Artefacto	Sistema de descripción de servicios
Respuesta	Descripción detallada del servicio seleccionado.
Medida de la Respuesta	5 segundos

Carlos Mateo Restrepo

Escenario #05 (Identificación interna del escenario)
Descripción: Cuando un usuario agregue un servicio en condiciones normales, el cambio debe verse reflejado en la base de datos en el momento que el usuario se conecte a internet, con un tiempo de respuesta de 10 segundos.
Afecta:	Desempeño
Validación del Escenario
Origen del Estimulo	Usuario
Estimulo	El usuario agrega un servicio a ofrecer en la aplicación.
Entorno	Condiciones normales
Artefacto	Sistema de actualización de la base de datos
Respuesta	Mensaje de confirmación al agregar el servicio.
Medida de la Respuesta	10 segundos.



Escenario #06 (Identificación interna del escenario)
Descripción: Cuando un usuario haga login en la aplicación estando conectado a internet, deberá recibir una confirmación de logeo en menos de 30 segundos.
Afecta:	Desempeño, Autenticidad, Confidencialidad.
Validación del Escenario
Origen del Estimulo	Usuario
Estimulo	El usuario se logea en la aplicación. 
Entorno	Condiciones normales.
Artefacto	Sistema de autenticación de usuarios.
Respuesta	Mensaje de confirmación de logeo.
Medida de la Respuesta	Menos de 30 segundos.

Anderson Cano

Escenario #07 (Identificación interna del escenario)
Descripción: Cuando un usuario hace una búsqueda y no se encuentra ninguno en su área, el sistema deberá ampliar la búsqueda y mostrarle sugerencias relacionadas con la búsqueda, con un tiempo de respuesta máximo de 20 segundos.
Afecta:	Desempeño, Usabilidad
Validación del Escenario
Origen del Estimulo	Usuario
Estimulo	El usuario hace una búsqueda de un servicio. 
Entorno	Condiciones normales.
Artefacto	Sistema de búsqueda.
Respuesta	Lista de sugerencias de servicios relacionados con la búsqueda.
Medida de la Respuesta	Máximo de 20 segundos.

Escenario #08 (Identificación interna del escenario)
Descripción: Cuando un usuario califique un servicio, el sistema deberá actualizar la base de datos con la nueva calificación, con un tiempo de actualización de máximo 20 segundos.
Afecta:	Desempeño
Validación del Escenario
Origen del Estimulo	Usuario
Estimulo	El usuario califica un servicio. 
Entorno	Condiciones normales.
Artefacto	Sistema de calificaciones.
Respuesta	Actualizar la base de datos
Medida de la Respuesta	Máximo 20 segundos

Andrés Felipe Tirado

Escenario #09 (Identificación interna del escenario)
Descripción: Cuando un usuario haga una búsqueda de algún servicio, el sistema debe mostrar los servicios vigentes, con un tiempo de respuesta de máximo 20 segundos.
Afecta:	Desempeño
Validación del Escenario
Origen del Estimulo	Usuario
Estimulo	El usuario hace una búsqueda de un servicio en la aplicación.
Entorno	Condiciones normales.
Artefacto	Sistema de búsqueda.
Respuesta	Lista de servicios vigentes.
Medida de la Respuesta	Máximo 20 segundos

Escenario #10 (Identificación interna del escenario)
Descripción: Cuando 100 usuarios hacen una búsqueda al mismo tiempo, el sistema debe soportar la búsqueda sin fallar, con un tiempo de respuesta de máximo de 20 segundos para cada usuario.
Afecta:	Desempeño, Escalabilidad, Disponibilidad
Validación del Escenario
Origen del Estimulo	Usuarios
Estimulo	100 usuarios hacen una búsqueda al tiempo
Entorno	Condiciones normales.
Artefacto	Sistema de búsqueda
Respuesta	Para todos los usuarios, la búsqueda es satisfactoria.
Medida de la Respuesta	Máximo 20 segundos para cada usuario.

ATRIBUTOS DE CALIDAD MÁS RELEVANTES

-	Escalabilidad: Lograr que el sistema soporte una cantidad grande de usuarios solicitando un servicio, por ejemplo haciendo una búsqueda.
-	Autenticidad: Para acceder a los servicios de la aplicación, el usuario debe de registrarse en el sistema.
-	Desempeño: Tener tiempos de respuesta aceptables de las peticiones de los usuarios, para garantizar una buena experiencia de usuario.




REQUISITOS FUNCIONALES MÁS RELEVANTES

-	Agregar servicios: Permite a los usuarios agregar un nuevo servicio a brindar que estará disponible en la aplicación.
-	Búsqueda de servicios: Permite a los usuarios encontrar los servicios que requieran haciendo uso de la geo localización para filtrar los resultados.
