| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | ABCall                                |
| Proyecto      | ABCall                                |
| Elaboración   | Daniel Erazo                          |
| Vista         | Concurrencia                          |
| Modelo        | Concurrencia                          |

<br>

| Tácticas de arquitectura utilizadas para favorecer la latencia |
| ---                                                            |
| Concurrencia                                                   | 


<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo |
| ---                                                                                  |
| Cada instancia de una aplicación será ejecutada como un proceso en el sistema de operativo el cual tendrá disponible un Core para realizar procesamientos. Con el fin de aumentar la cantidad de peticiones que una instancia de una aplicación puede atender en paralelo se crean dos Threads por Core dando la posibilidad de ejecutar más tareas de forma simultánea sacando provecho de toda la unidad de procesamiento asignada.                                                                               |

-------------------

| Version       | 1.0.0                                 |
| ---           | ---                                   |
| Id            | ABCall                                |
| Proyecto      | ABCall                                |
| Elaboración   | Daniel Erazo                          |
| Vista         | Despliegue                            |
| Modelo        | Despliegue                            |
 
<br>

| Tácticas de arquitectura utilizadas para favorecer la latencia |
| ---                                                            |
| Multiples instancias de computación                            | 


<br>

| Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo |
| ---                                                                                  |
| Cada instancia de una aplicación será ejecutada como un proceso en el sistema de operativo el cual tendrá disponible un Core para realizar procesamientos. Con el fin de aumentar la cantidad de peticiones que una instancia de una aplicación puede atender en paralelo se crean dos Threads por Core dando la posibilidad de ejecutar más tareas de forma simultánea sacando provecho de toda la unidad de procesamiento asignada.   

