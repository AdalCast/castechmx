# Fresnel Guard (adriancubasalvarez/fresnel-guard)

Guía de CastechMX: https://adalcast.github.io/castechmx/fresnel/
Repositorio oficial: https://github.com/adriancubasalvarez/fresnel-guard
Sitio oficial: https://adriancubasalvarez.github.io/fresnel-guard/
Licencia: GPL-3.0

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Una barrera invisible con dos ESP32. Uno manda 100 paquetes de Wi-Fi por segundo y otro con pantalla vigila la línea entre los dos; cuando alguien cruza, avisa. Con un tercer ESP32 sabe si alguien viene o se va.

## Requisitos
- Receptor: Freenove FNK0104 (versión 2.8 pulgadas IPS Touch) o Freenove CYD FNK0114F
- Emisor: un ESP32 clásico, S3 o C3 (dos para saber la dirección)
- Corriente USB en cada placa
- Chrome o Edge en una computadora para instalarlo

## Instalación, según el README oficial
### Con PlatformIO (receptor Freenove FNK0104 y emisor ESP32 clásico)
```
pio run -e receptor -t upload
pio run -e emisor_esp32 -t upload
```
También se instala desde el navegador con la página de docs/install del repo. Pon las placas a 2 metros o más, a la altura de la cintura, y toca Calibrate.

## Consideraciones
- Es un aviso, no una alarma de seguridad
- No usa tu router ni lee tus datos
- Lo de saber si alguien viene o se va solo se ha probado con señal simulada
- Úsalo en tu casa y avísales a quienes viven contigo

## Lo que te pido
Quiero instalar y probar Fresnel Guard (https://github.com/adriancubasalvarez/fresnel-guard).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Receptor: Freenove FNK0104 (versión 2.8 pulgadas IPS Touch) o Freenove CYD FNK0114F; Emisor: un ESP32 clásico, S3 o C3 (dos para saber la dirección); Corriente USB en cada placa; Chrome o Edge en una computadora para instalarlo.
3. Usa solo instrucciones y descargas del repo de GitHub o de https://adriancubasalvarez.github.io/fresnel-guard/. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
4. Si hay que flashear una placa, avísame antes, porque se borra lo que tenga.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
