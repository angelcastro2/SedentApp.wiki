Se empleará la geolocalización para realizar una estimación de la longitud de zancada del usuario.

Los pasos para la estimación son:

* Tomar referencia GPS inicial.
* Hacer que el usuario camine por exteriores hasta dar 1000 pasos con el fin de minimizar el error de precisión del GPS en caso de tener pocos satélites disponibles.
* Tomar referencia GPS final.
* Calcular la distancia recorrida.
* Obtener el resultado dividiendo la distancia recorrida entre los pasos dados por el usuario.