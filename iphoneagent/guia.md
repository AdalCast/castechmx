# ESP32 iPhone Agent (onehumanbeing/esp32-iphone-agent)

Guía de CastechMX: https://adalcast.github.io/castechmx/iphoneagent/
Repositorio oficial: https://github.com/onehumanbeing/esp32-iphone-agent
Sitio oficial: https://manina.ai/llm?ref=github
Licencia: MIT

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Una placa de unos 7 dólares es los ojos (recibe la pantalla por AirPlay) y las manos (mueve el puntero como un mouse) de una IA que usa tu iPhone como una persona, sin jailbreak. También sirve con Android.

## Requisitos
- Una placa ESP32-S3 (recomiendan la Seeed Studio XIAO ESP32S3 con antena externa)
- Un cable USB-C de datos
- iPhone con iOS 16.4 o más nuevo y la app Manina AI
- Un modelo de visión (su línea gratis, su API o uno compatible con OpenAI)

## Instalación, según el README oficial
Flashea la placa desde Chrome o Edge en manina.ai/install (unos 30 segundos) y sigue la guía de la app.

## Consideraciones
- La IA no corre en la placa; la app manda tu pantalla a un modelo en internet
- Su línea gratis a veces se satura; cada paso tarda unos segundos
- Lo hace Manina AI, que también vende su API
- Sigue solo las instrucciones del repo o de manina.ai; nunca comandos de instalación que te pongan en comentarios

## Lo que te pido
Quiero instalar y probar ESP32 iPhone Agent (https://github.com/onehumanbeing/esp32-iphone-agent).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Una placa ESP32-S3 (recomiendan la Seeed Studio XIAO ESP32S3 con antena externa); Un cable USB-C de datos; iPhone con iOS 16.4 o más nuevo y la app Manina AI; Un modelo de visión (su línea gratis, su API o uno compatible con OpenAI).
3. Usa solo instrucciones y descargas del repo de GitHub o de https://manina.ai/llm?ref=github. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
4. Si hay que flashear una placa, avísame antes, porque se borra lo que tenga.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
