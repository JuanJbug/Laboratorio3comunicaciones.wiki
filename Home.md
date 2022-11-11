# Guia 3 Laboratotio de comunicaciones 
# Comunicaciones IOT servicios
## Edilson José Martinez Valbuena
## Juan José Martinez Parra
## Michael Andrés Garzón Barbosa
## Daniel Roberto Beltrán Rodriguez

## Descripción

>Planteamiento del problema:
¿Cómo controlar el nivel de CO2 en lugares con alta expulsión?
La concentración del CO2 se ha incrementado en más del 30% en los últimos años,
es decir, es el gas de mayor influencia, responsable del 70% del calentamiento de
la tierra.[1] El impacto del CO2 en la sociedad está acabando con el planeta en
todos sus aspectos, sería de gran ayuda un sensor que permita observar el nivel de
contaminación y expulsión de este gas, para tener un control en las industrias o en
áreas de alta densidad.

>Aplicación industrial:
La regulación del dióxido de carbono es muy importante a nivel industrial, pues este
sensor permitiría tener al alcance una medición y posibilitaría crear normativas de
acuerdo a los niveles de CO2 permitidos, dependiendo de la industria. La idea es
también diseñarlo para que sea portátil y que las personas puedan tenerlo en
espacios personales, y así prevenir efectos dañinos para la salud.

>¿Para qué sirve?:
Permite medir el CO2 que hay en el ambiente, mostrando los datos en una pantalla
y a su vez subiéndolos a Internet. Permite configurar una alerta en el teléfono móvil.

>Conocimientos necesarios:
Capacidad de conectividad Wifi del procesador ESP32, utilización de su memoria
interna SPIFFS. Lectura e interpretación de variables analógicas a través del pin de
alta resolución. Medición de CO2 con el detector de gases MQ135. Utilización de la
API de Ubidots para subir datos a la nube y posteriormente poder verlos desde el
PC, móvil, configurando alertas o descargando los datos en formato .csv o Excel,
en tiempo real.

>Proceso:
La medición del CO2 en el aire, por medio de Arduino incorpora un sensor
electroquímico de gases conocido como MQ-135. Muestra por pantalla el valor leído
junto a un veredicto de la calidad del aire y un icono.
El dispositivo es capaz de subir los datos a Internet por medio de una conexión Wifi,
a través de una página web. Los datos se almacenan en la plataforma cloud gratuita
de Ubidots y una app móvil Android o iOS por medio de un widget y configurar alertas
si se supera cierto límite de gas en el ambiente.


## Esquema
![image](https://user-images.githubusercontent.com/111095716/194341079-a268979d-776f-49a4-b9d1-9019f2de1762.png)


## Conceptos teóricos

**IOT:** es una de las tecnologías más importantes del siglo XXI. Ahora que podemos conectar objetos cotidianos, electrodomésticos, coches, termostatos, monitores de bebés, a Internet a través de dispositivos integrados, es posible una comunicación fluida entre personas, procesos y cosas.

Mediante la informática de bajo costo, la nube, big data, analítica y tecnologías móviles, las cosas físicas pueden compartir y recopilar datos con una mínima intervención humana. En este mundo hiperconectado, los sistemas digitales pueden grabar, supervisar y ajustar cada interacción entre las cosas conectadas. El mundo físico y el digital van de la mano y cooperan entre sí.[7]

![image](https://user-images.githubusercontent.com/111095716/195248385-99a9dbfc-5cde-4b81-ab5c-b2f3fd4d94ca.png)

Ventajas:
>Accede a la tecnología de sensores de bajo costo y potencia. 

>Conectividad. 

>Plataformas de informática en la nube. 

>Aprendizaje automático y analítica.

>Inteligencia artificial (IA) conversacional. 

**Wifi:**
Es simplemente una conexión a Internet que se comparte con varios dispositivos en una casa o negocio a través de un enrutador inalámbrico. El enrutador se conecta directamente al módem de Internet y funciona como un hub para transmitir la señal de Internet a todos los dispositivos habilitados para Wi-Fi. Esto te da flexibilidad para estar conectado a Internet siempre que estés dentro del área de cobertura de la red.[8]

![image](https://user-images.githubusercontent.com/111095716/195248505-a1dba8e1-f540-4659-a2ef-7ad54839263b.png)

**Comunicación serial:** se puede definir como interfaces serie transmiten sus datos un bit a la vez. Estas interfaces pueden operar con tan solo un cable, por lo general nunca más de cuatro. [9]

![image](https://user-images.githubusercontent.com/111095716/195248806-9928a738-f63a-4ed1-bb84-a6cd5a709600.png)

**Protocolo MQTT:**
Telemetry Transport, aunque en primer lugar fue conocido como Message Queing Telemetry Transport. Es un protocolo de comunicación máquina a máquina de tipo mensaje de cola, similar a la comunicación serial. Está basado en la pila TCP/IP como base para la comunicación. En el caso de MQTT cada conexión se mantiene abierta y se "reutiliza" en cada comunicación. Es una diferencia, por ejemplo, a una petición HTTP 1.0 donde cada transmisión se realiza a través de conexión.[10] Conocido como servicio de mensajería push con patrón publicador/suscriptor, como se puede apreciar en el siguiente esquema.

![image](https://user-images.githubusercontent.com/111095716/195249589-66b4ab0a-6e21-4a31-9351-beaf3a0badf2.png)

## Materiales

**Procesador ESP32:** dulo ESP32 es una solución de Wi-Fi/Bluetooth todo en uno, integrada y certificada que proporciona no solo la radio inalámbrica, sino también un procesador integrado con interfaces para conectarse con varios periféricos. El procesador en realidad tiene dos núcleos de procesamiento cuyas frecuencias operativas pueden controlarse independientemente entre 80 megahercios (MHz) y 240 MHz. Los periféricos del procesador facilitan la conexión a una variedad de interfaces externas como:[11]

![image](https://user-images.githubusercontent.com/111095716/195250173-f9e8cc55-45c6-48cd-8cb5-4739bfbe0cb5.png)

>Interfaz periférica serial (SPI)

>I2C

>Transmisor receptor asíncrono universal (UART)

>I2S

>Ethernet

>Tarjetas SD

>Interfaces táctiles y capacitivas

**Detector de gases MQ135:**
Es un sensor electroquímicos y varia su resistencia al exponerse a determinados gases. Su interior está formado por un calentador que es el encargado de aumentar la temperatura interna. Gracias a ello el sensor reacciona con los gases provocando un cambio en el valor de la resistencia. [12]

![image](https://user-images.githubusercontent.com/111095716/195250443-81e7dc07-7127-4709-9155-f715a9f0bdbd.png)


**Arduino:** posee tanto un software como hardware, ya que es un instrumento que va relacionado con una plataforma electrónica de código abierto utilizada para la creación de proyectos de la misma área. [5] El hardware está compuesto por una placa física programable y cables especiales para su uso. que transmitirá los datos al ordenador. Son caracterizadas por leer entradas, en el caso de esta práctica de sensores, o datos ingresados por el usuario.
> ![image](https://user-images.githubusercontent.com/111095716/184413530-75a08adf-509e-4c3d-a976-a23a1cb9c803.png)


**Protoboard:** es utilizada comom una herramienta para conectar fácilmente componentes eléctricos y cables entre sí. Tiene forma rectangular con agujeros en ella, donde van a ir conectados los cables el instrumentos para la implementacion.[6]
> ![image](https://user-images.githubusercontent.com/111095716/184414527-2e2fd53c-d40f-4c20-a148-a928f8563965.png)

**Módulo Bluetooth:** El Módulo Bluetoothse utiliza como instruemento para soportar conexiones inalámbricas a través del protocolo “Bluetooth”. En este caso se comporta como esclavo o maestro, lo que sirve para la conexión. Si algún dispositivo se conecta, el modulo transmite a este todos los datos que recibe desde un microcontrolador y viceversa. [7]
>![image](https://user-images.githubusercontent.com/111095716/190724009-39bc5c75-6eb4-4452-a068-022a362a9c38.png)

## Resultados y conclusiones
La comunicación establecida para mostrar datos en Ubidots requiere de una cierta frecuencia para mostrar los datos tomados por el sensor. En este caso para que simule una toma de datos bastante cercana al tiempo real es necesaria una frecuencia de 500 Hz. Para enviar la alerta, se utilizó la librería de Ubidots en Node-red, lo cual permitió hacer una relación directa con una cuenta bot en Telegram *Figura 2*. Por último para la medición de la calidad del aire, de acuerdo al dióxido de carbono, fue necesario configurar la sensibilidad del sensor, pues tiene un potenciómetro, lo cual permite leer ciertos gases especiales para lo cual está hecho el MQ135 *figura 1*. Para este caso se usó la configuración de sensibilidad para el CO2. En el exterior habitualmente los niveles de CO² se encuentran entre 300 y 400 ppm (partes por millón), pudiendo alcanzar en zonas urbanas valores de hasta 550 ppm. En los ambientes interiores no industriales como oficinas, escuelas y servicios en general se encuentran valores de 2.000 y hasta 3.000 ppm. Para los profesionales, el límite de exposiciones diarias de 8 horas es de 5.000 ppm. En exposiciones puntuales de una duración máxima de 15 min con un valor límite de 15.000 ppm. En el ámbito doméstico los valores ideales de dióxido de carbono en una vivienda son entre los 300 – 500 ppm, cuando se superan los valores de 1000 -1200 ppm hay que tomar medidas y ventilar todas las estancias. Para la configuración de la alerta tendría que configurarse dependiendo de el lugar donde se vaya a utilizar. En este caso se configuró la alerta entre 2000 ppm y 3000 ppm, para ambientes interiores. Para lograr mostrar el correcto funcionamiento de la alerta se estableció en un primer momento en 800 ppm pues el ambiente del aula de clase no estará en peligro en ningún momento.

![image](https://user-images.githubusercontent.com/111095716/197284538-95e4ab25-48f1-4bc9-a943-92516286a1bc.png)

>Figura 1

![image](https://user-images.githubusercontent.com/111095716/197284792-47574767-4d48-4815-98e7-7c707476bcaa.png)

>Figura 2 configuración sensor

![image](https://user-images.githubusercontent.com/111095716/197284792-47574767-4d48-4815-98e7-7c707476bcaa.png)

> Figura 3 código obtención datos sensor MQ135


## Bibliografía
>[1]
O. Weis, “Serial Port Monitor,” Electronic Team, Inc., 2022. https://www.eltima.com/es/article/rs485-communication-guide/#:~:text=La%20principal%20funci%C3%B3n%20de%20la,el%20otro%20su%20copia%20inversa. (accessed Sep. 01, 2022).

>[2]
“Modbus: Qué es y cómo funciona | Comunicaciones Industriales,” aula21 | Formación para la Industria, May 05, 2020. https://www.cursosaula21.com/modbus-que-es-y-como-funciona/ (accessed Sep. 01, 2022).

>[3]
“PROFIBUS: Qué es, cómo funciona y tipos | Comunicaciones Industriales,” aula21 | Formación para la Industria, Jan. 25, 2020. https://www.cursosaula21.com/que-es-profibus/ (accessed Sep. 01, 2022).

>[4]
E. Nieto, “Resistencias shunt. Qué son, cómo funcionan, y por qué debes conocerlas,” fidestec, Nov. 19, 2018. https://fidestec.com/blog/resistencias-shunt-que-son-como-funcionan/ (accessed Sep. 01, 2022).
‌
>[5]
Redacción, “Protoboard,” Descubrearduino.com, Mar. 09, 2020. https://descubrearduino.com/protoboard/ (accessed Aug. 12, 2022).‌

>[6]
“Sensor de Temperatura analógico LM35,” Naylamp Mechatronics - Perú, 2021. https://naylampmechatronics.com/sensores-temperatura-y-humedad/234-sensor-de-temperatura-analogico-lm35.html#:~:text=LM35%20es%20un%20sensor%20de,una%20precisi%C3%B3n%20de%200.5%C2%BAC. (accessed Aug. 12, 2022).
‌

‌>[7]
“¿Qué es el Internet de las cosas (IoT)?,” Oracle.com, 2014. https://www.oracle.com/co/internet-of-things/what-is-iot/ (accessed Oct. 07, 2022).
‌
‌>[8]
“¿Qué es Wi-Fi? | Definición, significado y explicación | Verizon Fios,” Verizon.com, 2020. https://espanol.verizon.com/info/definitions/wifi/ (accessed Oct. 07, 2022).
‌
>[9]
ecarletti, “¿Qué es la comunicación serie? | Robots Didácticos,” Robots-argentina.com.ar, Jun. 20, 2020. https://robots-argentina.com.ar/didactica/que-es-la-comunicacion-serie/ (accessed Oct. 12, 2022).


>[10]
GitHub, “¿Qué es MQTT? Su importancia como protocolo IoT,” Luis Llamas, Apr. 17, 2019. https://www.luisllamas.es/que-es-mqtt-su-importancia-como-protocolo-iot/ (accessed Oct. 12, 2022).
‌

>[11]
J. Beningo, “Cómo seleccionar y usar el módulo ESP32 con Wi-Fi/Bluetooth adecuado para una aplicación de IoT industrial,” Digi-Key Electronics, Jan. 21, 2020. https://www.digikey.com/es/articles/how-to-select-and-use-the-right-esp32-wi-fi-bluetooth-module (accessed Oct. 12, 2022).
‌

‌>[12]
Createc3D, “Kit de sensores de gas MQ para Arduino,” CREATEC4 S.C.A., 2022. https://createc3d.com/es/productos/1288-kit-sensores-de-gas-mq.html (accessed Oct. 12, 2022).
‌
>[13]
Neus Galobart, “Calidad del aire interior y supervisión del CO2,” Fontgas, Sep. 16, 2020. https://www.fontgas.com/blog/calidad-del-aire-y-supervision-del-co2/ (accessed Oct. 21, 2022).
‌
‌