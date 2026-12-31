# Stem Fission (facebookresearch/stem-fission)

Guía de CastechMX: https://adalcast.github.io/castechmx/stemfission/
Repositorio oficial: https://github.com/facebookresearch/stem-fission
Licencia: MIT

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Separa una canción en cuatro archivos, que son la voz, la batería, el bajo y todo lo demás. Es un modelo de Meta que corre en tu computadora.

## Requisitos
- Python 3.11 o más nuevo
- uv para instalarlo
- Tarjeta de video, muy recomendada; 4 GB para el modelo chico y 7 GB para el grande
- 1.8 GB de espacio para el modelo chico o 4.1 GB para el grande

## Instalación, según el README oficial
### Instalar
```
uv tool install --python 3.12 git+https://github.com/facebookresearch/stem-fission
```
### Separar una canción con el modelo chico
```
stem-fission song.wav --model v1-Small --output-dir stems
```
### Sacar solo la voz, más rápido y con menos calidad
```
stem-fission song.wav --stems vocals --quality medium
```
Si la terminal no encuentra stem-fission, corre uv tool update-shell y ábrela otra vez. Los archivos WAV funcionan directo; para MP3 o FLAC hay que instalar lo que pide TorchCodec. La primera vez descarga el modelo.

## Consideraciones
- No trae ventana ni botones, se usa con comandos
- Separar una canción no te da permiso de publicarla

## Lo que te pido
Quiero instalar y probar Stem Fission (https://github.com/facebookresearch/stem-fission).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Python 3.11 o más nuevo; uv para instalarlo; Tarjeta de video, muy recomendada; 4 GB para el modelo chico y 7 GB para el grande; 1.8 GB de espacio para el modelo chico o 4.1 GB para el grande.
3. Usa solo instrucciones y descargas del repo de GitHub. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
