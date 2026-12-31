# Hardwire (Keven-Crick/hardwire)

Guía de CastechMX: https://adalcast.github.io/castechmx/hardwire/
Repositorio oficial: https://github.com/Keven-Crick/hardwire
Sitio oficial: https://kevencrick.com/p/hardwire/
Licencia: MIT

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Le dices a tu agente de IA qué quieres armar y elige las piezas que tienes, arma el cableado en 3D, escribe el firmware, lo carga a tu placa o lo prueba en una virtual, y diseña una caja para imprimir.

## Requisitos
- Un agente: Codex, Claude, Antigravity o Grok Build; o una llave de OpenAI, Anthropic, Google, xAI, OpenRouter, DeepSeek o Qwen; o un modelo local con Ollama o LM Studio
- Para Codex o Claude, Node.js 22 o más nuevo

## Instalación, según el README oficial
### Mac y Linux
```
curl -LsSf https://raw.githubusercontent.com/Keven-Crick/hardwire/main/install.sh | sh
```
### Windows, en PowerShell
```
powershell -ExecutionPolicy ByPass -c "irm https://raw.githubusercontent.com/Keven-Crick/hardwire/main/install.ps1 | iex"
```
### Adaptador para Codex o para Claude
```
npm install -g @agentclientprotocol/codex-acp
npm install -g @agentclientprotocol/claude-agent-acp
```
Abre una terminal nueva y arráncalo; se abre en tu navegador.

## Consideraciones
- Es una versión alfa
- La prueba de las cuatro plantas se hizo en placas virtuales
- Necesitas tu propio agente de IA

## Lo que te pido
Quiero instalar y probar Hardwire (https://github.com/Keven-Crick/hardwire).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Un agente: Codex, Claude, Antigravity o Grok Build; o una llave de OpenAI, Anthropic, Google, xAI, OpenRouter, DeepSeek o Qwen; o un modelo local con Ollama o LM Studio; Para Codex o Claude, Node.js 22 o más nuevo.
3. Usa solo instrucciones y descargas del repo de GitHub o de https://kevencrick.com/p/hardwire/. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
4. Si hay que flashear una placa, avísame antes, porque se borra lo que tenga.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
