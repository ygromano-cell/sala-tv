# Sala TV 6.5

Launcher de Android TV con una fila de aplicaciones, portadas adaptadas a cada formato, fondos de Google Backdrop, pronóstico y controles de Spotify. Interfaz en español para control remoto.

## Cómo empezar

1. Descargá [el proyecto completo](./SalaTV-6.5-WhatsApp.zip) y extraé el ZIP.
2. Abrí la carpeta `TV65` en Android Studio con JDK 21, Android SDK 35 y Build Tools 34.0.0.
3. En PowerShell, desde `TV65`, ejecutá `.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest`.
4. Buscá la APK en `app/build/outputs/apk/debug/app-debug.apk`.

La [guía técnica](./LEEME.md) explica el diseño, la configuración y las pruebas. El [perfil de ejemplo](./appearance.json) es opcional. Android TV 12 o posterior. La compilación usa la firma de depuración local. El almacén de claves de la instalación original queda fuera del repositorio.

## Integridad del ZIP

SHA-256 del archivo descargable

```text
c930f2671ff7933dbf279db976c50db433ee702dd9c1879b28a61948a494d7ba
```
