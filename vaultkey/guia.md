# VaultKey-S3 (Mohammask/VaultKey-S3)

Guía de CastechMX: https://adalcast.github.io/castechmx/vaultkey/
Repositorio oficial: https://github.com/Mohammask/VaultKey-S3
Sitio oficial: https://mohammask.github.io/VaultKey-S3/
Licencia: GPL-3.0

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Convierte un ESP32-S3 en gestor de contraseñas, generador de códigos de dos pasos y llave de acceso USB (FIDO2), con una app para Android. Guarda hasta 256 contraseñas y 64 llaves de acceso, cifradas.

## Requisitos
- Un ESP32-S3 con USB-OTG nativo y 4 MB de flash o más (probado en el ESP32-S3 SuperMini)
- Un cable USB-C de datos, y un adaptador OTG si lo conectas directo al Android
- Un celular Android para la app

## Instalación, según el README oficial
Flashéalo desde su página en mohammask.github.io/VaultKey-S3 con el botón BOOT presionado, instala app-release.apk de Releases (revísala contra SHA256SUMS) y crea tu contraseña maestra.

## Consideraciones
- Viene sin arranque seguro ni cifrado de la memoria del chip, para que lo puedas reprogramar
- Es un proyecto muy nuevo (salió en diciembre de 2026)

## Lo que te pido
Quiero instalar y probar VaultKey-S3 (https://github.com/Mohammask/VaultKey-S3).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: Un ESP32-S3 con USB-OTG nativo y 4 MB de flash o más (probado en el ESP32-S3 SuperMini); Un cable USB-C de datos, y un adaptador OTG si lo conectas directo al Android; Un celular Android para la app.
3. Usa solo instrucciones y descargas del repo de GitHub o de https://mohammask.github.io/VaultKey-S3/. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
