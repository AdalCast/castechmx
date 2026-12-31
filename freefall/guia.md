# Freefall (walidboulanouar/freefall)

Guía de CastechMX: https://adalcast.github.io/castechmx/freefall/
Repositorio oficial: https://github.com/walidboulanouar/freefall
Licencia: MIT

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Un agente de voz y pantalla para tu Mac. Le hablas o le escribes y da clics, escribe y se mueve por tus apps por ti. Funciona con el modelo de IA que tú elijas.

## Requisitos
- Mac con Apple silicon y macOS 14 o más nuevo (las Mac con Intel no están soportadas)
- La llave de un modelo de IA, o el modo Demo sin llave
- Para compilarlo tú: Command Line Tools de Xcode y Python 3.11 o más nuevo

## Instalación, según el README oficial
### Instalador oficial (revisa el SHA-256 antes de instalar)
```
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
```
### Desde el código
```
git clone https://github.com/walidboulanouar/freefall && cd freefall
make app
open app/build/Freefall.app
```

## Consideraciones
- Mientras trabaja, le manda tu pantalla a la IA que conectes
- Todavía no está firmado por Apple, así que la primera vez tienes que abrirlo desde Privacidad y seguridad con "Abrir de todos modos"
- En Windows y Linux todavía está a prueba
- Las únicas descargas oficiales son las de su página de Releases en GitHub

## Lo que te pido
Quiero instalar y probar Freefall (https://github.com/walidboulanouar/freefall).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Mac con Apple silicon y macOS 14 o más nuevo (las Mac con Intel no están soportadas); La llave de un modelo de IA, o el modo Demo sin llave; Para compilarlo tú: Command Line Tools de Xcode y Python 3.11 o más nuevo.
3. Usa solo instrucciones y descargas del repo de GitHub o de freefall.run. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
