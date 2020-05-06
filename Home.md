
# 1.INTRODUCCIÓN/SARRERA
Este proyecto consisten en realizar mediciones constantemente de los niveles de ruido y contaminación del aire de diferentes zonas urbanas. Asimismo estos datos serán gestionados y parametrizados en una Web que se ha creado explícitamente para ello y que nos reportará una visión gráfica del estado de contaminación en la ciudad. Esto permitirá mantener informada a la sociedad en general de la contaminación existente la ubicación del dispositivo. 
Es un proyecto multidisciplinar llevado a cabo por alumnos de Don Bosco y de Zubiri Manteo. Los primeros se encargan de las mediciones y de llevar los datos a la nube, y los de Zubiri Manteo han diseñado el soporte web.

Proiektu honen bidez, hiriguneetako zarata-mailak eta airearen kutsadura etengabe neurtu nahi dira. Era berean, datu horiek kudeatu eta parametrizatu egingo dira esplizituki zeregin hauek egingo dituen Web orri batean. Webgune horrek hiriko kutsadura-egoeraren ikuspegi grafikoa emango digu. Horri esker, erabiltzaileak gailuaren kokapenean dagoen kutsaduraren berri izango du noiz nahi. 
Don Boscoko eta Zubiri Manteoko ikasleek aurrera eramandako diziplina anitzeko proiektua da. Lehenengoak datuak neurtu, prozesatu eta datu horiek hodeira eramateaz arduratzen dira, eta Zubiri Manteo taldekoek web orri funtzional eta praktiko bat egin  dute.


# 2.REQUERIMIENTOS/ESKAKIZUNAK
La polución es un problema actual debido al aumento considerable en los últimos años. La OMS advierte de los efectos negativos que tiene en la salud de las personas. Con la idea de informar, concienciar y poder tomar medidas al respecto ha surgido este proyecto.
Los dispositivos pueden ser de tipo LoRa o SIM808. Estos módulos se encargan de la medición de la calidad del aire. Mide en PPM,s (partículas por millón), cuanto mayor sea este dato, mayor será la contaminación en esa zona. Concretamente dispone de dos sensores los cuales detectan la concentración del monóxido de carbono (CO) y el dióxido de carbono (CO2). Además también va instalado un micrófono que detecta el nivel sonoro en decibelios que se encarga de medir la contaminación acústica.
Otra característica importante es que es energéticamente autónomo. Su independencia de la alimentación gracias a la placa solar que tiene incorporada permite instalarlo en cualquier lugar, p. ej. en una farola, un poste, pared, etc.
Las mediciones que realiza se suben a la nube y son parametrizadas y visibles mediante gráficos en la propia página web ToPollution, el cual está habilitada para añadir tantos dispositivos como se quiera.  Los datos pueden ser públicos o privados. Otros datos que se pueden conocer son: La ubicación de los dispositivos, el estado de la batería y la hora actualizada. 

Gaur egun, poluzioa arazo larri bihurtu da, azken urteetan nabarmen handitu delako. Pertsonen osasunean dituen ondorio kaltegarriez ohartarazi du OMS-k. Munduko pertxonak informatzeko, kontzientziatzeko eta horri buruzko neurriak hartu ahal izateko asmoarekin sortu da proiektu hau.
Gailuak LoRa edo SIM808 motakoak izan daitezke. Modulu horiek airearen kalitatea neurtzeaz arduratzen dira. Ppm-tan neurtzen da (partikulak milioi bakoitzeko); zenbat eta handiagoa izan datu horren balioa , orduan eta handiagoa izango da kutsadura eremu horretan. Zehazki, karbono monoxidoaren (Co) eta karbono dioxidoaren (CO2) kontzentrazioa detektatzen duten bi sentsore ditu. Horrez gain, soinuaren maila dezibelioetan neurtzen duen mikrofono bat ere instalatzen da, kutsadura akustikoa neurtzeaz arduratzen dena.
Beste ezaugarri garrantzitsu bat da, energetikoki autonomoa dela. Eguzki-plakari esker bateria bat kargatzen du elikadura enegetiarekiko independentea lortuz , honekin edozein lekutan instalatu daiteke, adibidez, farola, zutoin, horma eta abarretan.
Egiten dituen neurketak hodeira igotzen dira eta grafikoen bidez parametrizatutako datuak ikusgai daude ToPollution webgunean bertan. Webgune hori gaituta dago nahi adina gailu gehitzeko. Datuak publikoak edo pribatuak izan daitezke. Jakin daitezkeen beste datu batzuk hauek dira: gailuen kokapena(GPS) , bateriaren egoera eta eguneratutako ordua.


# 3.ESPECIFICACIONES/ZEHAZTAPENAK
La idea consiste (tal como se puede observar en la figura adjunta), en módulos o dispositivos detectores que se pueden situar en cualquier lugar que se desee. Obtienen información y la reportan inmediatamente a la nube y desde ahí poder visualizar los datos en la web.

Ideia nagusia da modulu edo gailuak edozein tokitan kokatu daitekeela. Informazioa lortzen dute eta berehala bidaltzen dute hodeira, eta hortik datuak webgunean ikusi ahal izango dira.

![](https://user-images.githubusercontent.com/63067642/80195894-d8a32c00-861c-11ea-9793-5da90e421ee2.png)
##3.1. Funcionamiento/Funtzionamendua
La plataforma IoT va a ser capaz de gestionar todos los dispositivos hardware para la obtención de los datos. Cada dispositivo IoT va a transmitir los datos de naturaleza diferente mediante un protocolo determinado. Un punto muy importante es que la plataforma será capaz de normalizar y procesar toda esa información para que el usuario lo pueda interpretar en la web.


#### 3.2.SIM 808
Este módulo está  preparado para colocarlo en diferentes puntos, como farolas, etc, y de esta manera puede detectar los niveles de CO, CO2 y la contaminación acústica que hay en el punto de la ciudad donde esté colocado. Gracias al GPS integrado que tiene el shield SIM 808 se puede comprobar la ubicación del módulo. 
Los datos recogidos por los sensores son gestionados mediante Arduino, el cual los calibra y ordena para su posterior envío a la nube. El shield (tarjeta de expansión) SIM 808 es el encargado de conectarse a internet mediante GPRS y envía los datos a la nube. 

La principal ventaja respecto a los módulos LoRa es que puede instalarse en aquellos puntos donde no hay cobertura o LoRa y sí se dispone de cobertura telefónica del tipo GPRS. La desventaja es que se necesita de contrato telefónico y de tarjeta SIM.
#### 3.3.LoRa
LoRa es una tecnología de transmisión inalámbrica, que permite comunicar datos a muy larga distancia y con bajo consumo de energía (~100mW). 
Esta tecnología  permite tener más de un receptor de datos, cada uno de ellos con sus sensores como en el módulo  anteriormente citado SIM 808. Los datos captados por cada módulo es enviado a un único gateway. La transmisión  de la información entre el módulo de detectores y receptor gateway es mediante la  tecnología LoRa. El gateway se conecta mediante wifi para enviar los datos de contaminación a la nube.
La ventaja respecto al Módulo SIM808 es que no necesita de comunicación. mediante tarjeta SIM por cada detector.



### 3.4.Esquema por bloques
 ### 3.4.1.Dispositivo SIM 808
En la imagen se detalla los bloques del dispositivo SIM 808: Fuente de alimentación , sensores, microcontrolador Arduino Uno y la shield SIM 808 con la antena GPS integrada.

![](https://user-images.githubusercontent.com/63067642/80198392-4c930380-8620-11ea-811a-cc318b8a9ee8.png)

SIM808 MICROCONTROLADOR (rojo): En este shield está el arduino y SIM 808. Este último integra GPS y la conexión GPRS.

PCB (azul): Alberga  diferentes circuitos.  Está el divisor de tensión para que arduino pueda hacer el cálculo de la batería y por otro lado están los sensores que perciben la información de la polución.

FUENTE DE ALIMENTACIÓN (verde): 
 Step-down (negro): Regula la tensión de la placa solar para cargar la batería y cuando la batería está llena, deja de 
 cargar.
 Bateria litio (naranja): Batería de litio de 1750mah. Esta es la encargada de alimentar todo el circuito.
 Bateria (morado): Esta batería de 3,3V alimenta la shield SIM 808.
 ## 3.4.2.Dispositivo LoRa
En la imagen se detalla los bloques funcionales del dispositivo LoRa: Fuente de alimentación , sensores, dispositivo Lora,  LoRa Gateway y GPS.

![](https://user-images.githubusercontent.com/63067642/81154182-f4df8b00-8f83-11ea-9cab-ac7b86593fb3.PNG)


Verde: 
Comunicación y Controlador
Azul: 
Fuente de Alimentación
Morado: 
Sensor GPS
Naranja:
Medición (Conjunto de sensores)

Berdea:
Komunikazioa eta kontroladorea
Azul: 
Elikatze iturria
Morado: 
GPS sentsorea
Naranja: 
Neurketak (sentsore multzoa) 

# 3.5.PARTES/ATALAK

### 3.5.1.** Dispositivo SIM 808**
 
3.5.1.1.FUENTE DE ALIMENTACIÓN/ELIKATZE ITURRIA

Al ser autosuficiente no necesita enchufarse mediante cableado a nada, obtiene su potencia desde una placa fotovoltaica de una batería para acumular la energía y una fuente de alimentación conmutada para tramitar la potencia.

Autosufizientea denez, ez du ezertarako kableen bidez entxufatu beharrik. Bere potentzia plaka fotovoltaiko batetik lortzen du eta bateria batean jasotzen du. Energia metatzeko eta elikadura iturri kommutatu batetik potentzia izapidetzeko.

* PLACA SOLAR RS-15: Potencia max:15W. Corriente Max : 834mA. Voltaje Max: 18V.
* LM2596 DC-DC step-down: DC-DC 7V 35V Step-down ajustable. CC/CV módulo de fuente de alimentación.
* BATERÍA DE LITIO Rhino 1750:  2C,7.4V. Almacena la energía de la placa solar, para alimentar el módulo.

#### 3.5.1.2.MICROCONTROLADOR/MIKROKONTROLAGAILUA ARDUINO UNO

CARACTERÍSTICAS/EZAUGARRIAK

Es el microcontrolador encargado de gestionar la información de los sensores. Entre las partes más importantes del microcontrolador se tiene:
• Un procesador programable ATmega328 que contiene una unidad lógica aritmética (ALU) y los registros necesarios para la ejecución de las operaciones, que soporta un conjunto de instrucciones reducido, optimizado y de alto rendimiento.
• Memoria fash (no volátil), para almacenar los programas del usuario.
• Memoria RAM para los datos del usuario.
• Memoria ROM para datos persistentes.
• Puertos de entradas/salidas digitales: 14 (De las cuales 6 son salidas PWM).
• Puertos de entrada analógicos: 6.
• Temporizadores internos.
• Comunicación serial, I2C y SPI.
• Estado de bajo consumo.
El microcontrolador ejecuta las operaciones en sincronismo con una señal binaria de clock o reloj, a la velocidad de 16 MHz, que le provee un cristal de cuarzo.
La placa Arduino contiene diversos componentes para convertirla en una tarjeta autónoma y completamente funcional, como:
1. Puerto USB.
2. Terminales digitales de entrada/salida
3. Terminales para entrada de señales analógicas.
4. Botón RESET de reiniciación.
5. Conector de alimentación Jack con regulador de
voltaje de 7-12V.

![](https://user-images.githubusercontent.com/63067642/81106789-76003900-8f16-11ea-9205-b10a22c745e2.PNG)

6. Terminales de alimentación 5V para
dispositivos externos.
7. Leds indicadores de transmisión de datos

INTERFACES DE COMUNICACIÓN / Komunikazio-interfazeak

USB tipo B y micro B

El puerto USB, cuenta con un conector estándar de tipo B o micro B, según el modelo de placa, para la transmisión serial de datos de forma bidireccional.
Permite la conexión de la placa a una computadora para la transferencia del programa compilado, lo que facilita su programación.
Cuenta con las terminales de energía de 5 V, lo que posibilita la alimentación independiente de la placa por el puerto USB, por lo que no es necesario otra fuente de alimentación.

![](https://user-images.githubusercontent.com/63067642/81156336-235e6580-8f86-11ea-9fe9-00cbc32727f7.PNG)

#### 3.5.1.2.SIM 808 (Shield)

CARACTERÍSTICAS/EZAUGARRIAK

Este módulo está  preparado para detectar los niveles de CO, CO2 y la contaminación acústica que hay en el punto donde esté colocado. Gracias al GPS integrado que tiene el shield SIM 808 se puede comprobar la ubicación del módulo.
  El módulo SIM808 es un módulo GSM / GPRS cuatribanda completo que combina la tecnología GPS para la navegación por satélite. El diseño compacto que integra GPRS y GPS en un paquete SMT ahorrará significativamente tiempo y costos para que los clientes desarrollen aplicaciones habilitadas para GPS. Con una interfaz estándar de la industria y función GPS, permite rastrear activos variables en cualquier ubicación y en cualquier momento con cobertura de señal.

INTERFACES DE COMUNICACIÓN / Komunikazio-interfazeak

Los datos recogidos por los sensores son gestionados mediante Arduino, el cual los calibra y ordena para su posterior envío a la nube. El shield (tarjeta de expansión) SIM 808 es el encargado de conectarse a internet mediante GPRS y envía los datos a la nube. Para esto es necesario una tarjeta telefónica (SIM).

![](https://user-images.githubusercontent.com/63067642/81161310-ac2bd000-8f8b-11ea-879c-f9726c009247.PNG)

#### 3.5.2.** Dispositivo LoRa**

3.5.2.1.FUENTE DE ALIMENTACIÓN/ELIKATZE ITURRIA

Al ser autosuficiente no necesita enchufarse mediante cableado a nada, obtiene su potencia desde una placa fotovoltaica de una batería para acumular la energía y dos fuentes de alimentación conmutadas para tramitar la potencia.

Autosufizientea denez, ez du ezertarako kableen bidez entxufatu beharrik. Bere potentzia plaka fotovoltaiko batetik lortzen du eta bateria batean jasotzen du, energia metatzeko eta elikadura iturri kommutatu batetik potentzia izapidetzeko.

* Panel fotovoltaico/Eguzki indar plaka:
Con una potencia máxima de 5W a 17V, su objetivo principal es capturar energía solar para acumularla en una batería.

Potentzia max 5Wkoa eta 17Vkoa da.

* Fuentes conmutadas/Iturri konmutatuak:
Esa potencia que capta el panel no se puede utilizar para cargar la batería directamente para poder hacerlo se integra una fuente de alimentación con entrada, salida, y triple ajuste. Esos tres ajustes son para obtener el voltaje, la intensidad que queremos y el voltaje de carga máxima para que no siga alimentando la batería. Se utiliza una segunda fuente igual para alimentar en controlador a 5V.

Panelak hartzen duen potentzia hori ezin da  zuzenean erabili  bateria kargatzeko. Hau kargatu ahal izateko, elikadura-iturri bat integratzen da. Honen funtzioa sarrera, irteera eta doikuntza hirukoitza dauka. Hiru doikuntza horiek tentsioa, nahi dugun intentsitatearekin kargatu dezan  eta bateria karga maximoko tentsioa, konfiguratu daiteke. Bigarren iturria 5Veko  kontrolagailua elikatzeko erabiltzen da.

* Batería/Bateria:
Se utiliza una batería de tipo LiPo con una capacidad 2150mAh. Por esto son tan importantes las fuentes conmutadas, por la fragilidad de este tipo de baterías.

2150 ma-ko edukiera duen LiPo motako bateria bat erabiltzen da. Horregatik iturri kommutatuak hain garrantzitsuak dira, bateria mota honen hauskortasuna oso handia dutelako.

#### 3.5.2.2.CONTROLADOR LORA/ LoRa KONTROLADOREA

El controlador que utiliza este módulo es una placa esp-32 firebeetle con el objetivo de controlar todas las partes del módulo, por un lado capta los valores  de CO, CO2, dB (decibeles) y GPS, por otro calcula todas las mediciones para extraer el valor concreto.
Además esta placa cuenta con wifi integrado por lo que permite conectarse a la nube de forma inalámbrica.

#### 3.5.2.3.LORA SHIELD

Es una segunda placa muy similar al controlador que se encaja sobre el. Este shield otorga tecnología LoRa (Long Range) de radiofrecuencia de muy bajo consumo, por lo que el módulo utiliza esta tecnología para comunicarse. 

Bigarren plaka bat da, bere gainean sartzen den kontrolatzailearen oso antzekoa. Shield honek kontsumo oso baxuko irrati-frekuentziako LoRa (Long Range) teknologia ematen du, beraz, moduluak komunikatzeko teknologia hau erabiltzen du.

CARACTERÍSTICAS/EZAUGARRIAK

-Alimentación: 3-5V.
-Alta tolerancia a las interferencias.
-Alta sensibilidad para recibir datos (-168dB).
-Basado en modulación “chirp“.
-Bajo Consumo (hasta 10 años con una batería*).

INTERFACES DE COMUNICACIÓN/KOMUNIKAZIO-INTERFAZEA

-Largo alcance hasta 10 km.
-Baja transferencia de datos (hasta 255 bytes).
-Conexión punto a punto.
-Frecuencias de trabajo:  868 Mhz en Europa, 915 Mhz en América, y 433 Mhz en Asia. 

Mediante este módulo LoRa, se obtiene la información y es enviada a otro modulo igual que hace la función de gateway el cual lo sube a la web.

#### 3.5.2.4.LoRa RECEPTOR

Esta tecnología requiere de otro dispositivo del mismo tipo al mencionado, requiere un receptor, se utiliza otro controlador con shield para recibir esos datos, una vez los reciba desde una distancia máxima de 10 km esta placa con conectividad wifi lo subirá a la nube.


# 4.MEDICIONES/NEURKETAK

Los dos  módulos, tanto SIM 808 como LoRa, constan de una serie de sensores para medir distintos valores, dos de los sensores son de gases, CO y CO2 luego hay un sonómetro para medir el ruido y por último un módulo GPS para conocer la localización exacta.

#### 4.1.SONOMETRO/SONOMETROA

Se trata de el sensor de contaminación acústica, utilizamos el sensor max-9814, para obtener su valor en dB (decibeles, unidad estandarizada) se hacen 10 mediciones del sensor, luego se separan las señales alternas y directas (porque el micrófono trabaja con un offset), se rectifican las alternas y finalmente se hace una media de todas y multiplica por un dígito para enviarlo como dB.

Caracteristicas /Ezaugarriak

Este sensor de sonido incluye un micrófono electret de 20 a 20Khz, para la amplificación utiliza un MAX 9814 que cuenta con una importante reducción de ruido.

![Captura MICRO](https://user-images.githubusercontent.com/63067642/81166480-f913a480-8f93-11ea-8c44-29e8e415499a.PNG)
#### 4.1.1.CALIBRACIÓN/KALIBRAZIOA
![sensor](https://user-images.githubusercontent.com/63067642/81166755-527bd380-8f94-11ea-8393-4084b183ac5f.png)
![senso 2](https://user-images.githubusercontent.com/63067642/81166762-560f5a80-8f94-11ea-9714-12eb1b647ae9.png)

#### 4.2.GASES/GASAK

Para medir dos distintos gases se han utilizado dos distintos sensores, el CO se mide mediante el sensor MQ-135 y el CO2 mediante el MG-811, y pese a ser distintos en cuanto a la familia y a cómo medirlos el funcionamiento es exactamente el mismo. Ambos sensores consisten en una resistencia electro-química que reacciona al entrar en contacto con otros gases y hacen que el valor de la resistencia cambie. Para que esto sea posible deben estar funcionando a una temperatura óptima, por lo que tienen una segunda resistencia interna para calentar los módulos. Y para hacer mediciones estables tienen que estar constantemente encendidas. Para captar el valor se realizan varias mediciones seguidas, se hace una media y se mapean para enviarlo en la unidad deseada, partículas por millón (PPM).

Características/Ezaugarriak

* MQ-135: Es un sensor de gases peligrosos utilizado para el control de la calidad del aire y es adecuado para la detección de CO.
![Captura gas](https://user-images.githubusercontent.com/63067642/81169010-60335800-8f98-11ea-992c-2ca0c8cf6e30.PNG)

* MG-811: Es un sensor de gases peligrosos utilizado para el control de la calidad del aire y es adecuado para la detección de CO2.
![Captura gas2](https://user-images.githubusercontent.com/63067642/81169120-97096e00-8f98-11ea-9cc3-e2d593dbdcc6.PNG)

#### 4.2.1.CALIBRACIÓN/KALIBRAZIOA
Estos módulos están formados por una resistencia electroquímica la cual necesita calentarse para alcanzar su temperatura óptima de trabajo. El tiempo estimado es de 24-48H.

![Captura ERRE GAS](https://user-images.githubusercontent.com/63067642/81169771-b48b0780-8f99-11ea-8299-819bd1e334d7.PNG)
























