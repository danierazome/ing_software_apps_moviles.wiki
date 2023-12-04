# Aplicación Bajo Pruebas 

## Descripción Aplicativo

**Nombre Aplicación:** Vinilos  

**Versión:** 1.0 

**Descripción:**  

Vinilos es una aplicación que proporciona al coleccionista aficionado la posibilidad de adquirir discos de vinilo nuevos o usados, ya sea mediante compra o intercambio. 

Se espera que por medio de este sistema los usuarios visitantes y los coleccionistas puedan conocer los vinilos disponibles. Por cada uno, la información de los músicos, las canciones y, para los artistas, los premios que el artista ha recibido (si es que tiene alguno). Adicionalmente, un coleccionista debe poder comprar, vender o intercambiar álbumes. 

<br>

## Funcionalidades Core: 

* Selección de usuario 

* Cargar Home visitante 

* Cargar Home coleccionista 

* Consultar catálogo de álbumes 

<br>

## Funciones Priorizadas 

* Selección de usuario 

* Cargar Home visitante 

* Cargar Home coleccionista 

* Consultar catálogo de álbumes 

<br>

## Diagrama de Arquitectura: 

[Diagrama de arquitectura](https://github.com/danierazome/ing_software_apps_moviles/wiki/Arquitectura) 

<br>

## Diagrama de Contexto: 

[Diagrama de contexto](https://github.com/danierazome/ing_software_apps_moviles/wiki/Arquitectura) 

<br>

## Modelo de Datos: 

[Modelo de datos](https://github.com/danierazome/ing_software_apps_moviles/wiki/Arquitectura) 

<br>

## Modelo de GUI: 

[Modelo de GUI](https://github.com/danierazome/ing_software_apps_moviles/wiki/Arquitectura)

<br>

# Contexto de la estrategia de pruebas 

## Objetivos: 

1. Validar requerimientos funcionales de las funciones Core priorizadas 

2. Validar resultados esperados de las funcionalidades Core priorizadas dado un Oráculo positivo 

3. Validar el correcto funcionamiento de las funcionalidades Core priorizadas al momento de traer información del Backend y cargarla al UI 

4. Detección de la mayor cantidad de defectos de la aplicación para las funcionalidades Core priorizadas 

<br>

## Duración de la iteración de pruebas: 
La iteración de las pruebas se hará en 1 semana 

<br>

### Semana 1

| Fecha | Inicio Pruebas | Fin Pruebas |
| -- | -- | -- |
| 04/11/2023 | 10:00 | 14:00 |
| 05/11/2023 | 10:00 | 12:00 |
| 05/11/2023 | 12:00 | 18:00 |

<br>

## Presupuesto de pruebas:  

0 

<br>

## Recursos Humanos 

Se cuenta con cuatro ingenieros senior con una disponibilidad de 3 horas cada uno: 

| Nombre | `Johan Daniel Erazo Mellizo` |
| -- | -- |
|Cargo | Tester Senior |
|Experiencia |  |
|1. | Conocimiento en Kotlin, Android, Jetpack |
|2. | Diseño y ejecución de pruebas manuales en aplicaciones nativas Android |
|3. | Diseño y ejecución de pruebas automatizadas de E2E con Espresso en aplicaciones nativas Android |
|Disponibilidad | 3 horas |

| Nombre | `Juan Pablo Rodríguez Morales` |
| -- | -- |
|Cargo | Desarrollador Senior |
|Experiencia |  |
|1. | Conocimiento en Kotlin y programación web |
|2. | Diseño y desarrollo de aplicaciones móviles y web |
|3. | Diseño y ejecución de pruebas unitarias para dispositivos móviles |
|Disponibilidad | 3 horas |

| Nombre | `Néstor Andrés Rodríguez García` |
| -- | -- |
|Cargo | Tester |
|Experiencia |  |
|1. | Conocimiento en Kotlin, Android, Jetpack |
|2. | Diseño y ejecución de pruebas manuales en Android |
|3. | Diseño y ejecución de pruebas automatizadas de E2E con Espresso en aplicaciones Android |
|Disponibilidad | 3 horas |


<br>

## Recursos Computacionales 

|Recurso | Ubicación | SO | Procesador | Ram | disponibilidad hrs/d |
| -- | -- | -- | -- | -- | -- |
| Maquina | Local | Linux-Ubuntu | Intel I3 – 10 gen | 8gb | 2 |
| Maquina | Local  | MacOS  | M1 |  16gb | 2 |
|  |   |   |   |   |  |
|  |   |   |   |   |  |

<br>

## Dispositivos móviles 

| Recurso | Software | Procesador | Ram | disponibilidad hrs/d |
| -- | -- | -- | -- | -- |
| Mobile | Android 11 | Unisoc T700 | 4gb | 2 |
|  |   |   |   |  |
|  |   |   |   |  |
|  |   |   |   |  |  

<br>

## Recursos Económicos para la contratación de servicios/personal: 

No se cuentan con recursos para contratación de recurso humano 

<br>

## TNT (Técnicas, Niveles y Tipos) de pruebas: 

| Nivel | Tipo | Técnica | Objetivo |
| -- | -- | -- | -- |
| Unidad | Funcional | Diseño y ejecución de pruebas unitarias | Objetivos 1,2,3 y 4 |
| Sistema | Funcional | Diseño y ejecución de pruebas automatizadas de E2E con Espresso | Objetivos 1,2,3 y 4 |
| Aceptación | Funcional | Diseño y ejecución de pruebas manuales | Objetivos 1,2,3 y 4 |

<br>

## Distribución de Esfuerzo 

### Semana 1

| Fecha | Inicio Pruebas | Fin Pruebas | Testers | Hrs/Testers | Recurso computacional | Actividades |
| -- | -- | -- | -- | -- | -- | --  |
| 04/11/2023 | 10:00 | 14:00 | 4 | 4 | 4 dispositivos | Diseño y ejecución de pruebas unitarias |
| 05/11/2023 | 10:00 | 12:00 | 4 | 2 | 4 dispositivos | Diseño y ejecución de pruebas manuales |
| 05/11/2023 | 12:00 | 16:00 | 4 | 6 | 4 dispositivos | Diseño y ejecución de pruebas automatizadas de E2E con Espresso |

<br>

# Escenarios de prueba

<br>

## Escenario 1 

**Descripción:** Ingresar a la aplicación como invitado 

**Oráculo:** Positivo 

**Resultado esperado:** El usuario al ingresar al aplicativo como visitante podrá visualizar el home de visitante 

**Pasos:**  

1. Abrir el aplicativo 

2. Tap en el botón “SOY UN VISITANTE”  

**Evidenvias**
1. [VIDEO](https://drive.google.com/file/d/1FYW2rbBGxMuAx6rhxd-UIH7s4Ax1Jgyo/view?usp=sharing)

<br>

## Escenario 2 

**Descripción:** Ingresar a la aplicación como coleccionista 

**Oráculo:** Positivo 

**Resultado esperado:** El usuario al ingresar al aplicativo como visitante podrá visualizar el home de coleccionista 

**Pasos:  **

1. Abrir el aplicativo 

2. Tap en el botón “SOY UN COLECCIONISTA” 

**Evidenvias**
1. [VIDEO](https://drive.google.com/file/d/1FYW2rbBGxMuAx6rhxd-UIH7s4Ax1Jgyo/view?usp=sharing)

<br>
 
## Escenario 3 

**Descripción:** Cambiar usuario de visitante a coleccionista 

**Oráculo:** Positivo 

**Resultado esperado:** El usuario al ingresar al aplicativo como visitante podrá volver a la pantalla de Login y podrá ingresar como coleccionista 

**Pasos:** 

1. Abrir el aplicativo 

2. Tap en el botón “SOY UN VISITANTE” 

3. Tap en el boton back del dispositivo 

4. Tap en el botón “SOY UN COLECCIONISTA” 

**Evidenvias**
1. [VIDEO](https://drive.google.com/file/d/1FYW2rbBGxMuAx6rhxd-UIH7s4Ax1Jgyo/view?usp=sharing)

<br> 

## Escenario 4 

**Descripción:** Cambiar usuario de coleccionista a visitante 

**Oráculo:** Positivo 

**Resultado esperado:** El usuario al ingresar al aplicativo como coleccionista podrá volver a la pantalla de Login y podrá ingresar como visitante 

**Pasos:** 

1. Abrir el aplicativo 

2. Tap en el botón “SOY UN COLECCIONISTA” 

3. Tap en el botón back del dispositivo 

4. Tap en el botón “SOY UN VISITANTE” 

**Evidenvias**
1. [VIDEO](https://drive.google.com/file/d/1FYW2rbBGxMuAx6rhxd-UIH7s4Ax1Jgyo/view?usp=sharing)

## Escenario 5

**Descripción:** Ingresar como usuario de tipo visitante y acceder a la pestaña de Artistas. 

**Oráculo:** Positivo 

**Resultado esperado:** El usuario al ingresar al aplicativo como Visitante podrá ingresar a la pestaña Artistas y se mostrara el contenido de la pestaña.

**Pasos:** 

1. Abrir el aplicativo 

2. Tap en el botón “SOY UN VISITANTE” 

3. Tap en el "Artists" 

4. Validar contenido de la vista.


## Escenario 6

**Descripción:** Ingresar como usuario de tipo visitante y acceder al ménu Albums. 

**Oráculo:** Positivo 

**Resultado esperado:** El usuario al ingresar al aplicativo como Visitante podrá ingresar al ménu de albums y podrá visualizar al menos un album.

**Pasos:** 

1. Abrir el aplicativo 

2. Tap en el botón “SOY UN VISITANTE” 

3. Tap en "Albums" 

4. Validar la presencia de un album.


## Escenario 7

**Descripción:** Ingresar como usuario de tipo coleccionista y acceder al ménu Albums. 

**Oráculo:** Positivo 

**Resultado esperado:** El usuario al ingresar al aplicativo como Coleccionista podrá ingresar al ménu de albums y podrá visualizar al menos un album.

**Pasos:** 

1. Abrir el aplicativo 

2. Tap en el botón “SOY UN COLECCIONISTA” 

3. Tap en "Albums" 

4. Validar la presencia de un album.


## Escenario 8

**Descripción:** Ingresar como usuario de tipo coleccionista y acceder al ménu Prize. 

**Oráculo:** Positivo 

**Resultado esperado:** El usuario al ingresar al aplicativo como Coleccionista podrá ingresar al ménu de Prize y podrá ingresar valores a los campos: Nombre, Descripción y organización.

**Pasos:** 

1. Abrir el aplicativo 

2. Tap en el botón “SOY UN COLECCIONISTA” 

3. Tap en "Prize" 

4. Ingresar valores a los campos: Nombre, Descripción y organización


<br>

### Pruebas automatizadas

**Los scripts se pueden encontrar en el codigo fuente en la carpeta androidTest**

![Screenshot_20231105_235220](https://github.com/danierazome/ing_software_apps_moviles/assets/124007154/be03bc8e-94f7-471e-b268-1935f1545a8b)

<br>

# Pruebas  Manuales: Iteración 2

https://github.com/danierazome/ing_software_apps_moviles/assets/124007154/c61937a4-7015-4e78-b668-c459f5d47c35

# Pruebas  Manuales: Iteración 3

https://github.com/danierazome/ing_software_apps_moviles/assets/124007154/22121ac4-2688-4fc0-9d1e-8351df833cd2












