# ELV1 (emresurucu/ELV1)

Guía de CastechMX: https://adalcast.github.io/castechmx/elv1/
Repositorio oficial: https://github.com/emresurucu/ELV1
Licencia: MIT

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Un formato de video hecho desde cero para el ESP32-S3. Reproduce películas a 800x448, 24 cuadros por segundo y con sonido, sin hardware de video.

## Requisitos
- Una Waveshare ESP32-S3-Touch-LCD-7
- Un cable USB de datos en su puerto UART
- Python con esptool

## Instalación, según el README oficial
### Instalar la herramienta para flashear
```
pip install esptool
```
### Flashear la demo de 60 segundos (bájala de Releases)
```
python -m esptool --chip esp32s3 -b 921600 write_flash 0x0 ELV1-demo-flash.bin
```
Para películas completas, copia FILM.ELV a una tarjeta SD en FAT32 y flashea ELV1-player-sd.bin.

## Consideraciones
- H.265 comprime todavía mejor, pero este chip no lo aguanta
- Por ahora la demo es para la pantalla Waveshare de 7 pulgadas
- Flashear reemplaza el firmware de la placa

## Lo que te pido
Quiero instalar y probar ELV1 (https://github.com/emresurucu/ELV1).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Una Waveshare ESP32-S3-Touch-LCD-7; Un cable USB de datos en su puerto UART; Python con esptool.
3. Usa solo instrucciones y descargas de el repo de GitHub. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
4. Si hay que flashear una placa, avísame antes, porque se borra lo que tenga.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
