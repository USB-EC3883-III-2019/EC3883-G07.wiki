# TORRES DE COMUNICACIÓN
## HARDWARE
### Componentes a utilizar:
* 1 OpAmp Single Supply LM324 (Unity Gain Bandwith: 1 MHz, SR: 2V/µs)
* 1 Resistencia 1,6kΩ ± 5%
* 2 Resistencias 15kΩ ± 5%
* 2 Resistencias 22kΩ ± 5%
* 4 Capacitores electrolíticos 10µF ± 20%
* 1 Motor paso a paso
* 1 Microcontrolador DemoQE128 
* 1 Compuerta NAND SN74LS08
* 1 diodo infrarrojo 
* 3 Resistencias 100Ω
* 1 Resistencia 5.1KΩ
* 2 Resistencia 10KΩ
* 1 Resistencia 120KΩ
* 1 Transistor 2N3904

En el caso particular de nuestro grupo, se efectuarán 2 torres de comunicación completas por lo que será necesario otro juego completo del listado de materiales anterior. 

### Sensores:
* Sensor de proximidad de ultrasonido SFR04/SFR05
* Detector infrarojo de proximidad (10 a 80 cm) Sharp GP2Y0A21YK
* IR Receiver TSOP 1136

Los circuitos de Adquisición del infrarrojo y el ultrasonido son los mismos usados en el Proyecto A.
#### Circuito Adquisicion Infrarojo
![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto/Circuito%20Adquisicion%20Infrarojo.jpg)
#### Circuito Adquisicion Ultrasonido:
![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto/Circuito%20Adquisicion%20Ultrasonido.jpg)

Por otro lado, ahora será necesario incorporar un led infrarrojo que actuará como emisor de la señal a transmitir. El circuito a utilizar será un simple amplificador con un BJT tal como se puede observar en la siguiente figura:

![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto%20B/Circuito%20Emisor%20IR.jpg)

La resistencia Rx podrá ser variada para aumentar la corriente que circula por el diodo y así ampliar o disminuir su alcance. Siempre la corriente máxima que éste recibe debe ser inferior a 150mA. 
El receptor infrarrojo entrega una señal de salida de 5V, de manera que para poder conectarlo al microcontrolador será necesaria llevarla a un nivel de 3V lo que se puede hacer con una simple resistencia de 120KΩ conectada entre su salida y tierra. 

![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto%20B/Circuito%20Receptor%20IR.jpg)

***
## MICROCONTROLADOR
La labor del microcontrolador en este proyecto es lograr la comunicación a través de infrarrojo entre las distintas torres. Parte de este proceso incluye ubicar el motor en la zona especificada de la siguiente torre, centrar el LED infrarrojo con el sensor infrarrojo, enviar la información a través del LED y recibirla por el sensor. Además, si el microcontrolador se encuentra en modo Maestro, tendrá que recibir el mensaje y recorrido de la computadora, además de reenviar el mensaje final a la computadora, una vez completado el circuito. Esto se ve en mayor detalle en el siguiente diagrama de estados:

![Máquina de estados](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto%20B/M%C3%A1quina%20de%20estados.jpg)

Para realizar esta función existen funciones más simples que se debe cumplir, entre ellas:
### Modular información enviada por LED en el formato en que lo pueda entender el Sensor TSOP1136
Este sensor tiene ciertas particularidades para poder recibir la información enviada por el LED, entre ellas está la necesidad de modular los bytes enviados en una portadora de 36 kHz, que cada símbolo de información o burst contenga al menos 6 ciclos de la portadora y que haya al menos 10 ciclos de espera entre cada burst. Para asegurar la última condición se decidió que cada símbolo duraría 10 ciclos, de manera que los símbolos "0" sirvan de espera entre los símbolos "1". 

![Infrarrojo](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto%20B/Env%C3%ADo%20por%20Infrarrojo.jpg)

Ahora, para modular y enviar la información se hizo uso de dos unidades en el DemoQE, las cuales son indicadas en el diagrama anterior y son:
* PWM: Se utiliza para generar la portadora de 36 kHz al establecer su periodo en 27.7 us con duty cycle del 50%.
* Serial Asíncrono: Éste módulo se encarga de realizar la transmisión de datos, a través de sus puertos Rx y Tx en el cable plano PTC6 y PTC7 respectivamente, de la forma en que se muestra en su versión TTL en el diagrama. Para cubrir la condición de 10 ciclos por símbolo se coloca el baud rate en 3500 baudios (3600 es el caso extremo de 10 ciclos exactos), además de invertir la polaridad de la salida para asegurar que Tx sea cero cuando no se transmite, aunque de igual forma, el sensor infrarrojo invierte la señal recibida.

Una vez se tienen estas dos señales, se modulan ambas al aplicarlas en las entradas de una compuerta AND, la cual realiza una suerte de Modulación de Amplitud cuya salida es la mostrada  al final del diagrama anterior.

### Posicionamiento de motor
Para ubicar el motor en la zona deseada se hace uso de lo definido en el proyecto anterior con ciertas modificaciones. Se mantiene el vector de estados para los valores Q de control del motor y el control de la posición del motor. Sin embargo, en lugar de hacer un barrido de las posiciones constante, se establecen posiciones destino y el motor se detiene una vez la alcanza. Para ello se definen posiciones de interés que se ubican en la mitad de la región o zona destino en un vector que denominaremos "Zonas", como se puede observar en el siguiente diagrama. Además, se define el destino dependiendo de la posición relativa del motor respecto a la zona destino y se repite el ciclo de cambio de posición hasta que el motor se encuentre donde se desea. Lo anterior se puede observar descrito en el siguiente diagrama, el cual incluye los vectores de control de posición del motor, así como un esquema de las zonas de interés del motor y el diagrama de estados con el que se mueve el motor.

![Motor](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto%20B/Movimiento%20motor.jpg)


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