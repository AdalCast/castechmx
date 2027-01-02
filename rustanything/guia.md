# Rust Anything (erkamyaman/rust-anything)

Guía de CastechMX: https://adalcast.github.io/castechmx/rustanything/
Repositorio oficial: https://github.com/erkamyaman/rust-anything
Sitio oficial: https://rustanything.ai
Licencia: MIT

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Graba lo que hace tu programa original, le da los mismos datos a la versión en Rust y te enseña en qué cambiaron.

## Requisitos
- Rust y Cargo
- Un asistente como Claude Code o Codex, si quieres que escriba el código nuevo

## Instalación, según el README oficial
### Instalar y revisar tu proyecto
```
cargo install rust-anything
rust-anything doctor
rust-anything analyze .
```
### Saber si vale la pena, con tu propia prueba
```
rust-anything worth-it . -- python3 bench.py
```
Cambia python3 bench.py por el comando que corre tu programa. Úsalo solo en proyectos en los que confías, porque los ejecuta.

## Consideraciones
- Pasar la prueba no garantiza que esté perfecto, solo compara lo que grabaste
- La versión Pro cuesta 9 dólares al mes y es opcional

## Lo que te pido
Quiero instalar y probar Rust Anything (https://github.com/erkamyaman/rust-anything).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Rust y Cargo; Un asistente como Claude Code o Codex, si quieres que escriba el código nuevo.
3. Usa solo instrucciones y descargas del repo de GitHub o de https://rustanything.ai. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
