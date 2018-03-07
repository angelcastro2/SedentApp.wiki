## Activities

Tendremos una única activity principal y un conjunto de fragments para cada una de las distintas secciones excepto la de ajustes, que será una activity independiente.

Componentes:

* Inicio
* Actividad
* Objetivos
* Perfil
* Ajustes
* Acerca de
* Servicio de monitorización
* Componente de persistencia de datos

Todas las vistas de la aplicación son lanzadas desde una actividad principal que consta de una barra lateral de navegación  múltiples fragments que se intercambian entre sí.

Inicio y actividad usarán el servicio de monitorización, actividad además podrá usar el componente de persistencia

Objetivos usará el componente de persistencia

El servicio de monitorización usará el componente de persistencia 

## Estados de las activities

Que cada uno ponga su activity y lo que puede tener de especial


### Inicio

El componente de inicio posee un único estado, en el cual se cargan los datos actuales de conteo de pasos, peso, distancia recorrida y tiempo de inactividad al iniciar la activity y se muestra al usuario.

### Actividad 

Al inicio se cargarán los datos de la gráfica por defecto, y el resto será cargado mediante diferentes interacciones con la gráfica. No habrá ninguna otra interacción especial en cuanto a los estados.
###  Objetivos

Al inicio se cargarán los datos y no habrá ninguna otra interacción especial en cuanto a los estados.
### Perfil

Al inicio se cargarán los datos y no habrá ninguna otra interacción especial en cuanto a los estados.
### Ajustes

Permite seleccionar entre los ajustes de los temporizadores y las notificaciones
### Notificaciones

Permite configurar las alarmas generadas por la aplicación
Temporizadores
Se utiliza para determinar el tiempo que el usuario está en actividad o inactividad	
### Acerca de

No hay interacciones especiales en cuanto a los estados



