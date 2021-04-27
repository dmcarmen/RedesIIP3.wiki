# Práctica 3 - Multimedia
Iris Álvarez y Carmen Díez

## Índice

## Introducción
En este repositorio se ha desarrollado una aplicación de transmisión multimedia que permite enviar video sin audio entre dos usuarios. La información de los usuarios se encuentra en el servidor de descubrimiento [vega.ii.uam.es](vega.ii.uam.es). Los usuarios pueden retransmitir un fichero de video o el video capturado por la webcam. Además, se controla la congestión de la red y se tiene en cuenta la pérdida de paquetes para visualizar adecuadamente la transmisión.

Se emplea la biblioteca appJar para el desarrollo de la GUIs y OpenCV para la captura de vídeo.

Respecto a la documentación, se organiza de la siguiente manera. Primero hablamos de cómo hemos estructurado el código, luego detallamos el desarrollo técnico y por último, exponemos nuestra conclusiones.

## Organización
Hemos dividido el proyecto en archivos según la funcionalidad que tienen. En cada uno de estos archivos definimos una clase distinta para poder acceder a las variables y funciones relacionadas con ellas más fácilemente:

| Archivo | Nombre clase | Funcionalidad |
| ------ | ------ | ------ |
| practica3_client | VideoClient | Main que se encarga de la GUI y la captura de vídeo |
| users | UsersDescubrimiento | Funciones de conexión y obtención de datos del servidor de descubrimiento (DS) |
| control | Control | Funciones de gestión de las conexiones de control TCP entre los usuarios en llamada |
| video | Video | Funciones de gestión de las conexiones UDP para enviar y recibir vídeo |

En general el esquema de funcionamiento de una llamada sería el siguiente:

1. Se inicia el programa (creándose las clases **VideoClient**, **Control** y **UsersDescubrimiento**).
2. El usuario elige entre usar la cámara web o un archivo.
3. Inicia sesión indicando todos sus datos.
4. El usuario escoge un usuario al que llamar.
5. Se abre la conexión de control para llamar.
6. Si coge la llamada empezamos a transmitir y recibir (se crea la clase **Video**).
7. Se puede pausar y reanudar la llamada. Si colgamos se cierra la conexión de **Video** y volvemos al paso 2.

Además, hemos usado las siguientes librerías externas:
- [appJar](http://appjar.info/): GUI del programa.
- [openCV](https://pypi.org/project/opencv-python/): gestionar la captura de vídeo.

## Desarrollo técnico

Detallamos en cada apartado la funcionalidad del cliente y detalles de la implementación.

### Cliente de video

En **practica3_client** nos encargamos de iniciar la GUI y de la captura de vídeo. En la GUI añadimos botones para acceder a distintas funcionalidades. El vídeo de la otra persona aparece en otra ventana cuando empieza la llamada.

Primero, únicamente aparece la opción de elegir entre compartir vídeo o cámara web. En el caso del vídeo hay que indicar el path.
Después, se inica sesión indicando el nombre, la contraseña, la IP y los puertos TCP y UDP. Tras ello, se registra el usuario en el servidor de descubrimiento y se guarda el puerto UDP.

Tras registrarse o iniciar sesión, se puede llamar a otros usuarios. Existen dos opciones: puedes seleccionar un usuario tras listar todos los usuarios en el servidor de descubrimiento o puedes escribir directamente el nick del usuario al que quieras llamar. Una vez en llamada, se puede colgar, pausar y reanudar la llamada. Se emplean flags para realizar esta funcionalidad.

El video se muestra continuamente mediante la función capturaVideo que va mostrando los frames por pantalla. Cuando estamos en llamada también se encarga de enviar el frame al otro usuario.

### Servidor de descubrimiento (DS)
Desde **users.py** accedemos a este servidor para registrarnos u obtener los datos de otros usuarios. Para ello creamos un socket TCP que se conecte al host: [vega.ii.uam.es:8000/](vega.ii.uam.es:8000/). Este socket mantiene la conexión hasta que manda el mensaje **QUIT**.

Los comandos permitidos son los siguientes:  

| Comando | Funcionalidad |
| ------ | ------ |
| REGISTER | Registra o inicia sesión a un usuario, válido por 24 horas |
| QUERY | Obtiene la IP y puerto TCP del usuario buscado |
| LIST_USERS | Lista de todos los usuarios registrados |
| QUIT | Indica el cierre de la conexión |

**REGISTER** se emplea al iniciar sesión al abrir la aplicación. Se necesita indicar el nick, la contraseña, la IP y el puerto TCP.

**QUERY** se usa cuando el usuario ya ha decidido a quién llamar.                                                                                                                                                                                         

**LIST_USERS** muestra los usuarios registrados en el servidor de descubrimiento.
### Comandos de control
En **control.py** abrimos 1 socket TCP para recibir mensajes de control de otros usuarios. Este siempre estará recibiendo mensajes hasta que se cierre la aplicación(función listening). Por otro lado, se creará un sockect para el envío  a otro usuario cuando sea necesario. 

Los comandos que puede recibir y enviar son:

| Comando | Funcionalidad |
| ------ | ------ |
| CALLING | Petición de llamada a otro usuario |
| CALL_HOLD | Indica una pausa de la llamada |
| CALL_RESUME | Indica continuación de la llamada |
| CALL_END | Indica el fin de la llamada |

Las respuestas que puede recibir y enviar tras el comando CALLING son:

| Respuesta | Significado |
| ------ | ------ |
| CALL_ACCEPTED | El usuario ha aceptado la llamada |
| CALL_DENIED | El usuario ha rechazado la llamada |
| CALL_BUSY | El usuario está en una llamada |

Las funciones se dividen en dos grupos: aquellas que envían mensajes y aquellas que realizan las acciones necesarias tras la llegada de un mensaje.

La función `procesa_peticion` se encara de llamar a la función que le corresponde a cada mensaje.

Las llamadas comienza en `calling_handler` y `call_accepted_handler` creando un objeto de Video y cambiando las flags adecuadas.

Las flags que se cambian según el estado en el que nos encontremos son:

- **pause_event**: activada si la llamada está en pausa.
- **flag_en_llamada**: activada si estamos en llamada.

### Gestión del flujo de video

Se trata en **video.py**. Desde este nos encargamos de crear dos conexiones UDP: una para enviar el vídeo y otra para recibirlo. Se inicia al aceptar una llamada. En esta guardamos los frames que vamos recibiendo en una PriorityQueue que ordena los frames según cuál vaya antes o después.

Por un lado tenemos una función para enviar los frames en el formato especificado (con el header especificado). Esta recibe los frames de la función `capturaVideo` del main y los envía. Por otro, tenemos funciones que escuchan y reciben los frames, guardándolos en el buffer circular. En estas realizamos las medidas de descongestión, explicadas en el siguiente apartado. Por último, tenemos una función que reproduce los frames que va recibiendo en el buffer circular y los muestra por pantalla.

Todos estos procesos corren en hilos distintos.

#### Medidas de descongestión y reproducción

Para evitar reproducir frames en desorden y controlar el tiempo de reproducción de los paquetes calculamos el delay de cada uno. De esta manera si llega un paquete más tarde que su tiempo de reproducción no se reproduce. El delay lo actualizamos por cada paquete, pero descartando en el cálculo aquellos que hayan tardado más de 2 segundos. Así evitamos que el delay varíe mucho por unos pocos frames muy retrasados (sólo se queda con los tiempos de retraso más representativos). Hemos escogido este valor porque al hacer las pruebas es el que mejor resultado nos daba. 

También hemos añadido medidas respecto a la resolución:
- **Bajar la resolución** si el **delay es grande**. Lo comprobamos cada 100 frames enviados para que no cambie continuamente.
- **Subir la resolución** si el **delay es muy pequeño**. También lo comprobamos cada 100 frames enviados.

## Conclusiones
### Conclusiones técnicas
La aplicación es una versión sencilla de lo que es una aplicación de retransmisión multimedia, pero trata la base de su creación. Se puede modificar de forma más o menos sencilla pues el código está dividido en módulos. Respecto a las mejores, se puede mejorar la interfaz gráfica, el número de usuarios en llamada y los mecanismos de gestión de la congestión.

### Conclusiones personales
Hemos encontrado demasiado desafiante la práctica considerando el trabajo que tenemos al final del curso y la situación de confinamiento. No ha sido satisfactorio el esfuerzo empleado para los resultados en la práctica y en el aprendizaje.