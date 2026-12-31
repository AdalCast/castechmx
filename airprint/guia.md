# esp32-usb-to-airprint (ngxson/esp32-usb-to-airprint)

Guía de CastechMX: https://adalcast.github.io/castechmx/airprint/
Repositorio oficial: https://github.com/ngxson/esp32-usb-to-airprint
Licencia: MIT

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Un ESP32-S3 se conecta al USB de tu impresora vieja y se une a tu Wi-Fi. Imprimes desde iPhone, Mac, Android o Linux sin drivers, y si tiene escáner, escaneas desde el navegador.

## Requisitos
- Una placa ESP32-S3 con dos puertos USB-C
- Una impresora de la lista probada (algunas Canon PIXMA, Brother, HP Deskjet y Kyocera)
- PlatformIO para compilarlo

## Instalación, según el README oficial
### Compilar (crea el archivo .env)
```
pio run
```
### Datos que pones en .env
```
WIFI_SSID=tu-red
WIFI_PASSWORD=tu-contraseña
PRINTER_NAME=Mi impresora (ESP32)
HOSTNAME=mi-impresora
MODE=normal
```
Conecta el ESP32-S3 a tu compu por el puerto COM (no el que dice USB). Opcional, una pantalla OLED SSD1315 y una caja impresa en 3D.

## Consideraciones
- Solo sirve con ciertas impresoras; revisa la lista del repo antes de comprar la placa
- El programa lo compilas e instalas tú

## Lo que te pido
Quiero instalar y probar esp32-usb-to-airprint (https://github.com/ngxson/esp32-usb-to-airprint).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Una placa ESP32-S3 con dos puertos USB-C; Una impresora de la lista probada (algunas Canon PIXMA, Brother, HP Deskjet y Kyocera); PlatformIO para compilarlo.
3. Usa solo instrucciones y descargas de el repo de GitHub. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
4. Si hay que flashear una placa, avísame antes, porque se borra lo que tenga.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
