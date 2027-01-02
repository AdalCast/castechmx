# rea-video (JuneYaooo/rea-video)

Guía de CastechMX: https://adalcast.github.io/castechmx/reavideo/
Repositorio oficial: https://github.com/JuneYaooo/rea-video
Sitio oficial: https://www.reavideo.ai/
Licencia: Apache-2.0

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Analiza un video toma por toma para decirte si se grabó con cámara, lo generó una inteligencia artificial o se hizo con código, y cómo podrías rehacerlo.

## Requisitos
- Un asistente que pueda correr comandos, como Claude Code o Codex
- ffmpeg y Python 3.10 o más nuevo

## Instalación, según el README oficial
### En Claude Code
```
claude plugin marketplace add JuneYaooo/rea-video
claude plugin install rea-video@rea-video
```
### O dile esto a tu asistente
```
Install https://github.com/JuneYaooo/rea-video, then break down this video: /ruta/de/tu/video.mp4
```
Te entrega un reporte para ti y un archivo VIDEO.md para tu asistente. Con un modelo que vea video, como Gemini, acierta más.

## Consideraciones
- Se equivoca; en una prueba suya marcó como inteligencia artificial el 35% de un video real antes de la segunda revisión
- Los reportes salen en inglés o chino
- No uses el video de alguien más sin permiso

## Lo que te pido
Quiero instalar y probar rea-video (https://github.com/JuneYaooo/rea-video).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Un asistente que pueda correr comandos, como Claude Code o Codex; ffmpeg y Python 3.10 o más nuevo.
3. Usa solo instrucciones y descargas del repo de GitHub o de https://www.reavideo.ai/. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
