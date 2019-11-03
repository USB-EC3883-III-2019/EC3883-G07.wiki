# SOLINDAR
## HARDWARE

## MICROCONTROLADOR

## SOFTWARE  
Tal como fue planteado en el Anteproyecto, fue usado el lenguaje de programación de Python 2.7, contando con el mismo diseño propuesto, pero con una ligera diferencia en la lectura de datos, debido a que no se utilizó comunicación por vía Bluetooth (PyBluez -> PySerial).  
![Software](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20A/SoftwareFinal.JPG)  

### Lectura de Datos:
La lectura de datos se realizó con PySerial y resulta bastante sencilla:  
En primera instancia, se inicializa el puerto serial y se ajusta la tasa de baudios a la misma usada por el microcontrolador `s = serial.Serial('COM8')` `s.baudrate = 116736`. Posteriormente, en la función _"lectura"_ se realiza la lectura de un byte, si el byte comienza en **1**, vuelve a leer; pero si comienza en **0**, lee el resto de los datos (3 bytes más).  
![Lectura](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20A/Lectura.JPG)  

### Decodificación y Ajuste de parámetros:
Una vez obtenidos los datos por puerto serial, se procedió a realizar la decodificación de los mismos, siguiendo el entramado propuesto y enviado desde el microcontrolador.  

Para decodificación se usaron las variables:  
* `self.posicion`: correspondiente al número del paso (o medio-paso) que nos permite obtener el ángulo del motor.  
* `self.filtro`: el cual verifica el estado del filtro (ON/OFF).  
* `self.distS`: la distancia leída por el Sonar, la cual es escalada según las características del sensor de ultrasonido, para obtener la distancia en cm. En caso de que la distancia fuese mayor a la soportada por el Lidar, se le asigna 80cm (distancia máxima del Lidar).  
* `self.distL`: distancia del Lidar. Como es sabido las medidas pueden ser erróneas para distancias superiores a 80cm e inferiores a 7,5cm, por lo tanto, en caso de recibir medidas fuera de este rango se ajusta a la distancia máxima o mínima, dependiendo del caso.  





