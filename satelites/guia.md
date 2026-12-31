# ESP32 Space Observatory (Keven-Crick/esp32-space-observatory)

Guía de CastechMX: https://adalcast.github.io/castechmx/satelites/
Repositorio oficial: https://github.com/Keven-Crick/esp32-space-observatory
Sitio oficial: https://listentospace.com/
Licencia: GPL-3.0

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Escucha satélites con una placa ESP32-C6 de unos 5 dólares y una antena de calcomanía en la ventana. Decodifica Starlink Direct to Cell, LTE y 5G, y lo muestra en una página con el cielo en 3D. Solo escucha.

## Requisitos
- Una Seeed XIAO ESP32-C6 o un ESP32-S3 con USB nativo
- Un cable USB-C de datos y una ventana con vista al cielo
- Una Raspberry Pi, una compu con Linux o una Mac, con Python 3.11 o más nuevo

## Instalación, según el README oficial
### Pruébalo sin placa, en modo demo
```
git clone https://github.com/Keven-Crick/esp32-space-observatory.git && cd esp32-space-observatory
python3 observatory/server.py --demo
```
Después abre http://127.0.0.1:8080. Para la placa, baja el archivo de tu chip de la página de Releases y flashéalo con esptool o desde listentospace.com en Chrome o Edge.

## Consideraciones
- Los satélites solo se han decodificado sobre Estados Unidos, en una sola frecuencia
- El autor advierte que tus datos dicen dónde vives
- Flashear reemplaza lo que tenga la placa

## Lo que te pido
Quiero instalar y probar ESP32 Space Observatory (https://github.com/Keven-Crick/esp32-space-observatory).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Una Seeed XIAO ESP32-C6 o un ESP32-S3 con USB nativo; Un cable USB-C de datos y una ventana con vista al cielo; Una Raspberry Pi, una compu con Linux o una Mac, con Python 3.11 o más nuevo.
3. Usa solo instrucciones y descargas del repo de GitHub o de https://listentospace.com/. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
4. Si hay que flashear una placa, avísame antes, porque se borra lo que tenga.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
