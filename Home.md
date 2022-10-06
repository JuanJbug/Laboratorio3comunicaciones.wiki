# Guia 3 Laboratotio de comunicaciones 
# Comunicaciones IOT servicios
## Edilson José Martinez Valbuena
## Juan José Martinez Parra
## Michael Andrés Garzón Barbosa
## Daniel Roberto Beltrán Rodriguez

# Bus de campo

## Descripción

Para esta entrega de laboratorio se busca conectar mínimo dos microcontroladores, en este caso dos arduinos a través del estándar de comunicación RS-485 (utilizando como módulo rs485 por cada uno). Un arduino actuará como microcontrolador maestro y el otro como microcontrolador esclavo. El maestro se tendrá la función de comunicarse con el computador a través de USB y realizará la medición de corriente eléctrica de un motor DC didáctico (operando sin carga) a través de una resistencia shunt. El valor de la corriente eléctrica la transmite por RS-485 al esclavo y este indicará el valor en el display que opere por el protocolo I2C. Adicionalmente se utiliza un módulo Bluetooth que ayudará con la conexión de la aplicación móvil realizada en appInventor, este módulo estará conectado al microcontrolador maestro y enviará los datos al computador.  

## Esquema
![image](https://user-images.githubusercontent.com/111095716/194341079-a268979d-776f-49a4-b9d1-9019f2de1762.png)


## Conceptos teóricos

**Resistencia Shunt:** las resistencias shunt son resistencias normales, usadas para medir la corriente en este caso de la resistencia del motor, de forma indirecta. Con la tensión que hay en sus extremos, se puede calcular la corriente que la atraviesa con ley de Ohm. Para esta practica es bastante eficiente pues resulta complejo colocar un amperímetro para medir la resistencia del motor. [4]

![image](https://user-images.githubusercontent.com/111095716/187826971-2fa3f84f-5a29-42e4-ae74-67e60d1bfd36.png)

**Modbus:** 
El Modbus es un protocolo de comunicación industrial abierto, utilizado para transmitir información entre dispositivos electrónicos conectados a un mismo bus. Desarrollado por Modicon en los años 70 para la comunicaciónd de los PLCs de la empresa. Modbus utilzia la arquitectura maestro esclavo, en nuestro caso los dos arduinos, donde uno responde al otro con datos específicos, para nosotros el dato de medicón y su muestra.[2]

Hay varias versiones del protocolo:

_**Modbus RTU:**_ es el más común y pueden intercambiar información a través de comunicaciones en serie, utilizando la codificación binaria y de verificación de errores, transmitiendo los datos en 8 bits y de 1200 baudios a 115000 baudios.

![image](https://user-images.githubusercontent.com/111095716/187823424-230b6e71-1a6e-474e-b244-6efeacddba3d.png)

_**Modbus ASCII:**_ siendo la más antigua y expresada en caracteres hexadecimales, es uno de los más obsoletos por su optimización y manera de usar:

![image](https://user-images.githubusercontent.com/111095716/187822634-efcb0c00-9488-4f41-ad97-57629787e0ca.png)

_**Modbus TCP:**_ se creó para relacionar estructuras LAN y aumentar el número de unidades que se conectaban a una misma red, basando su importancia en la dirección IP.

![image](https://user-images.githubusercontent.com/111095716/187823484-0f33f7fa-13f4-4b4b-beb1-6efe5b9be2cf.png)

_**Modbus plus:**_ protocolo multipropósito que combina alta velocidad, comunicación pear to pear y facil instalación. Se enfoca en el protocolo multipunto, haciendo que cuente con una velocidad de 1MBIT por segundo y es bastante utilizado en el RS485.

![image](https://user-images.githubusercontent.com/111095716/187823229-f2d7bc25-549c-4cc4-a7b1-a641fecbed09.png)


**Profibus:**
es un standar de red digital de campo abierto (bus de campo), que se encarga de la comunicación entre los sensores de campo y el sistema de control o los microcontroladores. Se inicia como proyecto para automatización e interfuncionalidad de comunicaciones en 21 paises, para enfocarse en la conexión controlada entre dispositivo maestro y esclavo.[3]

_**Profibus FMS:**_ es un protocolo complejo obsoleto, diseñado para ofrecer un gran número de aplicaciones y comunicaciones a nivel de célula, con un propósito general e intercambio acíclico de datos.

_**Profibus DP:**_ Se enfoca en la alta velocidad y costo reducido, con intercambio de datos cíclico, transferencia de pequeñas cantidades de datos y diseño especial enfocado en la comunicación entre los sistemas de control de automatización y las entradas/salidas distribuidas en el proceso de manufactura.

_**Profibus PA:**_ Se puede referenciar como la ampliación o actualización del profibus DP, con una tecnología apta para ambientes peligrosos y con riesgo de explosión, permitiendo la conexión entre sensores y actuadores a una línea de bus común en áreas especialmente protegidas. Tiene el objetivo de comunicar datos y energía en el bus mediante el uso de 3 conductores.

![image](https://user-images.githubusercontent.com/111095716/187824415-5f360bf4-292b-427b-bace-2ff421793869.png)

## Materiales

**Arduino:** posee tanto un software como hardware, ya que es un instrumento que va relacionado con una plataforma electrónica de código abierto utilizada para la creación de proyectos de la misma área. [5] El hardware está compuesto por una placa física programable y cables especiales para su uso. que transmitirá los datos al ordenador. Son caracterizadas por leer entradas, en el caso de esta práctica de sensores, o datos ingresados por el usuario.
> ![image](https://user-images.githubusercontent.com/111095716/184413530-75a08adf-509e-4c3d-a976-a23a1cb9c803.png)


**Protoboard:** es utilizada comom una herramienta para conectar fácilmente componentes eléctricos y cables entre sí. Tiene forma rectangular con agujeros en ella, donde van a ir conectados los cables el instrumentos para la implementacion.[6]
> ![image](https://user-images.githubusercontent.com/111095716/184414527-2e2fd53c-d40f-4c20-a148-a928f8563965.png)

**Módulo Bluetooth:** El Módulo Bluetoothse utiliza como instruemento para soportar conexiones inalámbricas a través del protocolo “Bluetooth”. En este caso se comporta como esclavo o maestro, lo que sirve para la conexión. Si algún dispositivo se conecta, el modulo transmite a este todos los datos que recibe desde un microcontrolador y viceversa. [7]
>![image](https://user-images.githubusercontent.com/111095716/190724009-39bc5c75-6eb4-4452-a068-022a362a9c38.png)

## Resultados

**Código arduino**

![image](https://user-images.githubusercontent.com/111095716/190728127-944852ca-48a1-4336-9533-8504469cdffc.png)

![image](https://user-images.githubusercontent.com/111095716/190728168-940263fa-65cd-437b-8d86-5c887ed2db99.png)

**Código App Inventor**

![image](https://user-images.githubusercontent.com/111095716/190728056-4cb4832f-cb6c-46ea-b677-dc3fc2405d83.png)

![image](https://user-images.githubusercontent.com/111095716/190728092-f56b2352-0d86-40d0-b3c4-b0bf5d885f95.png)

**Montaje**
![image](https://user-images.githubusercontent.com/111095716/190728001-e5c7c52e-8810-4331-b7fe-309f1c1ac822.png)

## Conclusiones

Se puede observar que al conectar los dos microcontroladores, en este caso dos arduinos a través del estándar de comunicación RS-485. Un arduino logra establecer una conexión donde uno actua como microcontrolador maestro y el otro como microcontrolador esclavo. El maestro comunica al computador con el motor y  la resistencia shunt (4.84 Ohms), lo cual permite una medición de corriente eléctrica de un motor DC didáctico. El valor de la corriente eléctrica la transmite por RS-485 al esclavo y se indica en mAmperes en el display por el protocolo I2C. Adicionalmente se utiliza un módulo Bluetooth que ayuda con la conexión de la aplicación móvil realizada en appInventor, donde permite ver también el valor de la corriente medida. Se pudo observar que los valores obtenidos en mAmperes en promedio son de 150 mA y al medirlo con el amperímetro de 190 mA, pues los efectos de los materiales que hay en la protoboard como cables, protocolos y LSD, tienen cierta resistividad, de allí la disminución de la corriente mostrada en la aplicación y display.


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
> [5] Redacción, “Protoboard,” Descubrearduino.com, Mar. 09, 2020. https://descubrearduino.com/protoboard/ (accessed Aug. 12, 2022).‌

> [6] “Sensor de Temperatura analógico LM35,” Naylamp Mechatronics - Perú, 2021. https://naylampmechatronics.com/sensores-temperatura-y-humedad/234-sensor-de-temperatura-analogico-lm35.html#:~:text=LM35%20es%20un%20sensor%20de,una%20precisi%C3%B3n%20de%200.5%C2%BAC. (accessed Aug. 12, 2022).
‌
‌
‌