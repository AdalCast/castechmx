# iDroid (tiann/iDroid)

Guía de CastechMX: https://adalcast.github.io/castechmx/idroid/
Repositorio oficial: https://github.com/tiann/iDroid
Sitio oficial: https://idroid.run/
Licencia: GPL-3.0

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Arranca iOS sin modificar dentro de una app de Android, sin root y sin emulación. También iPadOS, macOS, watchOS y tvOS.

## Requisitos
- Procesador arm64 compatible y Android 11 o más nuevo con un GPU soportado
- 6 GB de RAM mínimo (8 recomendados)
- 50 GB libres para iOS

## Instalación, según el README oficial
### En Linux arm64 o Mac con Apple silicon, con Docker (8 GB de RAM y unos 40 GB libres)
```
docker run --rm -it --platform linux/arm64 \
  --security-opt seccomp=unconfined \
  -p 127.0.0.1:8080:8080 -v idroid-data:/data \
  ghcr.io/tiann/idroid:latest
```
Baja el iDroid-*.apk de la página de Releases, instálalo y sigue la guía de la app; ella revisa si tu celular sirve y baja el sistema de los servidores de Apple.

## Consideraciones
- Sigue en desarrollo
- Las apps de la App Store no corren ahí
- La lista de celulares compatibles está en KNOWN-ISSUES.md del repo

## Lo que te pido
Quiero instalar y probar iDroid (https://github.com/tiann/iDroid).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Procesador arm64 compatible y Android 11 o más nuevo con un GPU soportado; 6 GB de RAM mínimo (8 recomendados); 50 GB libres para iOS.
3. Usa solo instrucciones y descargas del repo de GitHub o de https://idroid.run/. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
Primero revisa si mi celular cumple los requisitos de KNOWN-ISSUES.md.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
