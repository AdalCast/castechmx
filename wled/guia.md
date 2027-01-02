# WLED (wled/WLED)

Guía de CastechMX: https://adalcast.github.io/castechmx/wled/
Repositorio oficial: https://github.com/wled/WLED
Sitio oficial: https://kno.wled.ge
Licencia: EUPL-1.2

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Controla tiras y paneles de luces LED desde el celular o la compu, con un ESP32. Trae más de 200 efectos y más de 50 paletas de colores.

## Requisitos
- Una placa ESP32 y un cable USB de datos
- Una tira de luces direccionable, como la WS2812B
- Una fuente de poder del voltaje de tu tira, con su fusible
- Una compu con Chrome o Edge para instalarlo

## Instalación, según el README oficial
Entra a install.wled.me, que tiene español, conecta la placa por USB y presiona Instalar. Luego conéctate a la red WLED-AP con la contraseña wled1234 y ponle los datos de tu wifi. En un ESP32, el cable de datos de la tira va en el pin 16. Une la tierra de la placa con la de la tira.

## Consideraciones
- Cambia la contraseña wled1234, porque es la misma en todos
- Una tira larga gasta mucha corriente; no la alimentes desde la placa
- Si tienes epilepsia fotosensible, el proyecto recomienda no usarlo

## Lo que te pido
Quiero instalar y probar WLED (https://github.com/wled/WLED).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Una placa ESP32 y un cable USB de datos; Una tira de luces direccionable, como la WS2812B; Una fuente de poder del voltaje de tu tira, con su fusible; Una compu con Chrome o Edge para instalarlo.
3. Usa solo instrucciones y descargas del repo de GitHub o de https://kno.wled.ge. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
4. Si hay que flashear una placa, avísame antes, porque se borra lo que tenga.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
