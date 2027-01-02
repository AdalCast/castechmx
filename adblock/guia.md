# C3 AdBlock (M-Abozaid/esp32-c3-adblock)

Guía de CastechMX: https://adalcast.github.io/castechmx/adblock/
Repositorio oficial: https://github.com/M-Abozaid/esp32-c3-adblock
Licencia: MIT

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Convierte una placa ESP32 barata en un bloqueador de anuncios para tu red. Cuando un aparato pregunta por la dirección de un anuncio, la placa no se la da.

## Requisitos
- Una placa ESP32-C3, ESP32 clásica o ESP8266, con 4 MB de memoria
- Python 3 y una versión reciente de PlatformIO
- Un cargador USB estable, o el puerto USB de tu módem

## Instalación, según el README oficial
### Bajar el repo y preparar tus contraseñas
```
git clone https://github.com/M-Abozaid/esp32-c3-adblock.git
cd esp32-c3-adblock
cp src/secrets.example.h src/secrets.h
```
### Armar la lista e instalar (ESP32-C3)
```
python3 tools/build_blocklist.py data/blocklist.bin
pio run -t upload
pio run -t uploadfs
```
Antes de instalar, abre src/secrets.h y cambia WEB_USER, WEB_PASS y OTA_PASS. En un ESP32 clásico, agrega "-e esp32dev" a los dos comandos de pio. Después entra a la red C3-AdBlock que crea la placa para darle tu wifi, y pon su dirección IP como DNS en tu módem o en cada aparato.

## Consideraciones
- No quita los anuncios de YouTube, porque salen del mismo lugar que los videos
- Si tu módem también reparte un DNS por IPv6, los aparatos se lo pueden saltar
- Si la placa se apaga y es tu único DNS, te quedas sin navegar
- Su página no usa conexión cifrada; úsala solo en tu red de confianza

## Lo que te pido
Quiero instalar y probar C3 AdBlock (https://github.com/M-Abozaid/esp32-c3-adblock).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Una placa ESP32-C3, ESP32 clásica o ESP8266, con 4 MB de memoria; Python 3 y una versión reciente de PlatformIO; Un cargador USB estable, o el puerto USB de tu módem.
3. Usa solo instrucciones y descargas del repo de GitHub. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
4. Si hay que flashear una placa, avísame antes, porque se borra lo que tenga.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
