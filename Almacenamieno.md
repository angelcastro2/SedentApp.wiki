# Almacenamiento

Las funcionalidades de almacenamiento requeridas son:

* Poder almacenar el registro de pasos por hora en una base de datos SQL.
* Poder almacenar la posición inicial al comienzo de la calibración de pasos.

###  Almacenamiento de registro pasos

La base de datos consiste en una tabla a la que se accede mediante el API de Room y almacena los siguientes datos:

* id: identificador de la tupla
* dia: día de captura
* mes: mes de captura
* ano: año de captura
* hora: hora de captura
* pasos: número de pasos recogidos durante la hora correspondiente


### Almacenamiento de calibración de pasos 

Para la calibración de pasos empleamos las SharedPreferences para guardar el valor inicial.