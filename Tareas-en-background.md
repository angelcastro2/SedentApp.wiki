La aplicación no tendrá activities que realicen tareas en background, solo tendremos un servicio de bases de datos que realice las consultas mediante AsyncTasks y un servicio en segundo plano que registre los movimientos del usuario para el conteo de pasos.

* Servicio de monitorización -> servicio en segundo plano
* Componente de persistencia de datos (base de datos)-> AsyncTask