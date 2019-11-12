# TORRES DE COMUNICACIÓN
## HARDWARE


***
## MICROCONTROLADOR
La labor del microcontrolador en este proyecto es lograr la comunicación a través de infrarrojo entre las distintas torres. Parte de este proceso incluye ubicar el motor en la zona especificada de la siguiente torre, centrar el LED infrarrojo con el sensor infrarrojo, enviar la información a través del LED y recibirla por el sensor. Además, si el microcontrolador se encuentra en modo Maestro, tendrá que recibir el mensaje y recorrido de la computadora, además de reenviar el mensaje final a la computadora, una vez completado el circuito. Esto se ve en mayor detalle en el siguiente diagrama de estados:

![Máquina de estados](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto%20B/M%C3%A1quina%20de%20estados.jpg)

Para realizar esta función existen funciones más simples que se debe cumplir, entre ellas:
### Modular información enviada por LED en el formato en que lo pueda entender el Sensor TSOP1136


***
## SOFTWARE
En este proyecto, el software tendrá las siguientes tareas:  
* Seleccionar el modo de funcionamiento de la torre (maestro/esclavo).  
* Realizar el entramado y desentramado del mensaje.
* Permitir al usuario seleccionar la ruta del mensaje.  
* Realizar la codificación contra errores pertinente (Código Hamming, por ejemplo), en caso de ser necesario.  
* Ingresar el mensaje a través de la interfaz.  
* Mostrar el mensaje recibido.  

Para cumplir con todas las tareas asignadas, se usarán las siguientes librerías de Python:

**1. PyQt4:** esta librería nos permitirá realizar la interfaz del programa, en la cual el usuario realizará todas las configuraciones necesarias para el funcionamiento de la torre: modo, mensaje y ruta. Donde también se mostrará el mensaje recibido.  

**2. Numpy:** se usará para realizar el entramado y desentramado del mensaje, el cual tendrá el siguiente formato:
![Protocolo](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto%20B/Protocolo.JPG)  
El cual cuenta con:  
* Un bit que indica el inicio de la trama.  
* El mensaje no puede ser enviado en un byte debido a que el sistema es propenso a posibles errores, ya que se podría trabajar en los límites de funcionamiento de los sensores, consecuencia del método empleado para la comunicación. Esto se evita dividiendo el mensaje en dos bytes, donde los 4 bits más significativos se encuentran en el Byte 0 y el resto en el Byte 1.  
* El mensaje podrá pasar por un máximo de 4 torres y su ruta será indicada por el usuario, quien asignará los valores correspondientes a los bits de **ZX**, los cuales representan la zona a donde debe dirigirse la torre esclava para retransmitir el mensaje. Cada torre posee un total de 6 zonas, por esta razón se usan 3 bits.  
* En caso de entrar en modo esclavo, se le enviará a un flag al microcontrolador para indicarle el modo de funcionamiento.  

**3. Serial:** con esta librería se realizará la comunicación microcontrolador-computadora y viceversa, ya que se usará el protocolo serial RS-232.

**4. Librerías de codificación:** en caso de ser necesario, existen librerías para realizar diversas codificaciones: Hamming, Reed-Solomon, etc. Estas serán usadas dependiendo de la eficiencia del sistema de torres, es decir, de encontrar una gran cantidad de errores en la transmisión de datos.