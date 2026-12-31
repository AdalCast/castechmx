# SteadKey (zhiyi7/steadkey)

Guía de CastechMX: https://adalcast.github.io/castechmx/steadkey/
Repositorio oficial: https://github.com/zhiyi7/steadkey
Licencia: Apache-2.0

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Convierte un ESP32-S3 en una llave USB parecida a una YubiKey 5C, para passkeys y códigos de un solo uso. En Windows también funciona por Bluetooth. Antes se llamaba BlueKey.

## Requisitos
- Placa ESP32-S3 SuperMini, o una RP2350-Zero para usarla solo por USB
- Cable USB de datos
- Chrome, Edge u otro navegador basado en Chromium

## Instalación, según el README oficial
Entra a steadkey.zhiyi-25c.workers.dev/flash, elige tu placa y la opción Full Partition Flash si es la primera vez. Para ponerla en modo de descarga, mantén BOOT, presiona RESET y suelta BOOT. No hay que soldar nada.

## Consideraciones
- El ESP32 no tiene el chip de seguridad aparte de una YubiKey
- Para usarla en serio, el repo pide armar tu propia versión y activar las protecciones de la placa
- No la dejes como la única forma de entrar a tus cuentas
- No está relacionado con Yubico
- Imagen: YubiKey 5 NFC de FelixLadd (Wikimedia Commons, CC BY-SA 4.0) y placa de espboards.dev (CC0)

## Lo que te pido
Quiero instalar y probar SteadKey (https://github.com/zhiyi7/steadkey).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Placa ESP32-S3 SuperMini, o una RP2350-Zero para usarla solo por USB; Cable USB de datos; Chrome, Edge u otro navegador basado en Chromium.
3. Usa solo instrucciones y descargas del repo de GitHub. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
