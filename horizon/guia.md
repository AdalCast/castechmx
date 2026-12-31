# Horizon (Thysrael/Horizon)

Guía de CastechMX: https://adalcast.github.io/castechmx/horizon/
Repositorio oficial: https://github.com/Thysrael/Horizon
Sitio oficial: https://www.horizon1123.top
Licencia: MIT

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Junta noticias de Hacker News, Reddit, Telegram, GitHub y páginas con RSS, califica cada nota del 0 al 10 con inteligencia artificial y te arma un resumen diario.

## Requisitos
- Python 3.11.5 o más nuevo y uv
- Un modelo de inteligencia artificial, de paga como OpenAI o Gemini, o gratis en tu compu con Ollama

## Instalación, según el README oficial
### Instalar
```
git clone https://github.com/Thysrael/Horizon.git
cd Horizon
uv sync
```
### Configurar tus temas
```
uv run horizon-wizard
```
### Hacer el resumen
```
uv run horizon
```
Los resúmenes se guardan en la carpeta data/summaries. También puedes pedirle a tu asistente que lo instale con su skill.

## Consideraciones
- Con un modelo de paga, cada resumen gasta de tu cuenta
- El menú y la documentación están en inglés y chino

## Lo que te pido
Quiero instalar y probar Horizon (https://github.com/Thysrael/Horizon).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Python 3.11.5 o más nuevo y uv; Un modelo de inteligencia artificial, de paga como OpenAI o Gemini, o gratis en tu compu con Ollama.
3. Usa solo instrucciones y descargas del repo de GitHub o de https://www.horizon1123.top. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
