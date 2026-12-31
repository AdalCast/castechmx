# echo-dot-assist (Gamer92000/echo-dot-assist)

Guía de CastechMX: https://adalcast.github.io/castechmx/echodot/
Repositorio oficial: https://github.com/Gamer92000/echo-dot-assist
Licencia: MIT

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Convierte el Echo Dot 2 y 3, el Echo de segunda generación y otros en satélites de voz de Home Assistant. Conserva el micrófono y la palabra para despertarlo, pero cambia Alexa por Home Assistant.

## Requisitos
- Home Assistant
- Una compu con Linux (sirve una USB en vivo) con adb, fastboot, python3, make, unzip y debugfs
- Que el Echo no se haya actualizado; no lo configures con la app de Alexa

## Instalación, según el README oficial
### Instalación guiada (desde la carpeta del repo)
```
scripts/setup.sh
```
El script hace todo menos el desbloqueo, que haces a mano siguiendo el hilo de XDA de tu modelo. Borra el Echo, por eso te pide escribir "yes" antes.

## Consideraciones
- Primero hay que desbloquearlo; en algunos modelos hay que abrirlo o soldar
- Si sale mal, el Echo se puede quedar inservible
- Su autor avisa que lo programó con IA y que nadie lo ha auditado

## Lo que te pido
Quiero instalar y probar echo-dot-assist (https://github.com/Gamer92000/echo-dot-assist).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Home Assistant; Una compu con Linux (sirve una USB en vivo) con adb, fastboot, python3, make, unzip y debugfs; Que el Echo no se haya actualizado; no lo configures con la app de Alexa.
3. Usa solo instrucciones y descargas de el repo de GitHub. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
4. Si hay que flashear una placa, avísame antes, porque se borra lo que tenga.
El desbloqueo del Echo lo hago yo a mano. Antes de borrar el Echo, espera a que yo lo confirme.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
