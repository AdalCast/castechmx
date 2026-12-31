# Round Gauge (zhengnanli/round-gauge)

Guía de CastechMX: https://adalcast.github.io/castechmx/roundgauge/
Repositorio oficial: https://github.com/zhengnanli/round-gauge
Licencia: MIT

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Convierte un ESP32 con pantalla redonda en un medidor para el carro, con velocidad, revoluciones, temperaturas y un mapa sin internet.

## Requisitos
- Placa Waveshare ESP32-S3-Touch-AMOLED-1.75
- Un adaptador OBD con Bluetooth LE; lo hizo para el Vgate iCar Pro 2S
- Para el mapa, una tarjeta microSD en FAT32
- Para ubicación y navegación, un Android 13 o más nuevo con su aplicación

## Instalación, según el README oficial
### Con el archivo ya hecho, usando esptool
```
esptool --chip esp32s3 -p /dev/ttyACM0 write-flash 0x0 round-gauge-1.3.0.bin
```
Baja round-gauge-1.3.0.bin de la página de Releases. En Windows, el puerto es algo como COM3 en lugar de /dev/ttyACM0. Trae una demostración que se activa con BOOT y PWR al mismo tiempo, sin carro.

## Consideraciones
- Lo hizo para un Ford Mustang 2025; en otros carros lo básico debería funcionar
- La presión de llantas solo sale en Ford
- No lo toques mientras manejas

## Lo que te pido
Quiero instalar y probar Round Gauge (https://github.com/zhengnanli/round-gauge).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Placa Waveshare ESP32-S3-Touch-AMOLED-1.75; Un adaptador OBD con Bluetooth LE; lo hizo para el Vgate iCar Pro 2S; Para el mapa, una tarjeta microSD en FAT32; Para ubicación y navegación, un Android 13 o más nuevo con su aplicación.
3. Usa solo instrucciones y descargas del repo de GitHub. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
4. Si hay que flashear una placa, avísame antes, porque se borra lo que tenga.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
