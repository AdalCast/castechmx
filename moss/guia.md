# MOSS-TTS-Nano (OpenMOSS/MOSS-TTS-Nano)

Guía de CastechMX: https://adalcast.github.io/castechmx/moss/
Repositorio oficial: https://github.com/OpenMOSS/MOSS-TTS-Nano
Sitio oficial: https://www.moss-ai.com/models/moss-tts-nano
Licencia: Apache-2.0

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Un modelo abierto de 100 millones de parámetros que convierte texto en voz y clona una voz con unos segundos de grabación. Corre en tiempo real en el procesador, sin tarjeta de video.

## Requisitos
- Python 3.12 (recomiendan un entorno limpio con Conda)

## Instalación, según el README oficial
### Instalar con Conda
```
conda create -n moss-tts-nano python=3.12 -y
conda activate moss-tts-nano
git clone https://github.com/OpenMOSS/MOSS-TTS-Nano.git
cd MOSS-TTS-Nano
pip install -r requirements.txt
pip install -e .
```
Si falla la instalación de pynini o WeTextProcessing, el README trae los pasos para instalarlos primero.

## Consideraciones
- La única muestra en español que publicaron se hizo copiando una voz grabada en inglés
- Si vas a clonar una voz, que sea la tuya o con permiso

## Lo que te pido
Quiero instalar y probar MOSS-TTS-Nano (https://github.com/OpenMOSS/MOSS-TTS-Nano).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Python 3.12 (recomiendan un entorno limpio con Conda).
3. Usa solo instrucciones y descargas del repo de GitHub o de https://www.moss-ai.com/models/moss-tts-nano. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
