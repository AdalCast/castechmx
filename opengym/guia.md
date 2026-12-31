# openGym (DuarteSantos8/openGym)

Guía de CastechMX: https://adalcast.github.io/castechmx/opengym/
Repositorio oficial: https://github.com/DuarteSantos8/openGym
Sitio oficial: https://opengym.ch
Licencia: AGPL-3.0

Esta guía resume el README oficial del repositorio. Si algo no coincide, manda el README oficial.

## Qué hace
Lleva tus rutinas del gimnasio, tus pesos, tus récords y tu peso corporal, y te dibuja qué músculos trabajaste. Trae más de 5,600 ejercicios con animación.

## Requisitos
- En iPhone o iPad: la App Store
- En Android: bajar el APK, de unos 315 MB en su versión normal
- En tu servidor: Docker con Compose; para entrar desde el celular con huella o cara, un dominio con HTTPS

## Instalación, según el README oficial
### Ponerla en tu propio servidor
```
git clone https://github.com/DuarteSantos8/openGym
cd openGym
cp .env.example .env
docker compose pull
docker compose up -d
```
La forma fácil es la aplicación del celular, que funciona sola y sin cuenta. En tu servidor, abre localhost:8080 y toca "Create profile". Antes de instalar puedes probar la demo en opengym.ch/demo.

## Consideraciones
- En tu servidor, los respaldos corren por tu cuenta; tus datos están en la carpeta data
- En Google Play sigue en prueba cerrada, por eso en Android se baja el APK
- El entrenador con inteligencia artificial es opcional y pide tu propia llave

## Lo que te pido
Quiero instalar y probar openGym (https://github.com/DuarteSantos8/openGym).
1. Lee su README oficial y sigue sus pasos para mi sistema operativo.
2. Antes de empezar, revisa que mi equipo tenga lo que pide: En iPhone o iPad: la App Store; En Android: bajar el APK, de unos 315 MB en su versión normal; En tu servidor: Docker con Compose; para entrar desde el celular con huella o cara, un dominio con HTTPS.
3. Usa solo instrucciones y descargas del repo de GitHub o de https://opengym.ch. Antes de correr cualquier script bajado de internet, enséñame qué hace y espera a que te diga que sí.
Al terminar, dime cómo compruebo que funciona y cómo lo desinstalo.
