# Vistas de Arquitectura

## Vista General del Sistema

### Diagrama

**Diagrama de Entradas y Salidas del Sistema**

![](https://lh6.googleusercontent.com/vh9svo1fu2od4Sm08SfWylJRfgUsHFGHCooHPImCUvr6T8_NSDRaV4QygnQSKH8roVxuPPZVIX3Ls_E=w1886-h825)

***Explicación***

Se tienen varias entradas que alimentan al sistema, estas entradas son dadas en su mayoría por el usuario. Entre ellas encontramos User Data que se refiere a la información con la que la persona se logea en la aplicación, otra información dada por el usuario es Service Information, que se refiere a la información que tiene un servicio para poder ser agregado, además podemos encontrar el Search String, que es la cadena de busqueda con la que se encuentran los diferentes servicios. Entre entradas y salidas de la base de datos al sistema podemos encontrar información de usuarios y sus perfiles, además de información de los servicios. Por otra parte tenemos las salidas directas del sistema las cuales son Profile Data, que se refiere a la información de la persona (Nombre, Apellido, Email, etc.), Services List, que es una lista con los servicios que se están buscando dado un Search String, y Por último Service Data, que se refiere a la información detallada de un servicio.


## Vista Lógica

### Diagramas

**Modelo de Componentes Lógicos**

![](https://lh3.googleusercontent.com/_Q7X5BxmgpBYoLy00mZ4EHngr81k3nOr8CY9lBCGAF4GRASMv1toxKflYMQ7k5hfpTfW-9KZetMbfL4=w1886-h825)

***Explicación***

Se parte el sistema en dos partes importantes, la que tiene que ver con el servidor que se encarga de lógica de negocio y de la parte de persistencia, y la de la app que se encarga de una lógica menos compleja y de la parte de vista en la aplicación.

Dentro de Server se puede encontrar una fachada REST que deja ver los diferentes casos de uso representados como work units. Para la parte de persistencia en el server se decide ser flexibles con la base de datos y utilizar un modelo repository para conectar con la base de datos.

Por otra parte, en la aplicación de cara al usuario se tiene un componente de services que permite la conexión con los servicios REST del servidor al mismo tiempo de hacer más fácil su manejo para los controladores, representados como controllers, que se comuninan con la vista para hacer las diferentes acciones que pide el usuario.


**Diagrama Clases APP**

![](https://github.com/jsebax/Hastler/blob/master/diagramas/DiagramaClasesAPP.png)

***Explicación***

Se tienen tres componentes importantes en la parte de la aplicación de cara al usuario. Estos son Controller, lo que son los controladores de las diferentes vistas. La parte de vista, que contiene los diferentes templates o plantillas para pintar cada uno de los componentes necesarios. Y por último se tiene Services donde se encuentra un componente de conexión al servidor.


**Diagrama Clases Server**

![](https://github.com/jsebax/Hastler/blob/master/diagramas/DiagramaClasesServer.png)

***Explicación***

En la parte del servidor se tienen diferentes componentes, como lo son las entidades (entity), encargadas de modelar los datos; Los repositorios (Repositories), que se encargan de plantear unas interfaces para que se pueda hacer manejo de las mismas funciones independientemente de que base de datos se use. Otro es DataBaseServices que es una implementación de las inrefaces de los repositorios en MongoDB. Además de esto también se tiene Bussness que es los componentes de la lógica de negocio. Y por último se tiene Hastler que con componentes de la fachada REST, con la configuración y filtros necesarios para este servicio.


## Vista Despliegue

### Diagrama

**Diagrama paquetes APP**
![](https://github.com/jsebax/Hastler/blob/master/diagramas/DiagramaPaquetesApp.png)


**Diagrama paquetes Server**
![](https://github.com/jsebax/Hastler/blob/master/diagramas/DiagramaPaquetesServer.png)


### Explicación


### Justificación


## Vista Proceso

### Diagramas

**Diagrama de Secuencia General**

![](https://lh5.googleusercontent.com/zT8NMsxVP4I8_5b3RtNwuR1_6MtdM0wg2ne56AKMo-ODivxKwECkA5WsPtBlwXDk9N0BobRapd1d9Ds=w1886-h825)


**Diagrama de Secuencia de Agregar Servicio**

![](https://lh4.googleusercontent.com/Ci32nlMnL_IJiG4yQuA_MmKUS2zywQP7YnvjLJxH8wjKtttMZCIHJsSGPxLVNS2vWAxxnhaifviAd2A=w1886-h825)


### Explicación


### Justificación


## Vista Física

### Diagrama

**Diagrama Físico Sistema**
![](https://github.com/jsebax/Hastler/blob/master/diagramas/VistaFisica.png)


### Explicación


### Justificación


##[Escenarios](https://github.com/jsebax/Hastler/wiki/Escenarios)