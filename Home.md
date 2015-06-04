# Home
###Welcome to the Hastler wiki!

![](https://github.com/jsebax/Hastler/blob/master/platforms/android/ant-build/res/drawable-xhdpi/icon.png)

#Contexto Del Sistema

###Definición Del Problema (Enunciado)



###Patrón General

***Diagrama***

![](https://lh5.googleusercontent.com/FjjOrSmoXIFb3YWJEIRaIaMnGxrMtmJf7-xvYNJ-Bz6SIZqJt50wOYu080_TEpHfPP7hmEhY=w1886-h849)


***Explicación***

Se utiliza un modelo por capas, dividida en dos partes, una de la app y otra del server, donde se tienen capas de: 

1.APP:

* Vista
* Controladores
* Conexión (middleware)

2.Server:

* Conexión (fachada)
* Lógica de negocio
* Modelo de Datos (Entidades)
* Persistencia de datos


###Tipo Aplicación 

**Diagrama de Entradas y Salidas del Sistema**

![](https://lh5.googleusercontent.com/sij6iZt3QyppkB6W4MqS6ZFrwtXFMQ8uOH66S0rWAz8--oCP0-ZCrBNuU6tXXVDfmxk_zjlgrEomwPc=w912-h801)

***Explicación***

Se tienen varias entradas que alimentan al sistema, estas entradas son dadas en su mayoría por el usuario. Entre ellas encontramos User Data que se refiere a la información con la que la persona se logea en la aplicación, otra información dada por el usuario es Service Information, que se refiere a la información que tiene un servicio para poder ser agregado, además podemos encontrar el Search String, que es la cadena de busqueda con la que se encuentran los diferentes servicios. Entre entradas y salidas de la base de datos al sistema podemos encontrar información de usuarios y sus perfiles, además de información de los servicios. Por otra parte tenemos las salidas directas del sistema las cuales son Profile Data, que se refiere a la información de la persona (Nombre, Apellido, Email, etc.), Services List, que es una lista con los servicios que se están buscando dado un Search String, y Por último Service Data, que se refiere a la información detallada de un servicio.

### [Escenarios](https://github.com/jsebax/Hastler/wiki/Escenarios)

