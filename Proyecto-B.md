# TORRES DE COMUNICACIÓN
## HARDWARE

Los circuitos se implementaron tal como estaba previsto en el anteproyecto:
#### Circuito Receptor Infrarrojo:
![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto%20B/Circuito%20Receptor%20IR.jpg)

#### Circuito Emisor Infrarrojo:
![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20B/Circuito%20Emisor%20final.jpg)

Tal como se indicó en el anteproyecto, se desarrollaron 2 torres de comunicación completas para poder probar el correcto funcionamiento del diseño, de manera que todos los circuitos se montaron por duplicado.

En los circuitos se tomo la precacución de montar todas las tierras y fuentes de alimentación en estrella con el objeto de evitar tener distintos niveles de voltaje entre los componenentes tal como ocurriría si estuvieran conectados en un solo bus, especialmente al usar componentes con un alto consumo de corriente como es el caso de los motores.
A continuación se muestran los circuitos montados:
![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20B/Circuitos.jpg)
 
#### Motor con Emisor:
![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20B/Motor%20con%20emisor.jpg)

#### Receptor:
![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20B/Emisor.jpg)

Cabe mencionar que la transmisión infrarroja funcionó de forma tan eficiente que no fue necesario emplear ni el sonar ni el lidar. Al momento de apuntar hacia una determinada zona, se dirige el motor hacia el centro de la misma y de esa forma el mensaje se transmite de forma efectiva sin tener que efectuar ningún barrido. 

***
## MICROCONTROLADOR
En cuanto al microcontrolador, se mantuvo del anteproyecto el método de modulación para enviar por el led infrarrojo usando la unidad de comunicación serial del DemoQE128:
![Infrarrojo](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto%20B/Env%C3%ADo%20por%20Infrarrojo.jpg)

Sin embargo, del anteproyecto se modificó ligeramente el algoritmo de posicionamiento del motor, principalmente cambiando el orden de las etapas y se agrega un flag asociado a una interrupción de timer que permite controlar la velocidad a la que se cambia los step del motor (12 ms en este caso para un desplazamiento fluido):

![Diagrama Movimiento Motor](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20B/Esquema%20movimiento%20motor.png)

Lo que sí sufrió algunas modificaciones fue el algoritmo general del código. Donde se agregaron una mayor cantidad de condicionales para asegurar que la comunicación se logre de manera efectiva. Básicamente existen 2 flags de comunicación serial, "flagusuario" que determina cuando se reciben instrucciones de la computadora y "flagtorre" para cuando se reciben mensajes de otra torre. El código está dentro de un ciclo infinito con condicionales:
* if(flagusuario): Es la condición de inicio de la torre para elegir el modo de trabajo y entra cuando ocurre la interrupción de comunicación serial al recibir un carácter (ASX_OnRxChar).
* if(maestro): Para el caso de que la computadora enviara modo maestro.
* if(esclavo): Para el caso de que la computadora enviara modo esclavo.

Cuando se recibe de la computadora se procede a hacer lo siguiente:

![Diagrama de recepción de usuario](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20B/Diagrama%20Recepcion%20de%20computadora.png)

Respecto al modo maestro, se ensambla el mensaje a enviar con el entramado decidido en conjunto, se obtiene la zona y se ubica el motor. En este modo se envía la información recibida del usuario constantemente con una frecuencia determinada por el flag "flagespera" en conjunto con un timer interrupt. En el caso en que se reciba algo por infrarrojo se activa el "flagtorre" y se procede a buscar que la trama recibida esté bien alineada, además, se verifica que los dos últimos bytes, los de las zonas, sean completamente cero, para asegurarse de que el mensaje sea para el maestro y luego se procede a verificar que el carácter recibido sea el mismo carácter original, en caso de ser así, se envía el carácter al maestro y se termina la ejecución en este modo. El siguiente diagrama explica mejor la lógica implementada:
![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20B/Diagrama%20modo%20maestro.png)

Para la ejecución del modo Esclavo se tuvieron que tomar varias medidas para asegurar el correcto funcionamiento de las torres, ya que existen varios problemas de comunicación, entre los cuales se puede destacar: 

* La trama no llega sincronizada por lo que se debe leer de a un carácter hasta que los datos lleguen ordenados.
* La cabecera ayuda a saber dónde empieza la trama pero se debe revisar completa puesto que pueden darse errores como la presencia de ruido o que se reciban dos tramas al mismo tiempo, por lo tanto se revisa que la cabecera empiece en 1 y que todas las demás empiecen en 0.
* Existe el problema en que, ya sea por la sensibilidad del sensor o por ruido del protoboard, el emisor también recibe lo que envía, lo cual puede traer problemas de ciclos infinitos o nunca recibir el dato correcto pues el buffer está lleno de los datos enviados.

Por lo explicado anteriormente, el modo esclavo se implementó de una manera específica tomando en cuenta las siguientes condiciones:
* Una vez recibido un bloque, se revisa que esté alineado, de lo contrario, se recibe un carácter con la intención de realinear lo recibido.
* Como existe la posibilidad de que la torre se reciba a si misma, al recibir un mensaje que siga la trama acordada, se compara con el mensaje enviado anteriormente para decidir si se toma en cuenta este mensaje o se ignora.
* Ya que la recepción puede ser complicada, una vez que se reciba un mensaje completo, que siga la trama acordada y que sea distinto al mensaje enviado, se inicia un modo de envío que dura 1 seg, en el que se manda el último mensaje recibido apropiadamente con la misma velocidad en que envía el maestro.

Tomando en cuenta lo anterior se tiene el siguiente esquema del Modo Esclavo:

![](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20B/Diagrama%20modo%20esclavo.png)

Para observar las torres en funcionamiento puede ver el siguiente [video](https://youtu.be/fLRntCzdHdA)


***
## SOFTWARE
Para realizar la interfaz de la torre de comunicación se usó Python 2.7, con las librerías previstas en el Anteproyecto B:  

**1. Serial:** con la cual se realiza la comunicación entre el microcontrolador y la computadora, ya que se usa el protocolo serial RS-232.  

La librería posee dos objetivos:
* Enviar el mensaje con`serial.write(mensaje)`, previamente codificado al microcontrolador, en caso de estar en modo **maestro**.  
* Recibir el mensaje con `serial.read()`, el cual llega al microcontrolador desde otra torre, donde al ser **maestro** muestra el mensaje y al estar en modo **esclavo** indica que el mensaje fue enviado por otra torre maestro.  

**2. PyQt4:** esta librería nos ayuda a diseñar la interfaz del programa, haciendo uso de diversos botones, displays, barras, etc. Con el objetivo de realizar las modificaciones en la configuración o instrucciones de la torre, mediante funciones propias de la librería vinculadas a cada componente de la interfaz. 
![Interfaz](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Proyecto%20B/Interfaz.png)  

**3. Numpy:** es usado para entramar y desentramar el mensaje antes de ser enviado y al ser recibido, respectivamente. El protocolo de comunicación entre torres se mantuvo igual propuesto en el Anteproyecto B:  
![Protocolo_torres](https://github.com/USB-EC3883-III-2019/EC3883-G07/blob/master/docs/Imagenes%20Anteproyecto%20B/Protocolo.JPG)  
Donde:
* El Byte 0 es identificado por poseer el bit más significativo en "1".
* El mensaje se encuentra dividido entre el Byte 0 y el Byte 1, tal como se muestra en la figura, para evitar trabajar en el rango límite de funcionamiento de los sensores.
* Se cuenta con las direcciones **ZX** (zonas) a donde se debe dirigir cada torre para regresar el mensaje al **maestro**.  

Por otro lado, la comunicación inicial entre el maestro y el microcontrolador, posee un parámetro extra en el Byte 1. En este es agregado una zona inicial **Z0**, que le indica a la torre maestro la dirección a la cual debe empezar a transmitir el mensaje.  
Finalmente, también fue implementado una protocolo para indicarle al microcontrolador que debe entrar en modo **esclavo**, este resulta muy sencillo, ya que simplemente se envían los Bytes 1, 2 y 3 como: `0b00000000`, mientras que el Byte 0 resulta : `0b10100000`, donde el nuevo bit en "1" representa el modo **esclavo**.  

El conjunto y buen uso de estas librerías permite cumplir las tareas propuestas:
* Seleccionar el modo de funcionamiento de la torre (maestro/esclavo).
* Realizar el entramado y desentramado del mensaje.
* Permitir al usuario seleccionar la ruta del mensaje.
* Ingresar y visualizar los mensajes a través de la interfaz.

Entre las propuestas, se encontraba realizar la codificación contra errores, en caso de ser necesario. Por lo que se puede observar a lo largo del informe, no se realizó ningún tipo de corrección de errores, esto se debe a que el funcionamiento de los sensores resultó ser más que óptimo en las pruebas realizadas, tanto en rango como en transmisión, por lo que nunca se presentó problema en los mensajes recibidos.
Sin embargo, si fue necesario definir adecuadamente cada proceso para evitar interferencia entre ellos, y verificar el orden del mensaje.