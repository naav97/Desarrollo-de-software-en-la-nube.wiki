# Primera Entrega

## Pruebas Realizadas

Para la presente iteración se hicieron pruebas de estrés que ya fueron detalladas con sus resultados en el documento de [Escenario y Pruebas de Estrés API REST y Batch](https://github.com/naav97/Desarrollo-de-software-en-la-nube/wiki/Escenario-y-Pruebas-de-Estrés-API-REST-y-Batch#segunda-entrega) de esta misma wiki, puede referirse a este documento para más detalles.

Las pruebas que se ejecutaron fueron dos: una orientada a la capa del cliente y otra orientada a la capa del batch. En la primera prueba, se buscaba que un usuario fuera capaz de obtener el enlace de descarga de su archivo previamente cargado. En el segundo caso, se buscaba que, bajo condiciones de estrés, el archivo cargado (de 20MB en nuestro caso) pudiera ser procesado con una mayor dificultad pero aún así dentro de un plazo de tiempo razonable, esto mientras corrían concurrentemente 10 veces la misma tarea con el mismo archivo.

## Consideraciones

Considerando el comportamiento y los resultados obtenidos de la aplicación, se observa que, si bien el sistema de cola permite una comunicación eficiente entre los dos elementos del servicio, podría ser optimizable. Ya que, si bien podemos escalar verticalmente, añadiendo más recursos de memoria RAM que es el recurso que esta tarea necesita más. Es nuestra opinión que la elección más acertada debería ser un sistema de escalamiento horizontal, ya que, al tener la cola de Celery podríamos usar una cola de mensajería que permita balancear la carga solamente entre varias instancias del worker del Batch, de esta forma no tenemos que escalar la API innecesariamente, que a fin de cuentas cumple un rol más cercano a un API Gateway que realmente a algo cercano a trabajo pesado, como sí lo hace el componente de batching.