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
4. Tamaño de conversión de archivos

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

1. Dado un usuario registrado en la plataforma, bajo condiciones normales en las cuales la aplicación no está estresada, al iniciar sesión y subir un archivo para su conversión, no debería tardar más de 10 segundos el proceso completo hasta obtener el archivo.

2. Dado un usuario registrado en la plataforma, bajo condiciones de alto estrés en la que una cantidad de 10 usuarios tratan de interactuar concurrentemente con la plataforma, al iniciar sesión y subir un archivo para su conversión, la operación debe ser exitosa pero puede tardar más, esta demora no debe ser mayor a 30 segundos.

## Herramienta para análisis de capacidad

Como se mencionó anteriormente, la herramienta que vamos a usar es Apache JMeter para poder hacer la simulación de un alto nivel de carga y usar su herramienta de listeners para ver la evolución del sistema bajo diferentes escenarios tanto esperados normalmente como aquellos de un nivel inusualmente alto de tráfico.

Del mismo modo, para esta primera iteración vamos a usar un entorno local completamente montado en docker, lo cual nos puede permitir estandarizar las condiciones sin tener que preocuparnos por el sistema operativo o el rendimiento de cada uno de los computadores que usemos para las pruebas. Asimismo, se espera que próximamente puedan hacerse pruebas de estrés sobre una nube pública usando instancias de GCP para hacer el hosting del servicio y otra instancia de AWS para poder ejecutar el llamado y el tráfico.


Si se desea puede encontrar el siguiente archivo con esta misma documentación en formato PDF:


[Propuesta.pdf](https://github.com/naav97/Desarrollo-de-software-en-la-nube/files/13065903/Propuesta.pdf)
