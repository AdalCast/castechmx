# OpenGame (nexu-io/opengame)

Guía de CastechMX: https://adalcast.github.io/castechmx/opengame/
Repositorio oficial: https://github.com/nexu-io/opengame
Sitio oficial: https://open-design.ai/studio/game
Licencia: Apache-2.0

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Le da a tu asistente de inteligencia artificial una colección de juegos que ya funcionan para que los cambies a tu gusto y los juegues en el navegador.

## Requisitos
- Git, Git LFS, npm y Node.js 22.18 o más nuevo
- Un asistente de programación compatible

## Instalación, según el README oficial
### Bajarlo y abrirlo en tu compu
```
git -c filter.lfs.process= -c filter.lfs.smudge= -c filter.lfs.required=false clone --depth 1 --single-branch --branch main https://github.com/nexu-io/opengame.git
cd opengame
git lfs install --local --skip-smudge
npm ci
npm run build:studio
npm start
```
La primera vez que abres un juego, baja sus archivos. También tiene una versión en la nube, que es un servicio aparte.

## Consideraciones
- Se anuncia con ganar 100 mil dólares con tu primer juego, y eso nadie lo puede garantizar
- Gasta el uso de tu asistente

## Lo que te pido
Quiero instalar y probar OpenGame (https://github.com/nexu-io/opengame).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Git, Git LFS, npm y Node.js 22.18 o más nuevo; Un asistente de programación compatible.
3. Usa solo instrucciones y descargas del repo de GitHub o de https://open-design.ai/studio/game. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
