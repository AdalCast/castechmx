# figOS (lcoutodemos/figOS)

Guía de CastechMX: https://adalcast.github.io/castechmx/figos/
Repositorio oficial: https://github.com/lcoutodemos/figOS
Licencia: Apache-2.0

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Es un sistema para ESP32-S3 con pantalla redonda táctil, con carátula, aplicaciones, notificaciones y ajustes, al estilo de un reloj inteligente.

## Requisitos
- Una de sus dos placas: Waveshare ESP32-S3-Touch-AMOLED-1.75C de 32 MB o CrowPanel de 1.28 pulgadas con perilla
- Para instalarlo en la placa, ESP-IDF 5.5.2
- Para el simulador, una Mac o Windows

## Instalación, según el README oficial
### Probarlo en tu compu, sin placa
```
git clone https://github.com/lcoutodemos/figOS figos && cd figos
bin/figos doctor
bin/figos sim
```
### Instalarlo en la placa
```
bin/figos doctor --board
bin/figos-board flash
```
En Windows, los mismos comandos se escriben como bin\figos.

## Consideraciones
- Es una versión de prueba
- No tiene Bluetooth ni recibe las notificaciones de tu celular
- En Linux el simulador casi no está probado

## Lo que te pido
Quiero instalar y probar figOS (https://github.com/lcoutodemos/figOS).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Una de sus dos placas: Waveshare ESP32-S3-Touch-AMOLED-1.75C de 32 MB o CrowPanel de 1.28 pulgadas con perilla; Para instalarlo en la placa, ESP-IDF 5.5.2; Para el simulador, una Mac o Windows.
3. Usa solo instrucciones y descargas del repo de GitHub. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
4. Si hay que flashear una placa, avísame antes, porque se borra lo que tenga.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
