
# INTRODUCCIÓN 
Este proyecto consisten en realizar mediciones constantemente de los niveles de ruido y contaminación del aire de diferentes zonas urbanas. Asimismo estos datos serán gestionados y parametrizados en una Web que se ha creado explícitamente para ello y que nos reportará una visión gráfica del estado de contaminación en la ciudad. Esto permitirá mantener informada a la sociedad en general de la contaminación existente la ubicación del dispositivo. 
Es un proyecto multidisciplinar llevado a cabo por alumnos de Don Bosco y de Zubiri Manteo. Los primeros se encargan de las mediciones y de llevar los datos a la nube, y los de Zubiri Manteo han diseñado el soporte web.

# REQUERIMIENTOS
La polución es un problema actual debido al aumento considerable en los últimos años. La OMS advierte de los efectos negativos que tiene en la salud de las personas. Con la idea de informar, concienciar y poder tomar medidas al respecto ha surgido este proyecto.

Los dispositivos pueden ser de tipo LoRa o SIM808. Estos módulos se encargan de la medición de la calidad del aire. Mide en PPM,s (partículas por millón), cuanto mayor sea este dato, mayor será la contaminación en esa zona. Concretamente dispone de dos sensores los cuales detectan la concentración del monóxido de carbono (CO) y el dióxido de carbono (CO2). Además también va instalado un micrófono que detecta el nivel sonoro en decibelios que se encarga de medir la contaminación acústica.

Otra característica importante es que es energéticamente autónomo. Su independencia de la alimentación gracias a la placa solar que tiene incorporada permite instalarlo en cualquier lugar, p. ej. en una farola, un poste, pared, etc.
Las mediciones que realiza se suben a la nube y son parametrizadas y visibles mediante gráficos en la propia página web ToPollution, el cual está habilitada para añadir tantos dispositivos como se quiera.  Los datos pueden ser públicos o privados. Otros datos que se pueden conocer son: La ubicación de los dispositivos, el estado de la batería y la hora actualizada. 

# ESPECIFICACIONES
La idea consiste (tal como se puede observar en la figura adjunta), en módulos o dispositivos detectores que se pueden situar en cualquier lugar que se desee. Obtienen información y la reportan inmediatamente a la nube y desde ahí poder visualizar los datos en la web.

![](https://user-images.githubusercontent.com/63067642/80195894-d8a32c00-861c-11ea-9793-5da90e421ee2.png)

## Funcionamiento
La plataforma IoT va a ser capaz de gestionar todos los dispositivos hardware para la obtención de los datos. Cada dispositivo IoT va a transmitir los datos de naturaleza diferente mediante un protocolo determinado. Un punto muy importante es que la plataforma será capaz de normalizar y procesar toda esa información para que el usuario lo pueda interpretar en la web.
#### SIM 808
Este módulo está  preparado para colocarlo en diferentes puntos, como farolas, etc, y de esta manera puede detectar los niveles de CO, CO2 y la contaminación acústica que hay en el punto de la ciudad donde esté colocado. Gracias al GPS integrado que tiene el shield SIM 808 se puede comprobar la ubicación del módulo. 
Los datos recogidos por los sensores son gestionados mediante Arduino, el cual los calibra y ordena para su posterior envío a la nube. El shield (tarjeta de expansión) SIM 808 es el encargado de conectarse a internet mediante GPRS y envía los datos a la nube. 

La principal ventaja respecto a los módulos LoRa es que puede instalarse en aquellos puntos donde no hay cobertura o LoRa y sí se dispone de cobertura telefónica del tipo GPRS. La desventaja es que se necesita de contrato telefónico y de tarjeta SIM.
#### LoRa
LoRa es una tecnología de transmisión inalámbrica, que permite comunicar datos a muy larga distancia y con bajo consumo de energía (~100mW). 
Esta tecnología  permite tener más de un receptor de datos, cada uno de ellos con sus sensores como en el módulo  anteriormente citado SIM 808. Los datos captados por cada módulo es enviado a un único gateway. La transmisión  de la información entre el módulo de detectores y receptor gateway es mediante la  tecnología LoRa. El gateway se conecta mediante wifi para enviar los datos de contaminación a la nube.
La ventaja respecto al Módulo SIM808 es que no necesita de comunicación. mediante tarjeta SIM por cada detector.



### Esquema por bloques
 ### Dispositivo SIM 808
En la imagen se detalla los bloques del dispositivo SIM 808: Fuente de alimentación , sensores, microcontrolador Arduino Uno y la shield SIM 808 con la antena GPS integrada.

![](https://user-images.githubusercontent.com/63067642/80198392-4c930380-8620-11ea-811a-cc318b8a9ee8.png)

SIM808 MICROCONTROLADOR (rojo): En este shield está el arduino y SIM 808. Este último integra GPS y la conexión GPRS.

PCB (azul): Alberga  diferentes circuitos.  Está el divisor de tensión para que arduino pueda hacer el cálculo de la batería y por otro lado están los sensores que perciben la información de la polución.

FUENTE DE ALIMENTACIÓN (verde): 
 Step-down (negro): Regula la tensión de la placa solar para cargar la batería y cuando la batería está llena, deja de 
 cargar.
 Bateria litio (naranja): Batería de litio de 1750mah. Esta es la encargada de alimentar todo el circuito.
 Bateria (morado): Esta batería de 3,3V alimenta la shield SIM 808.
## Dispositivo LoRa
En la imagen se detalla los bloques funcionales del dispositivo LoRa: Fuente de alimentación , sensores, dispositivo Lora,  LoRa Gateway y GPS.





