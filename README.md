# Tutory

App Android para conectar estudiantes con tutores de materias universitarias. Trabajo Práctico Especial de Ingeniería de
Software 1 del ITBA, segundo cuatrimestre de 2019.

Los usuarios se registran con email o con Google, indican qué materias pueden enseñar, buscan materias y tutores, y
chatean entre ellos. Usa Firebase (Authentication, Cloud Firestore, Cloud Messaging y Analytics) como backend.

Estado: trabajo práctico terminado, no se mantiene. El proyecto de Firebase configurado en
`Application/app/google-services.json` (`ingesoft-1-itba`) puede no seguir activo; para correr la app contra un backend
propio hay que reemplazar ese archivo por el de otro proyecto de Firebase.

## Grupo

- Gonzalo Hirsch ([@GonzaloHirsch](https://github.com/GonzaloHirsch)), team lead
- Ignacio Ribas ([@ig-rib](https://github.com/ig-rib))
- Augusto Henestrosa
- Francisco Choi
- Agustín Roca ([@AgustinRoca](https://github.com/AgustinRoca))
- Saskia Keet

El repositorio original es [GonzaloHirsch/tutory-app](https://github.com/GonzaloHirsch/tutory-app).

## Requisitos

- JDK 8 (Gradle 5.4.1 no corre con JDK 13 o posterior)
- Android SDK con la plataforma 28 (`compileSdkVersion 28`, `minSdkVersion 21`)
- Android Studio 3.5 o posterior, opcional

El build usa el wrapper de Gradle 5.4.1 y el Android Gradle Plugin 3.5.2. Las dependencias se bajan de Google Maven y
JCenter.

## Compilación

```bash
cd Application
./gradlew assembleDebug
```

El APK queda en `Application/app/build/outputs/apk/debug/`. También se puede abrir la carpeta `Application/` con
Android Studio y correrla en un emulador o dispositivo.

## Estructura

- `Application/`: proyecto de Android Studio
  - `app/src/main/java/ar/edu/itba/ingesoft/`: código de la app (`ui/` pantallas, `Firebase/` acceso a Firebase,
    `Classes/` modelos, `CachedData/` caché local)
  - `app/src/main/res/`: layouts, strings y recursos gráficos
- `Documentacion/`: diagrama del flujo de login y registro
- `UStudy-master.zip`: proyecto Android de ejemplo (UStudy) que se agregó al repositorio como referencia

## Documentos del equipo

- [Vision Document](https://drive.google.com/file/d/1a3DUwQUxoGwG5o93_0JdLXHqB-axy2aN/view?usp=sharing)
- [Simplified Vision Document](https://docs.google.com/document/d/1upA1-NZQjXRzfje-OoJwZaXAx8uIVgcNE7a6bwHZY2U/edit?usp=sharing)
- [Roadmap](https://docs.google.com/document/d/1WallOA-0hrzvFhvsQw-7HYv_wYzs7byr7RIsg1eXV0Q/edit?usp=sharing)

## Licencia

Este repositorio no tiene licencia: el código es de todo el equipo y no se eligió una.
