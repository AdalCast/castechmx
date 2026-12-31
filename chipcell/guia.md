# ChipCell (whstudio123/ChipCell)

Guía de CastechMX: https://adalcast.github.io/castechmx/chipcell/
Repositorio oficial: https://github.com/whstudio123/ChipCell
Licencia: GPL-3.0

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Una estación base LTE (una antena 4G) en un solo ESP32-S31. El mismo chip transmite la señal, autentica una SIM de pruebas y le sirve una página web a un celular por 4G.

## Requisitos
- Una placa ESP32-S31-Function-CoreBoard-1 (N16R16)
- Un celular con banda 41 y una SIM de pruebas programable
- Un laboratorio blindado y autorizado

## Instalación, según el README oficial
Los pasos para flashear el firmware y dar de alta la SIM están en docs/getting-started.md y docs/subscriber.md del repo.

## Consideraciones
- Transmitir en frecuencias de celular sin permiso está prohibido; el repo pide probarlo solo en un laboratorio blindado
- Es lento, unos 56 kbps de bajada, un celular a la vez, sin llamadas ni mensajes
- Todavía no se conecta con NoModem porque usan bandas distintas

## Lo que te pido
Quiero instalar y probar ChipCell (https://github.com/whstudio123/ChipCell).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Una placa ESP32-S31-Function-CoreBoard-1 (N16R16); Un celular con banda 41 y una SIM de pruebas programable; Un laboratorio blindado y autorizado.
3. Usa solo instrucciones y descargas de el repo de GitHub. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
4. Si hay que flashear una placa, avísame antes, porque se borra lo que tenga.
No lo pongas a transmitir. Solo explícame los pasos; transmitir solo se permite en un laboratorio blindado y autorizado.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
