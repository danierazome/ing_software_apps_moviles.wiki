# Optimizaciones

## Cache Imagenes
Para guardar en cache imagenes traidas de internet se utilizo el **Composable:**  **AsyncImage**

## Mutex
Al momento de cargar listas de albums, coleccionistas y musicos por primera vez la aplicacion hace un llamado http al servidor y cuando este responde la informacion es persistida en memoria utilizando la clase **Mutex**, Cuando la lista de objetos es nuevamente solicitado la app no hará un llamada al servidor sino que utilizara la información en cache, haciendo así mucho mas eficiente el consumo de recursos.
La información en cache estara disponible mientras la app este abierta, al momento de cerrarla esta se borrara 

![image](https://github.com/danierazome/ing_software_apps_moviles/assets/124007154/9e85d076-8e8f-4470-8eb9-ede96daa8bd4)

## Room
Al momento de cargar detalles de una entidad en especifico la aplicación realizará un llamada http al servidor, persistira la información en una base de datos local utilizando **Room** para que en los siguientes llamados la información sea traida del ambiente local permitiendole a la app tener una experiencia fuera de linea en algunos momentos

![image](https://github.com/danierazome/ing_software_apps_moviles/assets/124007154/94083cd9-a088-4e4e-ac7d-f20642f27513)

_Creación de la base de datos_

<br>

![image](https://github.com/danierazome/ing_software_apps_moviles/assets/124007154/c2298250-98f6-456d-85e7-2c5f38753dc2)

_Definición de objetos de la base de datos_

<br>

![image](https://github.com/danierazome/ing_software_apps_moviles/assets/124007154/6c4875d7-9311-41d6-a523-2e2a5c0f8db7)

_Intefaz para acceder a la base de datos_

<br>

## Coroutines
Corutinas son implementadas nivel ViewModel con el fin de ejecutar el proceso de busqueda de información del servidor, base de datos local o cache en un hilo secundario

![image](https://github.com/danierazome/ing_software_apps_moviles/assets/124007154/82c39307-b5b5-441c-99c7-992364600f6d)



<br>

# Perfilamiento

Para realizar el pefilamiento se realizo el siguiente flujo para todas la versiones:

1. Ingresar como visitante
2. Cargar el home
3. Cargar la pantalla de albums
4. Regresar a la pantalla de login
5. Ingresar como coleccionista
6. Cargar el home
7. Cargar la pantalla de albums

## Perfilamiento App V1.0

![image](https://github.com/danierazome/ing_software_apps_moviles/assets/124007154/45709c2e-d05e-45fe-9739-2345fab5d6e2)

## Perfilamiento App V2.0

![image](https://github.com/danierazome/ing_software_apps_moviles/assets/124007154/b5338e7c-c973-433f-bde4-e31eea763a1d)

## Análisis
Se puede observar que en la version 1.0 el consumo de recursos fue alto al momento de cargar el home y albums tanto como para el visitante como para el coleccionista. En la version 2.0 al ingresar como visitante se evidencia el mismo patron que en la version 1.0 presentado un alto consumo de recursos, sin embargo, posteriormente al ingresar como coleccionista el consumo de recursos fue muy bajo debido a que la información fue traida de cache


# Perfilamiento para App V2.0 implementado **Room**
Para realizar el pefilamiento se realizo el siguiente flujo

1. Ingresar como visitante
2. Cargar el home
3. Cargar la pantalla de albums
4. Cargar la pantalla el album 01
5. Cerrar la pantalla del album 01
6. Cargar la pantalla el album 01

Al momento de cargar el album por segunda vez, cuando este es traido del ambiente local la pantalla se rederiza mucho mas rapido y ademas si el disposivo pierde conección a internet el album se carga de igual forma.

![image](https://github.com/danierazome/ing_software_apps_moviles/assets/124007154/fd6a3046-4079-410a-872b-6653fb37eef9)

_Imagen 1_

<br>

Se observa que en el mayor pico de consumo de CPU se da porque hay multiples hilos obteniendo images de internet (Imagen 2) 

![image](https://github.com/danierazome/ing_software_apps_moviles/assets/124007154/45854318-ec23-4764-aa11-94d6d43da524)

_Imagen 2_

<br>



