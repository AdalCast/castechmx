# apple-hid-agent (chenshaorong0118/apple-hid-agent)

Guía de CastechMX: https://adalcast.github.io/castechmx/applehid/
Repositorio oficial: https://github.com/chenshaorong0118/apple-hid-agent
Sitio oficial: https://chenshaorong0118.github.io/apple-hid-agent/
Licencia: GPL-3.0

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Un ESP32-S3 se hace pasar por pantalla táctil y teclado Bluetooth de tu iPhone o iPad, y una IA en tu computadora ve la pantalla y lo usa por ti.

## Requisitos
- Una computadora con Linux
- Un ESP32-S3 con 4 MB de flash o más (unos 4 dólares) y un cable USB de datos
- Python 3.11 o más nuevo, UxPlay y GStreamer
- En el iPhone, Accesibilidad → Zoom en 1×

## Instalación, según el README oficial
### Instalar en Linux
```
git clone https://github.com/chenshaorong0118/apple-hid-agent && cd apple-hid-agent
bash install.sh
```
El ESP32-S3 se flashea desde su Web Flasher en el navegador; después emparejas "iHIDCore-Hub" por Bluetooth.

## Consideraciones
- Le das a una IA las manos de tu teléfono
- Flashear borra el firmware que tenga tu ESP32-S3

## Lo que te pido
Quiero instalar y probar apple-hid-agent (https://github.com/chenshaorong0118/apple-hid-agent).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Una computadora con Linux; Un ESP32-S3 con 4 MB de flash o más (unos 4 dólares) y un cable USB de datos; Python 3.11 o más nuevo, UxPlay y GStreamer; En el iPhone, Accesibilidad → Zoom en 1×.
3. Usa solo instrucciones y descargas del repo de GitHub o de https://chenshaorong0118.github.io/apple-hid-agent/. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
4. Si hay que flashear una placa, avísame antes, porque se borra lo que tenga.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
