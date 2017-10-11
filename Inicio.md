# Este es el wiki para el proyecto de Alerta Sísmica abierta.
La intención es hacer uso de tecnologías abiertas para que cualquier usuario de cualquier dispositivo conectado a una red de comunicaciones pueda tener una alerta temprana de sismos.

## El proyecto incluye 4 componentes básicos:

### Hardware Y software receptor.  

Hay dos _"fuentes de verdad"_ de la señal de alerta sísmica:
1. La señal emitida por los acelerómetros y sismógrafos en sitio gnéricamente denominados "sensores" por CIRES.  
Bajo determinados criterios estos sensores envían una señal (no se especifica claramente medio o protocolo). Dependiendo de la intensidad se generan alertas, definidas por el CIRES como "Alerta Pública si se espera un sismo de efectos fuertes y Alerta Preventiva para sismos moderados." sin definir las magnitudes. Dado que el total del proyecto CIRES está fondeado por el gobierno federal y el de CDMX, debería ser posible conseguir información específica al respecto.
2. La señal de alerta emitida en las frecuencias de NOAA: 162.400, 162.425, 162.450, 162.475, 162.500, 162.525 y 162.550 MegaHertz. En lo personal he experimentado con las frecuencias 162.450 MHz (canal 3), 162.500 MHz (canal 5) y 162.550 MHz (canal 7) pero no existe documentación abierta al respecto. Muy probablemente, pero tampoco documentado públicamente, se transmite un mensaje [SAME](http://www.nws.noaa.gov/directives/sym/pd01017012curr.pdf) (pdf) sin embargo no existe documentación pública de CIRES para ello.

### Hardware y software intermediario.
Recibirán y decodificarán cualesquiera de las señales de las fuentes de verdad, y las distribuirán a la nube.


### Servicios push de la nube.
Enviarán la alerta a dispositivos en la red de comunicaciones

### Software para dispositivos
Recibirá el push de la nube y activará las aplicaciones que deberían incluir dispositivos móviles y computadoras con diferentes sistemas operativos.