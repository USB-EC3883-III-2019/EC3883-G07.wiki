# SOLINDAR
## HARDWARE

***
## MICROCONTROLADOR
El rol del microcontrolador en esta implementación consiste controlar el movimiento del motor, leer y procesar los sensores, filtrarlo, entramarlo y enviarlo a la computadora. Estas acciones deben hacerse de forma sincronizada ya que los sensores deben permanecer quietos para hacer una lectura precisa, además de que el sensor infrarrojo se actualiza con una cierta frecuencia, por lo tanto se debe esperar hasta que la nueva lectura sea de un valor actualizado. Para sincronizar se utilizan dos estados, lectura y motor. Cuya función general es la siguiente:

![Esquema del Main](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20A/Diagrama%20Main.png)

Como se puede apreciar, existen básicamente dos estados en los que se trabaja, Motor y Lectura. Para entrar a cada uno de ellos existe un flag que se activa con una interrupción de timer correspondiente. Una vez que se entra en cada uno de estos estados, se desactivar la interrupción de timer de este estado y se activa la del otro, de esta forma se logra que se alterne entre los estados y que no se entre en uno sin haber terminado apropiadamente la Lectura o el movimiento del Motor.

En el caso de la Lectura, hay que tomar en cuenta que el sensor infrarrojo se actualiza muy lento, por lo tanto al tomar varias mediciones se debe esperar a que el sensor infrarrojo haya cambiado de valor, mientras tanto lo más conveniente es hacer la medición con el sonar, lo cual involucra enviar el trigger por una salida digital y captar el echo por una entrada digital. El esquema general con el que funciona la Lectura es el siguiente:

![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20A/Diagrama%20Lectura.png)

Para la Lectura se inicia con una lectura del Infrarrojo con el ADC, luego se resetea el contador para medir el tiempo hasta la próxima lectura y asegurarse de que sea una lectura nueva. Posteriormente, se inicia la lectura del sonar, para hacer eso se utiliza un Timer_Interrupt de aproximadamente 10 us que se activa luego de hacer Set al BitIO del Trigger y se desactiva luego de hacer Clear del mismo. Luego de mandar el Trigger se espera a recibir el Echo, para esto se utiliza el módulo Capture, el cual tiene un contador integrado con una interrupción externa, lo cual será activado en el flanco de subida y bajada del Echo. Por lo tanto al recibir el flanco de subida del Echo se resetea el contador del Capture y se espera el flanco de bajada, una vez se recibe éste, se guarda el valor del contador. Este valor medido del Capture es en ticks, donde el valor de cada tick lo determina el tiempo máximo de interrupción configurado en el módulo, en este caso se fijó en 4 secs y cada bit es de 61,035 us, esto se utiliza después al calcular la distancia al objetivo en la computadora.

Una vez que se haya terminado la medición del ultrasonido entonces se pasa a esperar a que se pueda volver a medir el infrarrojo. Cuando se haya terminado de realizar todas las mediciones entonces se desactiva el contador del infrarrojo y procede a terminar la lectura y esperar a mover el Motor.

En el estado del Motor se procede a definir las salidas Q para posicionar el siguiente paso del mismo. La forma en que se controla el motor se puede describir con el siguiente esquema:

![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20A/Diagrama%20Motor.png) 

Para mover el motor se debe modificar los parámetros Q1, Q2, Q3 y Q4 de acuerdo a lo mostrado en la tabla, para ellos se utiliza en módulo MBit, el cual nos permite cambiar varias salidas BitIO con un sólo comando usando un char, donde cada bit representa el estado de la salida correspondiente. Además, el movimiento del motor se controla con 3 variables, Sentido de giro, Step del motor y Posición del motor, las cuales se van cambiando como se indica en el esquema. Una vez se establece la posición del motor, se procede a hacer el filtrado, entramado y envío de la lectura anterior, de manera de que se proceda a hacer la siguiente medición una vez que el motor llegue a su destino. El entramado sigue el siguiente diagrama:
![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20A/Diagrama%20entramado.png)
En el cual se desea aclarar que los valores mandados de Lidar y Sonar son los obtenidos directamente de los módulos y se hace la conversión y escalado de los mismos en la computadora.
***
## SOFTWARE  
Tal como fue planteado en el Anteproyecto, fue usado el lenguaje de programación de Python 2.7, contando con el mismo diseño propuesto, pero con una ligera diferencia en la lectura de datos, debido a que no se utilizó comunicación por vía Bluetooth (PyBluez -> PySerial).  
![Software](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20A/SoftwareFinal.JPG)  

### Lectura de Datos:
La lectura de datos se realizó con PySerial y resulta bastante sencilla:  
En primera instancia, se inicializa el puerto serial y se ajusta la tasa de baudios a la misma usada por el microcontrolador `s = serial.Serial('COM8')` y `s.baudrate = 116736`. Posteriormente, en la función _"lectura"_ se realiza la lectura de un byte, si el byte comienza en **1**, vuelve a leer; pero si comienza en **0**, lee el resto de los datos (3 bytes más).  
![Lectura](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20A/Lectura.JPG)  

### Decodificación y Ajuste de parámetros:
Una vez obtenidos los datos por puerto serial, se procedió a realizar la decodificación de los mismos, siguiendo el entramado propuesto y enviado desde el microcontrolador.  

Para decodificación se usaron las variables:  
* `self.posicion`: correspondiente al número del paso (o medio-paso) y nos permite obtener el ángulo del motor. Para conocer el ángulo se realiza: `self.ang = -(self.posicion-16)*7.4`, en donde: el signo representa la dirección inicial del motor, **_16_** corresponde a la posición del **ángulo 0** y **_7.4_** es el ángulo correspondiente a cada paso.  
* `self.filtro`: el cual verifica el estado del filtro (ON/OFF).  
* `self.distS`: la distancia leída por el Sonar, la cual es escalada según las características del sensor de ultrasonido para obtener la distancia en cm. En caso de que la distancia fuese mayor a la soportada por el Lidar, se le asigna 80cm (distancia máxima del Lidar).  
* `self.distL`: distancia del Lidar. Como es sabido, las medidas pueden ser erróneas para distancias superiores a 80cm e inferiores a 7,5cm, por lo tanto, en caso de recibir medidas fuera de este rango se ajusta a la distancia máxima o mínima, dependiendo del caso.  

En el ajuste de parámetros, se realizaron las siguientes modificaciones:  
* Distancia Fusión: fue solicitada una gráfica de fusión de datos como requerimiento, para ello se utilizó **JESÚS**.  
* Creación de un log: se genera o sobreescribe un archivo llamado **_log.txt._** para la primera lectura del programa, en el cual se escribe: el ángulo y cada una de las distancias (Sonar, Lidar y Fusión). Para las siguientes lecturas, solamente se agrega la información correspondiente.  
* Actualización de los datos: se usan los vectores: `self.rdataS`, `self.rdataL`, `self.rdataF`, `self.rad` y `self.pdata`, donde todas las variables con el prefijo **_r_** (radio) corresponden a las distancias, mientras que **_pdata_** y **_rad_** son el ángulo (en radianes) de cada posición y una variable usada para el barrido del Radar, correspondientemente.  
En estos, se sustituye el nuevo dato según la posición (ángulo) del motor, por lo que cada parámetro del vector tiene su correspondiente con la posición. Por ejemplo: `self.rdataS[self.posicion-1] = self.distS`, actualiza el nuevo valor de la distancia obtenida por el Sonar en el vector **rdataS** de acuerdo a la posición en la que se encuentra el motor. Esta aplicación permite iniciar el programa en cualquier momento, sin importar cuanto tiempo tenga el motor en funcionamiento, de manera tal que las gráficas obtenidas corresponderán con la posición del motor sin ningún tipo de error o desfasaje, es decir, sin necesidad de una calibración inicial.  

### Gráfica
Después de obtener los datos actualizados, se limpia la gráfica anterior y se procede a graficar las distancias solicitadas en coordenadas polares con Matplotlib, donde:  
* Se ajustan las características de la gráfica: grids, límites angulares (-117°,117°) y se desfasa en 90° la gráfica para obtener el ángulo 0 en el eje vertical positivo.
![Grafica](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20A/Grafica.JPG)  
* Dependiendo del usuario se activan o desactivan las gráficas de: Sonar, Lidar y/o Fusión, en rojo, azul y amarillo correspondientemente.
![Sonar, Lidar y Fusión](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Gifs/Sonar%2C%20Lidar%20y%20Fusion.gif)  
* Se grafica una línea recta de 0 a 80cm, cuyo ángulo dependerá de la posición del motor. Esto se visualiza como el barrido del Radar.  
![Solindar](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Gifs/Funcionamiento%20Solindar.gif)


### Interfaz
La interfaz gráfica se realizó con PyQt4 y en ella se visualizan:  
![Interfaz](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20A/Interfaz.JPG)
* Las gráficas del Sonar, Lidar y/o Fusión, con sus respectivos selectores.  
* Displays donde pueden ser observadas con mejor detalle dichas distancias y ángulo.  
* Una etiqueta que permite observar el estado del Filtro.
![Filtrado](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Gifs/Filtro%20Solindar.gif)  


