# Agent Sprite Forge (0x0funky/agent-sprite-forge)

Guía de CastechMX: https://adalcast.github.io/castechmx/spriteforge/
Repositorio oficial: https://github.com/0x0funky/agent-sprite-forge
Sitio oficial: https://asf.suixu.ai
Licencia: MIT

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Son skills para tu asistente de inteligencia artificial que convierten un pedido en arte para videojuegos 2D, con personajes y sus movimientos, mapas y hasta juegos completos que se juegan en el navegador.

## Requisitos
- Una suscripción de Codex, Grok o Antigravity. Claude Code dirige, pero necesita a uno de ellos para dibujar
- Python
- Para clips de video, ffmpeg 5.1 o más nuevo; para las batallas HD-2D, Blender 4.2 o más nuevo

## Instalación, según el README oficial
### En Codex
```
codex plugin marketplace add 0x0funky/agent-sprite-forge --sparse .agents/plugins --sparse skills
codex plugin add agent-sprite-forge@agent-sprite-forge
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"
```
### En Claude Code
```
claude plugin marketplace add 0x0funky/agent-sprite-forge --sparse .claude-plugin skills
claude plugin install agent-sprite-forge@agent-sprite-forge
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"
```
Después de instalarlo, abre una sesión nueva y pide lo que quieres, por ejemplo un personaje que corra y salte.

## Consideraciones
- No es rápido; en sus pruebas, animar una patada tardó desde 13 minutos hasta 101
- Gasta el límite de imágenes de tu suscripción

## Lo que te pido
Quiero instalar y probar Agent Sprite Forge (https://github.com/0x0funky/agent-sprite-forge).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Una suscripción de Codex, Grok o Antigravity. Claude Code dirige, pero necesita a uno de ellos para dibujar; Python; Para clips de video, ffmpeg 5.1 o más nuevo; para las batallas HD-2D, Blender 4.2 o más nuevo.
3. Usa solo instrucciones y descargas del repo de GitHub o de https://asf.suixu.ai. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
