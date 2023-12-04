# Primera Entrega

## Documento de Plan de Pruebas

El propósito del presente documento es definir un plan inicial de pruebas que se van a ejecutar sobre nuestra aplicación de conversión de archivos. Para esta iteración vamos a hacer pruebas de estrés basados en una configuración inicial de un núcleo de CPU y 512MB de memoria RAM definidos dentro del docker-compose al momento de generar los contenedores, esto nos va a permitir tener un entorno controlado para poder saber cómo se comporta la aplicación con esa configuración bajo un alto nivel de estrés.

### Entorno de Prueba

En la primera iteración de la aplicación vamos a manejar un entorno local donde tenemos una aplicación completamente dockerizada para estandarizar temas de recursos y reducir la latencia además de ser una opción más económica que desplegar en la nube. Debido a que exponemos los puertos de todos los componentes es posible hacer el debugging de cada uno de los componentes accesorios a la aplicación como el redis y la base de datos.

En una versión inicial vamos a limitar los recursos del contenedor a un núcleo de CPU y 512MB de memoria RAM esto para poder controlar el comportamiento con una versión relativamente pequeña.

### Criterios de Aceptación y Escenarios de Prueba

Inicialmente, al ser una primera iteración del plan de pruebas, se esperan medir los resultados en cuatro dimensiones:
1. Tiempo de respuesta por solicitud
2. Cantidad de transacciones concurrentes
3. Tiempo de conversión de los archivos

Considerando nuestras configuraciones iniciales esperamos que el sistema sea capaz de tolerar una carga concurrente de al menos 10 archivos de 10MB cada uno. Respecto a la latencia consideramos que un tiempo de respuesta a cada solicitud inicial de un tiempo no mayor a 3 segundos por solicitud es un valor razonable. Adicionalmente, consideramos que un tiempo no mayor a 3 segundos por cada archivo convertido satisfactoriamente es completamente aceptable. Finalmente, al querer hacer pruebas de estrés relacionadas al tamaño considerando los valores iniciales, estresaremos el sistema con 4 archivos de un tamaño de 100MB concurrentemente, lo cual debería estresar el sistema sin hacerlo colapsar completamente.

Tomando en cuanta lo anterior y utilizando nuestras configuraciones iniciales planeamos iterar la configuración que nos permita tolerar de mejor manera el nivel de carga y dar un mejor tiempo de respuesta.

### Parámetros de Configuración

Para el presente plan de pruebas vamos a utilizar Apache JMeter, una herramienta open source y que cumple perfectamente con las necesidades que tenemos para nuestro proyecto. Nuestro escenario de prueba va a consistir en la aplicación dockerizada corriendo localmente con los recursos que dentro del docker-compose.yaml mencionamos anteriormente. Recordemos que nuestra idea es hacer una prueba de estrés que permita probar los límites de a aplicación para una configuración dada inicialmente e iterar los valores para alcanzar el mejor valor posible.

Para este fin, Apache JMeter consta de una configuración para hacer requests HTTP a una API REST y un componente de listeners que nos va a permitir detallar de mejor manera cómo se comporta cada escenario de prueba.


### Próximos Escenarios de Carga

Considerando el comportamiento esperado del usuario, esperamos poder definir una ruta clara para el usuario. Este es el comportamiento básico esperado:

1. Un usuario se registra
2. Un usuario registrado sube un archivo para ser convertido
3. El usuario tiene acceso al archivo convertido

Podemos ver un ejemplo del flujo en el siguiente diagrama:

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/5f94c538-ab71-4f3b-aff4-d69f7945ce28)

De este flujo podemos definir entonces dos escenarios claros, uno más visible al usuario en la capa web y otro más visible a nivel de infraestructura que tiene que ver con la capa de procesamiento por lotes.

1. Dado un usuario registrado en la plataforma, bajo condiciones normales en las cuales la aplicación no está estresada, al querer consultar un archivo que ya ha sido subido, se desea obtener la URL de descarga del nuevo archivo.

2. Dado un usuario registrado en la plataforma, bajo condiciones de alto estrés en la que una cantidad de 10 usuarios tratan de interactuar concurrentemente con la plataforma, al iniciar sesión y subir un archivo para su conversión, la operación debe ser exitosa pero puede tardar más, esta demora no debe ser mayor a 30 segundos hasta obtener los enlaces de descarga.

## Herramienta para análisis de capacidad

Como se mencionó anteriormente, la herramienta que vamos a usar es Apache JMeter para poder hacer la simulación de un alto nivel de carga y usar su herramienta de listeners para ver la evolución del sistema bajo diferentes escenarios tanto esperados normalmente como aquellos de un nivel inusualmente alto de tráfico.

Del mismo modo, para esta primera iteración vamos a usar un entorno local completamente montado en docker, lo cual nos puede permitir estandarizar las condiciones sin tener que preocuparnos por el sistema operativo o el rendimiento de cada uno de los computadores que usemos para las pruebas. Asimismo, se espera que próximamente puedan hacerse pruebas de estrés sobre una nube pública usando instancias de GCP para hacer el hosting del servicio y otra instancia de AWS para poder ejecutar el llamado y el tráfico.


Si se desea puede encontrar el siguiente archivo con esta misma documentación en formato PDF:


[Propuesta.pdf](https://github.com/naav97/Desarrollo-de-software-en-la-nube/files/13065903/Propuesta.pdf)


# Segunda Entrega

## Introducción

En la presente entrega del documento se plantea hacer la documentación de las pruebas de estrés de la API REST y Batch que fueron planteados en la entrada anterior. Como se ha mencionado anteriormente, el propósito es hacer pruebas que lleven al límite a la aplicación que para efectos de estas pruebas está desplegada en una nube pública de GCP.

Dado que las pruebas van a ejecutarse localmente, tenemos que tener en cuenta la latencia con el servidor, haciendo una prueba sencilla de ping antes de ejecutar nuestras pruebas encontramos una latencia promedio de 79ms con una desviación de 4.8ms que consideramos despreciable para nuestro análisis.

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/447bfef4-4416-46af-aa4f-a55402b72a3f)


## Escenarios Propuestos

Se están tomando para estas pruebas de estrés dos escenarios propuestos anteriormente, uno que evalúa más la API de cara al usuario (para nuestro caso y por sugerencia del tutor escogimos la consulta del GET de una sola tarea para obtener el enlace de descarga de un archivo compartido) y otro que evalúa más la carga por batch mediante la ejecución concurrente de varios archivos de 20MB cada uno con intervalos de 1 segundo entre cada solicitud.

## Resultados

En cuanto a los resultados, medimos 3 dimensiones, el tamaño de los archivos a convertir, que para nuestro escenario fue constante, de 20MB cada uno, constatamos que la calidad de cada uno permanecía en el mismo ratio de calidad (720p). 

En segundo lugar, consideramos la latencia, corrimos 10 requests, cada una con el mismo archivo de 20MB y obtuvimos los siguientes resultados:

| Ejecucion | Tiempo de Respuesta |
|-----------|---------------------|
| 1         | 39384               |
| 2         | 43620               |
| 3         | 43247               |
| 4         | 45346               |
| 5         | 47479               |
| 6         | 48132               |
| 7         | 49890               |
| 8         | 49330               |
| 9         | 49815               |
| 10        | 49697               |

Con un tiempo de respuesta promedio de 46594ms y considerando una latencia inicial con el servidor de 79ms en promedio, podríamos decir 
que tuvimos un tiempo de respuesta promedio de 46515, lo cual es ampliamente superior al tiempo de respuesta esperado inicialmente.

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/00fcfc0b-c376-4299-8dd6-4cc9e546f101)

Es interesante observar en la tabla cómo el tiempo de respuesta va aumentando progresivamente con cada solicitud concurrente, esto debido a que cada vez se van consumiendo más los recursos del worker que hace el batch.

Finalmente, una métrica que observamos y decidimos graficar para nuestro escenario fue el consumo de CPU:

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/7ebebbd8-b033-485a-89d7-c1bc202847d3)

Es bastante curioso cómo el consumo de CPU aumenta vertiginosamente cuando se hacen las solicitudes concurrentes. No deja de ser notable el hecho de que el único componente que realmente ve afectado su rendimiento es el worker, como puede apreciarse en la gráfica, éste ve un aumento que raya con el 100% que, si bien no termina por ahogar la aplicación, sí ralentiza enormemente su rendimiento.


## Análisis de Resultados

Si bien los tiempos de respuesta fueron superados ampliamente, esto es más debido a un desconocimiento y al hecho de que esta fue una aproximación inicial. Teniendo esto en cuenta, los resultados de la prueba los consideramos satisfactorios ya que el sistema soportó de manera mejor a la esperada el proceso de conversión en cuanto a su administración de recursos. El pod no se muere al intentar convertir 10 archivos recurrentes de 10MB cada uno y, si bien toda la carga recae sobre el worker, que ve aumentados a sus límites la CPU y la memoria, realmente aumentan bastante los tiempos de conversión pero la instancia nunca deja realmente de funcionar.

## Conclusiones

La arquitectura propuesta actualmente es capaz de tolerar una concurrencia no tan alta de conversión de archivos ya que no está diseñada para escalar horizontalmente, vemos que el cuello de botella es claramente el worker, en especial en la memoria RAM y CPU ya que la conversión concurrente implica una cantidad de consumo de memoria que realmente no se está pudiendo escalar con el diseño actual.

# Tercera Entrega

## Introducción

En la presente entrega del documento se plantea hacer la documentación de las pruebas de estrés de la API REST que fueron planteados en la entrada anterior. Como se ha mencionado anteriormente, el propósito es hacer pruebas que lleven al límite a la aplicación que para efectos de estas pruebas está desplegada en una nube pública de GCP.

Dado que las pruebas van a ejecutarse localmente, tenemos que tener en cuenta la latencia con el servidor, haciendo una prueba sencilla de ping antes de ejecutar nuestras pruebas encontramos una latencia promedio de 705ms con una desviación de 28ms que consideramos considerable en términos absolutos pero como observaremos a continuación, acaban siendo despreciables en términos porcentuales.

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/19077359-c966-467b-94e7-8b810e836062)


## Escenarios Propuestos

Se están tomando para estas pruebas de estrés un escenario propuesto anteriormente pero ligeramente modificado, dado que esta entrega está más enfocada en la capa de API que en la de batch, proponemos desconectar el worker o componente de batch para poder favorecer una prueba más transparente en la capa de API. En vista de esto, también modificamos el archivo usado para las pruebas anteriores, en este caso decidimos usar un solo archivo de 9.8 MB corriendo de manera indefinida durante 10 minutos esperando para medir tiempos de respuesta y validando el escalamiento horizontal de la aplicación que ya se verá demostrado en el video de sustentación.

## Resultados

En cuanto a los resultados, medimos 3 dimensiones, el tamaño de los archivos a convertir, que para nuestro escenario fue constante, de 9.8MB cada uno, constatamos que la calidad de cada uno permanecía en el mismo ratio de calidad (240p). 

En segundo lugar, consideramos la latencia, corrimos requests durante 10 minutos usando el loop infinito de JMeter, cada una con el mismo archivo de 9.8MB y obtuvimos los siguientes resultados:

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/abe2af03-a06d-4df0-82dc-eb69e7cdb8f7)

Como podemos observar, si bien todas las solicitudes eran exitosas y pudimos comprobar la calidad de los archivos, los tiempos de respuesta escalaron enormemente, acá están tabulados los resultados comparados con los resultados de la entrega anterior (para los primeros 10 llamados en nuestro caso):

| Ejecucion | Tiempo de Respuesta #1 | Tiempo de Respuesta #2 |
|-----------|------------------------|------------------------|
| 1         | 39384                  | 170947                 |
| 2         | 43620                  | 178190                 |
| 3         | 43247                  | 180648                 |
| 4         | 45346                  | 184012                 |
| 5         | 47479                  | 188145                 |
| 6         | 48132                  | 190047                 |
| 7         | 49890                  | 198876                 |
| 8         | 49330                  | 200418                 |
| 9         | 49815                  | 204257                 |
| 10        | 49697                  | 205744                 |
| Promedio  | 46594                  | 190128                 |

## Análisis de Resultados

En este caso de estudio que probamos, en los que en verdad teníamos un objetivo claro y ya estábamos más familiarizados con la arquitectura, obtuvimos unos resultados bastante diferentes a los propuestos inicialmente, adicionalmente encontramos que los recursos se comportaron mucho mejor que en el caso anterior, acá, por el contrario tuvimos problemas para hacer que el componente escalara porque el consumo de CPU nunca subía por encima del 30%.

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/0991623b-b396-438e-9d6f-789086320198)

Sin embargo, los tiempos de respuesta se vieron afectados, quizás por el nuevo diseño de la arquitectura en la que teníamos un bucket de Cloud Storage en lugar de almacenar todo en el mismo servidor, lo cual pudo haber afectado los resultados.

## Conclusiones

Dado que actualmente hacemos uso de la nube de GCP un cuello de botella que encontramos fue relacionado al enrutamiento de las solicitudes. Al hacer las pruebas de estrés, el tiempo de respuesta se fue por los cielos para archivos que normalmente no tardaban un tiempo tan exagerado, al notar que la capa web no presentaba niveles anormalmente altos e incluso nos costó relativamente hacer que escalara horizontalmente, achacamos esta responsabilidad al enrutamiento y a la capa del load balancer, se propone investigar la ejecución de este load balancer para validar si es posible que sea este el cuello de botella.

# Cuarta Entrega

## Introducción

En la presente entrega del documento se plantea hacer la documentación de las pruebas de estrés del worker que fueron planteados en la entrada anterior. Como se ha mencionado anteriormente, el propósito es hacer pruebas que lleven al límite a la aplicación que para efectos de estas pruebas está desplegada en una nube pública de GCP. Esta entrega corresponde a la contraparte de la entrega anterior que solo evaluó la API Rest.

Dado que las pruebas van a ejecutarse localmente, tenemos que tener en cuenta la latencia con el servidor, haciendo una prueba sencilla de ping antes de ejecutar nuestras pruebas encontramos una latencia promedio de 13ms con una desviación de 3ms que consideramos despreciable en términos absolutos y porcentuales.

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/e6224299-e4e1-42db-8294-8356d86b52bd)


## Escenarios Propuestos

Se están tomando para estas pruebas de estrés un escenario propuesto anteriormente pero completando el flujo con todos los servicios conectados, dado que esta entrega está más enfocada en la capa de batch. En vista de esto, reutilizamos el archivo usado para las pruebas anteriores, en este caso decidimos usar un solo archivo de 9.8 MB corriendo de manera indefinida durante 10 minutos esperando para medir tiempos de respuesta y validando el escalamiento horizontal de la aplicación que ya se verá demostrado en el video de sustentación.

Asimismo, una anotación relevante es que ejecutamos la cambiando también el formato de conversión, de .avi en la entrega anterior a .webm en la presente entrega, esto porque en nuestra primera entrega encontramos que este formato carga sustancialmente más a la capa de batch.

## Resultados

En cuanto a los resultados, medimos 3 dimensiones, el tamaño de los archivos a convertir, que para nuestro escenario fue constante, de 9.8MB cada uno, constatamos que la calidad de cada uno permanecía en el mismo ratio de calidad (240p). 

En segundo lugar, consideramos la latencia, corrimos requests durante 10 minutos usando el loop infinito de JMeter, cada una con el mismo archivo de 9.8MB y obtuvimos los siguientes resultados:

![Screenshot 2023-11-19 at 11 14 33 PM](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/b994ecdd-08be-4bb0-b80f-8116102db316)

Como podemos observar, si bien todas las solicitudes eran exitosas y pudimos comprobar la calidad de los archivos, los tiempos de respuesta escalaron ligeramente respecto a la entrega anterior, por lo cual deducimos que es la capa del API Rest la que introduce la mayor parte de esta latencia, pero también que el cambio de una cola por memoria por una de PubSub puede introducir también un incremento ligero en latencia, acá están tabulados los resultados comparados con los resultados de las entregas anteriores (para los primeros 10 llamados en nuestro caso):

| Ejecución | Tiempo de Respuesta #1 | Tiempo de Respuesta #2 | Tiempo de Respuesta #3 |
|-----------|------------------------|------------------------|------------------------|
| 1         | 39384                  | 170947                 | 206921                 |
| 2         | 43620                  | 178190                 | 241229                 |
| 3         | 43247                  | 180648                 | 198372                 |
| 4         | 45346                  | 184012                 | 209965                 |
| 5         | 47479                  | 188145                 | 292295                 |
| 6         | 48132                  | 190047                 | 209440                 |
| 7         | 49890                  | 198876                 | 205838                 |
| 8         | 49330                  | 200418                 | 267852                 |
| 9         | 49815                  | 204257                 | 213970                 |
| 10        | 49697                  | 205744                 | 259250                 |
| Promedio  | 46594                  | 190128                 | 207180.7               |

## Análisis de Resultados

En este caso de estudio que probamos, comprobamos un par de cosas. La primera, como ya mencionamos anteriormente, es que la latencia introducida es principalmente por cómo la API Rest maneja las solicitudes, ya que la diferencia entre la segunda y la tercera entrega fue mucho más sustancial que entre la tercera y esta entrega actual. Asimismo, comprobamos que el cambio de una cola manejada por memoria por una cola manejando el servicio nativo de GCP (Pub/Sub) introduce una latencia que puede ser atribuida a que la cola por memoria tiene una velocidad mayor pero también a que el sistema de Pub/Sub necesita hacer un ack antes de poder dar una respuesta. Finalmente, para este caso fue mucho más fácil hacer que la aplicación escalara, ya que con una configuración del 60%, el sistema empezó a escalar horizontalmente con nuevas instancias, contrario a la entrega anterior en que tuvimos que bajar mucho el threshold de escalamiento para poder comprobar la hipótesis.

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/420398ae-0942-4623-bc2a-6494333dee59)


## Conclusiones

Dado que en esta entrega evaluamos el comportamiento completo de la aplicación, podemos afirmar que el cuello de botella efectivamente está en la capa del API Rest como teorizamos en la entrega anterior, ya que al introducir el batching los tiempos de respuesta se elevaron pero no significativamente. Adicionalmente, comprobamos que el manejo de Pub/Sub introduce una latencia que creemos está relacionada al ack que se hace desde el consumidor de la cola para poder dar una respuesta. Finalmente, pudimos comprobar que el formato multimedia al cual se desea hacer la conversión es bastante relevante ya que, al comparar los formato .avi y .webm, el segundo arrojaba un consumo de CPU significativamente mayor.

# Quinta Entrega

## Introducción

En la presente entrega del documento se plantea hacer la documentación de las pruebas de estrés que fueron planteados en la entrada inicial. Como se ha mencionado anteriormente, el propósito es hacer pruebas que lleven al límite a la aplicación que para efectos de estas pruebas está desplegada en una nube pública de GCP. En esta entrega queremos estudiar cómo se comporta la máquina virtual que esta vez corre sobre Google Cloud Run.

Dado que las pruebas van a ejecutarse localmente, tenemos que tener en cuenta la latencia con el servidor, haciendo una prueba sencilla de ping antes de ejecutar nuestras pruebas encontramos una latencia promedio de 22ms con una desviación de 6ms que consideramos despreciable en términos absolutos y porcentuales.

<img width="549" alt="image" src="https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/2ccd3053-3cd9-4c97-a042-1380da7ec8ea">


## Escenarios Propuestos

Para este caso estamos ejecutando varios llamados concurrentes sobre el servidor usando Apache JMeter usando el endpoint de conversión para poder convertir un archivo en formato .mp4 de 9.8MB de tamaño a formato .avi que encontramos es más fácil y ligero de convertir.

## Resultados

En cuanto a los resultados, medimos 3 dimensiones, el tamaño de los archivos a convertir, que para nuestro escenario fue constante, de 9.8MB cada uno, constatamos que la calidad de cada uno permanecía en el mismo ratio de calidad (240p). 

En segundo lugar, consideramos la latencia, corrimos requests durante 10 minutos usando el loop infinito de JMeter, cada una con el mismo archivo de 9.8MB y obtuvimos los siguientes resultados:

<img width="652" alt="image" src="https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/7797675d-daab-453c-a941-d47c09d30158">

Como podemos observar, si bien todas las solicitudes eran exitosas y pudimos comprobar la calidad de los archivos, los tiempos de respuesta escalaron ligeramente respecto a la entrega anterior, deducimos que en este caso, adicional a usar la arquitectura anterior, que ya tenía una complejidad relacionada al Pub/Sub y la segregación de los servicios, el uso de Google Cloud Run, que es un servicio on-demand, puede añadir un grado de latencia también:

| Ejecución | Tiempo de Respuesta #1 | Tiempo de Respuesta #2 | Tiempo de Respuesta #3 | Tiempo de Respuesta #4 |
|-----------|------------------------|------------------------|------------------------|------------------------|
| 1         | 39384                  | 170947                 | 206921                 | 218605
| 2         | 43620                  | 178190                 | 241229                 | 214218
| 3         | 43247                  | 180648                 | 198372                 | 268256
| 4         | 45346                  | 184012                 | 209965                 | 220521
| 5         | 47479                  | 188145                 | 292295                 | 230623
| 6         | 48132                  | 190047                 | 209440                 | 256543
| 7         | 49890                  | 198876                 | 205838                 | 265458
| 8         | 49330                  | 200418                 | 267852                 | 218064
| 9         | 49815                  | 204257                 | 213970                 | 218331
| 10        | 49697                  | 205744                 | 259250                 | 227301
| Promedio  | 46594                  | 190128                 | 207180.7               | 233791

## Análisis de Resultados

En este caso de estudio que probamos, comprobamos un par de cosas. La primera, como ya mencionamos anteriormente, es que la latencia introducida es principalmente por cómo la API Rest maneja las solicitudes, ya que la diferencia entre la segunda y la tercera entrega fue mucho más sustancial que entre la tercera y esta entrega actual. Asimismo, tras un tiempo de investigación, encontramos que el uso de Google Cloud Run tiene un grado adicional de complejidad y el mismo google tiene [sugerencias](https://cloud.google.com/run/docs/tips/general?hl=es-419#writing_effective_services) para el manejo de éstas, dado que nuestra aplicación no estaba completamente optimizada para este tipo de servicios, puede ser que el rendimiento se viera afectado por ello.

A continuación podemos ver el consumo, latencia y cantidad de solicitudes recibidas por la capa API:

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/486f8db8-37fd-47ab-b44b-0caab06b64f5)

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/f7b0ac92-f107-4081-9117-fa9d45f403a3)

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/b6c95e1e-fd90-4a40-9bbb-d06f06a157bc)

Y a continuación podemos ver el consumo, latencia y cantidad de solicitudes recibidas por la capa de Batch:

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/7a353335-6f8e-41bc-b573-6f7fa2b62602)

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/e713d8d8-d99f-4191-b1d9-5ee2278f7673)

![image](https://github.com/naav97/Desarrollo-de-software-en-la-nube/assets/98429879/fbfe6f3f-1838-4514-9074-6098c0df20ac)



## Conclusiones

Dado que en esta entrega evaluamos el comportamiento completo de la aplicación, podemos afirmar que el cuello de botella efectivamente está en la capa del API Rest como teorizamos en la entrega anterior, ya que al introducir el batching los tiempos de respuesta se elevaron pero no significativamente. Adicionalmente, comprobamos que el uso de Google Cloud Run puede requerir que las aplicaciones sean optimizadas de cierta manera ya que no van a ejecutar de la misma manera que puede hacerlo una aplicación corriendo sobre una máquina virtual tradicional.


