# Blood Browser (context-dot-dev/blood-browser)

Guía de CastechMX: https://adalcast.github.io/castechmx/blood/
Repositorio oficial: https://github.com/context-dot-dev/blood-browser
Sitio oficial: https://bloodbrowser.context.dev
Licencia: MIT

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Un navegador de 26 MB para programas. Le das una dirección y te regresa el texto, los enlaces, una captura o un PDF.

## Requisitos
- Linux de 64 bits, Mac con Apple Silicon o Windows de 64 bits
- En Windows y en Linux x64, un procesador con AVX2

## Instalación, según el README oficial
### Probarlo con Node, sin instalarlo
```
npx -y @context-dot-dev/blood-browser@latest html example.com
```
### Sacar una captura, ya instalado
```
blood-browser screenshot example.com -o page.png
```
Los pasos para instalarlo en cada sistema están en su README. No funciona en una Raspberry Pi 4 con el archivo ya hecho.

## Consideraciones
- En páginas pesadas, a veces gana Chrome
- Antes de sacar datos de un sitio, revisa que sus reglas lo permitan

## Lo que te pido
Quiero instalar y probar Blood Browser (https://github.com/context-dot-dev/blood-browser).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Linux de 64 bits, Mac con Apple Silicon o Windows de 64 bits; En Windows y en Linux x64, un procesador con AVX2.
3. Usa solo instrucciones y descargas del repo de GitHub o de https://bloodbrowser.context.dev. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
