## Hardware
### Componentes a utilizar:
* 1 OpAmp Single Supply LM324 (Unity Gain Bandwith: 1 MHz, SR: 2V/µs)
* 1 Resistencia 1,6kΩ ± 5%
* 2 Resistencias 15kΩ ± 5%
* 2 Resistencias 22kΩ ± 5%
* 4 Capacitores electrolíticos 10µF ± 20%

### Sensores:
* Sensor de proximidad de ultrasonido SFR04/SFR05
* Detector infrarojo de proximidad (10 a 80 cm) Sharp GP2Y0A21YK

### Circuitos:
Básicamente vamos a necesitar los circuitos de adquisición de los dos sensores a utilizar

#### Circuito Adquisicion Infrarojo
Este circuito de adquisición consiste de tres partes, en primer lugar un filtro RC pasa-alto con una frecuencia de corte de 10Hz seguido de un seguidor de voltaje para ajustar la impedancia y finalmente un divisor de voltaje para asegurar que la señal que llega al micro no pase de 3V (ya que el sensor puede entregar señales de salida en un rango superior a dicho valor)
![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto/Circuito%20Adquisicion%20Infrarojo.jpg)
#### Circuito Adquisicion Ultrasonido:
Como la salida de este sensor es una señal digital, lo único que se necesita es asegurar que la señal que llega al microcontrolador no pase de 3V por lo que bastará con un simple divior de voltaje. 
![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto/Circuito%20Adquisicion%20Ultrasonido.jpg)

***
## Microcontrolador
### Funcionamiento general
La función del microcontrolador será la de recibir la información de los sensores (ultrasonido e infrarrojo), empaquetar la información, quizás filtrarla, comunicación con la computadora y control de la posición del motor. Para hacer todo eso se tiene el esquema general de cómo funcionará:

![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto/Esquema%20general%20Main.png)

La lectura del infrarrojo se debería hacer por medio el ADC ya que la salida del sensor es analógica. Para leer el sensor de Ultrasonido se debe activar con un pulso alto en el trigger de mínimo 10 us, lo cual se hace con una salida BitIO y tentativamente con una interrupción de timer para los 10 us. Además se tiene una interrupción externa para el Echo del Sonar, lo cual iniciará una interrupción al haber cambios en el Echo (flanco de subida y bajada), además se cuenta con un contador para medir el tiempo que dura el pulso del Echo. Una vez se haya terminado la lectura de ambos sensores se empieza el procedimiento para cambiar la posición del motor, ya que esto se estará ejecutando mientras se termina de realizar el resto de los procedimientos. Luego se calculan las distancias de acuerdo a la información recibida por cada sensor y (si se decide hacerlo) filtrarlo para luego empaquetarse y enviarse por comunicación serial a la computadora. Después de este punto puede que se necesite un delay hasta que el motor termine de moverse hasta la siguiente posición, esto debe calcularse una vez que se pruebe el montaje con el motor.

### Control del motor
Para el Control del motor el driver tiene 4 pins (Q1, Q2, Q3 y Q4) los cuales son controlan con unas salidas digitales BitIO del microcontrolador y hay una tabla que representa la forma de modificar la posición del motor, cambiando entre 4 estados, siendo que el orden en que se cambien hace que el motor vaya en sentido horario o antihorario. Para determinar cómo se mueve el motor se tienen 3 variables a considerar:
* Posición: Representa la posición actual en la que se encuentra el motor, donde debe haber un valor máximo al que debe llegar el motor en posición (se determinará cuál es prácticamente).
* Paridad: Representa si el step actual en el que se encuentra es par (1) o impar(0), si el motor empieza en posición 1 se inicializa en 0.
* Sentido: Marca si el motor se mueve en forma horaria o antihoraria, lo cual afecta cómo se recorre la tabla y si Posición crece o decrece.

![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto/Esquema%20control%20Motor.png)

Los cambios de un step a otro es sólo negar Q1 y Q2 o negar Q3 y Q4, estos se deben alternar al ir en un sentido pero son opuestos al ir en el otro sentido. Para las variables elegidas para controlarlo basta con comparar el sentido en que se mueve y la paridad del step actual. Luego de cambiar estas salidas basta con cambiar la Paridad y la Posición.

### Protocolo de comunicación:
La comunicación es serial asíncrona por el puerto RS232, la tasa de baudios debería ser la mayor posible (115.200 baudios) y como se transmiten de a 8 bits se decidió el siguiente entramado para enviar la información:

![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto/Protocolo%20de%20Comunicaci%C3%B3n1.png)

Para este entramado se le asignaron 6 bits a la Posición para representar 64 medios pasos. En el caso de Sonar se le asignan 10 bits para el caso de la mayor lectura posible de distancia y al Lidar se le asigna la mayor resolución posible del ADC (12 bits). Esto suma un total de 27 bits, ubicados en 4 bytes con el primer bit de cada uno siendo la cabecera, para marcar el inicio del paquete de datos con la cabecera 00.
****
## Software
Se utilizará el lenguaje de Python para realizar la interfaz gráfica del SOLINDAR, para ello se hará uso de las siguientes posibles librerías: 
* Matplotlib
* Numpy
* PyQt
* PyBluez  

Donde:
### PyBluez:  
Será quien nos brindará la comunicación vía BLuetooth con el microcontrolador, para ello se usará el protocolo RFCOMM, el cual emula puertos serie RS-232. Puede existir un cambio en el protocolo a usar dependiendo del protocolo que maneje el adaptador de Bluetooth del microcontrolador (eb501-SER).  
### Numpy y Matplotlib:  
Nos permitirán manipular los datos realizando la decodificación del entramado, separando y ajustando la información a usar en la graficación y funcionamiento de la interfaz.  
### PyQt:  
Con esta librería se diseñará y armará la interfaz gráfica, la cual contará con:  
* Gráfica del sonar
* Selector Sonar / Lidar / Fusión
* Almacenamiento de datos en un log
* Indicar la posición actual del motor (ángulo)  
![Software](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto/Software.JPG)