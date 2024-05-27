Para entregar una mejor version del aplicativo se han implementado microoptimizaciones basados en las siguientes categorias:

## Buenas practicas de arquitecura

Se ha implementado la arquitectura MVVM, complementada con un adaptador para el servicio que realiza las solicitudes HTTP al servicio externo de vinilos (__VinilosApiService__). Además, hemos incorporado el patrón _Repository_ para desacoplar las diversas fuentes de información, ya sea servicios externos, caché o bases de datos locales. Esta estructura modular garantiza una organización clara y una gestión eficiente de los datos en la aplicación.

![image](https://github.com/jfcopete/MISW4203-Rabbits-Mobile/assets/140982499/fc69f858-fd32-429a-b770-0a6f28412cf1)



## Caching

Se ha implementado un sistema de almacenamiento en caché para el listado de coleccionistas. Esto significa que la primera vez que el usuario solicita la información de los coleccionistas, se obtiene a través de un servicio HTTP y la respuesta se guarda en la caché. De este modo, cuando el usuario vuelva a acceder al listado de coleccionistas, incluso si está offline, tendrá acceso a la información almacenada en caché, lo que garantiza una experiencia fluida y rápida.

![image](https://github.com/jfcopete/MISW4203-Rabbits-Mobile/assets/140982499/16e1a91b-bea4-4c21-bb4c-ad3f0fb69d83)


## Buenas practicas para el consumo de memoria

Se han implementado corutinas en el manejo de solicitudes asíncronas, dentro del alcance (scope) de la actividad. Esto significa que cuando un usuario accede a una actividad y necesita datos de su ViewModel, se activa una corutina para recuperar los datos correspondientes a esa actividad. Sin embargo, si el usuario abandona la actividad, la corutina se cancela automáticamente, evitando así posibles fugas de memoria.

![image](https://github.com/jfcopete/MISW4203-Rabbits-Mobile/assets/140982499/f41384d9-92ce-49f6-942a-5cc1d722964e)

## Otras Micro-optimizaciones
Descripción de Microoptimizaciones Básicas para Mejorar el Rendimiento y la Memoria en Kotlin

Uso de Variables Inmutables:
Preferimos val sobre var para garantizar que las variables no cambien inesperadamente, lo que permite al compilador realizar optimizaciones adicionales.

Evitar Operaciones Costosas en Bucles:
Calculamos valores constantes fuera de los bucles para evitar operaciones repetitivas y mejorar la eficiencia.

## Buenas practicas para evitar ANRs

La gestión de errores es crucial para controlar excepciones que podrían desencadenar ANRs en nuestra aplicación. Para lograrlo, controlamos cuidadosamente los posibles errores que podrían surgir, como las llamadas a servicios externos. Desde el ViewModel, utilizamos bloques try-catch para manejar estos errores de manera efectiva. Además, hemos implementado una enumeración para validar si el servicio está en proceso de carga o ha generado algún error. Esta estrategia nos permite mantener un control completo sobre la ejecución de nuestra aplicación, garantizando una experiencia fluida y libre de interrupciones para los usuarios.

![image](https://github.com/jfcopete/MISW4203-Rabbits-Mobile/assets/140982499/ce1df6d2-a493-47c8-8811-b64c9037f5d5)

![image](https://github.com/jfcopete/MISW4203-Rabbits-Mobile/assets/140982499/699d4c85-7b11-495c-a882-e194b8a89762)

La respuesta, ya sea exitosa, con error o aún en proceso de carga, se gestiona cuidadosamente y se presenta al usuario de manera clara y amigable.

![image](https://github.com/jfcopete/MISW4203-Rabbits-Mobile/assets/140982499/92cf0c79-041e-49a4-a063-4a5c88965e26)





