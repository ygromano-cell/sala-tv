# Sala TV 6.5 · Guía técnica para compartir

Este resumen puede enviarse como texto. Para compilar, pedí también el documento adjunto SalaTV-6.5-WhatsApp.zip. Descomprimilo en una carpeta nueva. Abrí la carpeta TV65 en Android Studio o usá PowerShell con un JDK 21 y Android SDK Platform 35 y Build Tools 34.0.0. La primera compilación puede necesitar internet.

## Proyecto y compilación

Desde PowerShell en TV65, verificá si `JAVA_HOME` y `ANDROID_HOME` ya apuntan a esas instalaciones.

```powershell
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest
```

El proyecto usa Java 17 como nivel de lenguaje, Android Gradle Plugin 8.7.3, Gradle 8.9 y AndroidX RecyclerView 1.3.2. Las pruebas usan JUnit 4.13.2, Robolectric 4.14.1 y org.json 20240303. La interfaz principal está hecha en Java con Views de Android. No requiere Node, WebView ni un proyecto externo de Stremio. La versión del sistema debe ser Android TV 12 o posterior, API mínima 31. No es un paquete para Samsung Tizen.

La APK se genera en app/build/outputs/apk/debug/app-debug.apk. La firma de depuración es propia de la computadora que compila. No se incluye la clave del equipo de origen. El archivo appearance.json incluido junto a esta guía es opcional y se puede copiar a la raíz de TV65 para seguir las instrucciones de personalización.

## Replicar el aspecto de la tele de referencia

El código y los ajustes del dispositivo son dos cosas distintas. Una instalación limpia utiliza `new Theme()`. Los valores iniciales incluyen fondo sólido, etiquetas y Prime Video en cuarta posición. La personalización aplicada al TCL se guardó después en `files/appearance.json`. Para reproducir los valores visibles en un equipo nuevo, guardá este bloque como **appearance.json** en UTF-8 sin BOM. Se omitieron la lista privada de apps ocultas, los títulos descartados y las imágenes personalizadas. Podés adaptar los identificadores a las apps realmente instaladas.

```json
{
  "schema": 1, "cinema": true, "homeFocus": 0, "landscape": false,
  "apps": ["com.google.android.youtube.tv","com.netflix.ninja","com.disney.disneyplus","ar.com.flow.androidtv","com.wbd.stream"],
  "hiddenApps": [], "appTileFrame": false, "topButtonsPlain": true,
  "iconShape": 1, "iconBorderWidth": 0, "iconBorderColor": "#DCE6F7",
  "columns": 4, "dockScale": 75, "gridScale": 100, "gap": 8, "radius": 12,
  "dockOpacity": 50, "margin": 28, "labels": false, "banners": true,
  "showWeather": true, "showClock": true, "format24": true, "showDate": true,
  "showGreeting": false, "showHero": false, "dockTop": false,
  "clockSize": 90, "dateSize": 15, "greetingSize": 15, "clockPosition": 1,
  "font": 0, "fontScale": 80, "textBold": true, "textColor": "#F1F4FA",
  "wallpaperMode": 8, "wallpaperFit": 0, "rotationMinutes": 60,
  "backdropOffset": 48, "backgroundColor": "#000000", "dim": 15, "glow": 0,
  "glass": false, "glassOpacity": 25, "appFocusStyle": 1, "focusScale": 15,
  "focusBorder": false, "focusColor": "#68D8FF", "animation": 220,
  "idleMinutes": 2, "showRatings": true
}
```

La localidad se toma del valor predeterminado de la clase Theme. Para usar otra agregá las propiedades `weatherPlace`, `weatherLat` y `weatherLon` en el JSON con el nombre y las coordenadas de esa localidad. La foto de la hora, la música y los títulos dependen del reloj, del equipo y de lo que publiquen sus apps.

### Prueba opcional en otro Android TV

Solo para un dispositivo propio o autorizado, con Platform Tools instalado, ADB disponible y depuración previamente autorizada. Ejecutar desde la raíz del proyecto extraído. Comprobá la identidad del equipo con `adb devices -l`. Usá la dirección o el identificador real que aparezca en esa lista. Si ya hay una versión instalada, conservá los datos y verificá las firmas antes de decidir una actualización.

```powershell
adb devices -l
$tv = Read-Host 'Identificador autorizado de adb devices'
if ([string]::IsNullOrWhiteSpace($tv)) { throw 'Falta el dispositivo' }
adb -s $tv shell getprop ro.product.model
adb -s $tv shell getprop ro.build.version.sdk
```

**Instalación nueva.** El siguiente comando instala la APK de pruebas sin reemplazar otra copia. Si Android indica que ya existe, detenerse y revisar la instalación. El paso de copiar el perfil es opcional y solo está pensado para una instalación nueva, antes de abrirla por primera vez.

```powershell
adb -s $tv install .\app\build\outputs\apk\debug\app-debug.apk
if ($LASTEXITCODE -ne 0) { throw 'No se instaló la APK. Revisá el mensaje de Android.' }
```

**Inicializar el perfil.** Colocá `appearance.json` en la raíz extraída. El siguiente bloque usa `run-as` de la variante debug y se detiene si ya existe un tema. Copia exclusivamente el JSON, sin acceder a cuentas ni preferencias privadas. En sistemas con restricciones de `run-as`, omití este paso.

```powershell
$perfil = [IO.File]::ReadAllText((Resolve-Path .\appearance.json).Path)
$tema = $perfil | ConvertFrom-Json
if ($tema.schema -ne 1) { throw 'Revisá el esquema del perfil' }
$encoded = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($perfil))
$cmd = "run-as ar.local.salatv sh -c 'mkdir -p files && test ! -e files/appearance.json && echo $encoded | base64 -d > files/tema65.tmp && mv files/tema65.tmp files/appearance.json'"
adb -s $tv shell $cmd
if ($LASTEXITCODE -ne 0) { throw 'Perfil existente o copia rechazada. No borres los datos.' }
```

**Abrir el launcher.** Si el sistema permite elegir Inicio, seleccionar Sala TV desde las preferencias del dispositivo. En el TCL de referencia se habilitó manualmente el servicio de accesibilidad Inicio de Sala TV. Es opcional para abrir la aplicación. El acceso a notificaciones se necesita para el control de Spotify y el selector de protector permite elegir Sala TV · mismo fondo. Evaluá estos permisos en cada dispositivo, especialmente el acceso amplio a notificaciones. Conservar el launcher de fábrica disponible.

```powershell
adb -s $tv shell am start -W -n ar.local.salatv/.MainActivity
adb -s $tv shell dumpsys package ar.local.salatv | Select-String 'versionName|versionCode'
adb disconnect $tv
```

Se verificaron las 64 pruebas al compilar las fuentes en la laptop original. Los pasos opcionales de instalación y carga de perfil se incluyen para el receptor. No se ejecutaron en otro televisor al preparar este archivo.

---

## Especificación técnica de la implementación de referencia


## 1. Qué hay en la pantalla del TCL de referencia

Al volver a Inicio aparece el fondo a pantalla completa, con **Inicio, Apps y Otro fondo** arriba a la izquierda. A la derecha están el clima de Valle Grande, Mendoza y el reloj de 24 horas. La fila de aplicaciones está abajo. Cuando una plataforma compatible comparte contenido, aparecen hasta cuatro imágenes sobre la fila, alineadas a la izquierda. El resto de la pantalla queda libre para la foto.

El criterio de diseño vigente es **adaptar la tarjeta a la proporción de cada imagen**. Se mantiene un ancho comparable entre plataformas, con altura variable. Netflix se vio panorámico y Stremio vertical. La fila cambió en 6.5. Cualquier vista previa anterior con cuatro marcos verticales obligatorios representa otra versión.

## 2. Identificación del APK original en el TCL

| Dato | Valor verificado |
|---|---|
| Nombre, paquete y actividad | Sala TV · `ar.local.salatv` · `ar.local.salatv/.MainActivity` |
| Versión y código | `6.5` · `26` |
| Archivo y tamaño | `SalaTV-6.5.apk` · 4.986.504 bytes |
| Variante | `debug` depurable, firmada con certificado Android Debug. Uso local |
| SHA-256 del APK instalado y local | `f37df5af181ec4757c0d54a45a0dd56d7664ce64d617cf11328e1ce8aae068e8` |
| SHA-256 del certificado firmante | `500588240a68685c9479977bddb19d421a39f905d61cf4e8b1179f2246cc956b` |
| Instalación inicial y última actualización según Android | 21/10/2026 20:59:57 · 19/12/2026 01:39:32 |
| Equipo | TCL C6K identificado por el propietario. Android devuelve el modelo genérico `Smart TV Pro`. No inferir pulgadas de ese dato |
| Sistema | Android TV 12, API 31. Pantalla física 3840 × 2160, tamaño lógico forzado 1920 × 1080, densidad 320 dpi |
| SDK | mínimo 31, compilación y destino 35. Orientación horizontal, actividad `singleTask` |
| Otros equipos | Samsung Tizen y el módulo móvil son independientes. Esta entrega solo corresponde al TCL |

El SHA del APK identifica **este binario**. La huella del certificado identifica la firma que Android espera para futuras actualizaciones. Un APK recompilado puede tener otro hash de archivo aun cuando conserve la firma correcta. No hay un commit Git disponible en este árbol para reconstruir el estado por etiqueta.

## 3. Cómo funciona con el control

| Acción | Resultado esperado en la configuración actual |
|---|---|
| Inicio del control | En el TCL original el sistema abre Google TV y el servicio de accesibilidad intenta llevar el foco a Sala TV. Se recupera la última app seleccionada del launcher |
| Izquierda y derecha en la fila inferior | Cambian de aplicación. En los extremos se mantiene el foco en la fila |
| OK en una app | Ejecuta el acceso que Android ofrece para esa aplicación |
| Mantener OK en una app | Menú contextual con acciones de prioridad, posición, ocultar y personalizar imagen según el estado de la app |
| Arriba desde una app | Sube a la primera tarjeta disponible. Si no hay tarjetas, va a la barra superior. Desde Spotify puede entrar al reproductor |
| Izquierda y derecha sobre tarjetas | Mueve el foco entre títulos. El borde blanco es interior y el marco no crece |
| Arriba o abajo desde una tarjeta | Arriba va al clima. Abajo vuelve a la app |
| OK sobre una tarjeta | Intenta abrir el enlace publicado por la plataforma. Si falla, avisa y abre la app |
| Mantener OK sobre un título reanudable | Permite ocultar ese título en Sala TV. El historial del proveedor sigue intacto |
| Apps o tecla Menú | Alterna la grilla de aplicaciones. Mantener OK en Apps abre la gestión de aplicaciones |
| Otro fondo | Avanza en la colección Google Backdrop. Mantener OK muestra información disponible de la fotografía. La ubicación puede figurar como desconocida |
| OK en clima | Abre el pronóstico. Izquierda y derecha cambian una hora, arriba selecciona ×, OK la ejecuta. Atrás también cierra |
| Atrás | Cierra el cuadro activo o vuelve a la fila. Si está en reposo, recupera la interfaz |
| 20 segundos sin interacción en Inicio | Se ocultan tarjetas, apps, navegación y música. Quedan el fondo, el clima y el reloj. La primera tecla despierta la interfaz |

### Orden, íconos y grilla

La selección prioritaria guardada en `appearance.json` es la siguiente. Es la que manda sobre listas solicitadas en versiones antiguas.

| Posición | Aplicación | Identificador |
|---|---|---|
| 1 | YouTube | `com.google.android.youtube.tv` |
| 2 | Netflix | `com.netflix.ninja` |
| 3 | Disney+ | `com.disney.disneyplus` |
| 4 | Flow | `ar.com.flow.androidtv` |
| 5 | HBO Max | `com.wbd.stream` |

El resto de apps visibles se agrega por nombre con ordenación regional es-AR. Abrir una app no reordena las prioridades. El menú admite hasta ocho prioritarias. Las ocultas se excluyen de la fila y la grilla, sin desinstalación. El inventario puede variar si se instala, actualiza u oculta una app.

La **grilla** conserva su ubicación original arriba a la izquierda, debajo de la navegación. Mide 364 × 283 dp, con cinco columnas, tres filas y paginación de 15. Las celdas de ícono miden 60 × 60 dp, equivalentes a 120 × 120 px en este TCL. Se prefiere el ícono cuadrado y se usa el banner si falta. Los márgenes internos del propio logo pueden variar. Al mover el foco dentro de la grilla se resalta el ícono y se suprimen las tarjetas, el fondo de cine y Spotify. Al salir se recupera la selección previa.

La **barra inferior** es independiente. Usa íconos redondeados sin etiquetas y destaca la selección con color, brillo y ampliación. Los otros íconos quedan a una opacidad de 0,69. La pantalla principal carece de título «Sala TV», sección «Tus apps», leyendas de teclas, botones Apariencia/Entradas y página inferior de exploración. El foco de la barra superior se marca con subrayado.

## 4. Tarjetas y modo cine

El flujo activo está en CinemaView.java, StreamRepository.java y ProgramEntry.java.

1. Al detenerse en una aplicación de la barra se espera 85 ms antes de seleccionarla. Se comprueba `supportsContinue()`. Están contemplados Stremio, Netflix, Disney+, Prime Video, HBO/Max, Crunchyroll y Paramount+ en los paquetes enumerados por ese método. **YouTube, Flow y Spotify no generan tarjetas**. Que un proveedor esté en la lista no garantiza contenido.
2. Se consultan `watch_next_program` y `preview_program` del proveedor Android TV, filtrando por paquete, visibilidad, título y enlace. Para reanudar se exige `watch_next_type = 0`. No se consulta el historial privado de las cuentas. No hay acceso al catálogo privado de Google TV.
3. Se ordenan los reanudables por interacción reciente, se eliminan duplicados y `compactFeed()` elige como máximo un reanudable principal y completa hasta cuatro con recomendaciones. Si solo quedó el reanudable y faltan recomendaciones, admite otros reanudables únicos. Si la lista está vacía se mantiene el wallpaper despejado.
4. La imagen principal viene de `poster_art_uri`. Se recurre a `thumbnail_uri` si falta o falla. La versión 6.5 conserva la imagen suministrada. El método histórico `matchingPoster()` sigue en el repositorio, fuera de la ruta actual de dibujo. El nombre textual se reserva para cuando falta la imagen y para accesibilidad.
5. `fitCards()` descuenta márgenes y tres separaciones de 7 dp, reparte el ancho en cuatro posiciones y calcula la altura de cada tarjeta con el ancho y alto originales. El límite vertical es la altura útil del contenedor menos 106 dp. Con menos de cuatro títulos se conservan las posiciones. `FIT_CENTER` proporciona ajuste proporcional. El encabezado queda encima de la tarjeta más alta y los bordes inferiores se alinean. Las esquinas siguen redondeadas.
6. Las imágenes se decodifican con un presupuesto de 1280 × 720 píxeles por portada y muestreo por potencias de dos. La proporción se conserva. Una fuente pequeña puede verse menos nítida al ampliarse. La resolución del archivo original, la decodificación y la salida lógica 1080p limitan el detalle.
7. Al cambiar de app se programa un fundido de 240 ms entre filas. Al enfocar una tarjeta durante 850 ms se intenta mostrar el fondo de cine, con entrada de 300 ms. Se prefiere la panorámica y, si falta, se usa el arte principal. El fondo puede recortarse para llenar la pantalla y desenfocarse si es vertical. Esta regla solo se aplica al fondo. Al salir del foco se restaura el wallpaper.
8. `playProgram()` valida el enlace, genera un `ACTION_VIEW` limitado al paquete de origen y tiene salida de emergencia hacia la app. Cada plataforma decide si abre ficha, episodio o reproducción. No hay garantía universal de que muestre una sinopsis.

**Rendimiento.** Caché de resultados por paquete durante 30 segundos, invalidada al reanudar. Precarga escalonada a partir de 1,2 s con intervalos de 900 ms entre plataformas compatibles. Hasta cuatro entradas por plataforma, caché LRU de bitmaps de 12 MiB y caché de portadas de hasta 32 MiB en disco. Descargar una imagen tiene límite de 10 MiB. El cambio rápido de foco descarta respuestas antiguas mediante contadores y comprobaciones de selección. En 6.5 los tamaños pueden recalcularse al llegar cada archivo. Revisar ese punto si reaparece un salto de la fila.

## 5. Clima, fondos y Spotify

### Clima

- Ubicación configurada en el TV: **Valle Grande, Mendoza**. La pantalla toma las coordenadas guardadas en el tema. La consulta a Open-Meteo incluye esas coordenadas. El permiso de ubicación concedido por Android no implica seguimiento GPS continuo.
- WeatherClient consulta Open-Meteo. WeatherRepository entrega el último informe guardado, evita peticiones simultáneas, espera al menos cinco minutos entre intentos y considera fresco un informe completo durante 15 minutos. El encabezado marca datos anteriores a dos horas.
- ForecastView dibuja un panel **centrado** de 364 × 283 dp, equivalente a 728 × 566 px. Coincide en tamaño con la grilla, aunque su posición es distinta. Conserva una miniatura del fondo y dibuja encima el tinte translúcido. Al avanzar las horas se invalida la misma vista.
- Muestra estado actual, cinco horas por ventana y tres entradas diarias. Hay 20 posiciones de inicio para cubrir 24 horas, con vuelta al comienzo. Los datos diarios empiezan en el primer día devuelto por el proveedor. La × está arriba a la derecha. Durante la apertura se ocultan las tarjetas y Spotify.

### Wallpaper, inactividad y protector

- BackdropCatalog usa backdrop.json, que contiene 49 entradas de imágenes públicas de Google. Se filtran direcciones HTTPS de Googleusercontent. El archivo local contiene referencias a fotos, no una copia del álbum del usuario ni una sincronización con la selección privada del modo ambiente.
- En el tema actual `wallpaperMode=8`, `rotationMinutes=60` y `backdropOffset=48` al relevarlo. Se calcula el índice por bloques horarios del reloj más el desplazamiento manual. Elegir Otro fondo adelanta la selección y no inicia necesariamente una hora completa desde ese instante.
- WallpaperView guarda la continuidad en `wallpaper_continuity`. SalaDreamService está seleccionado como protector del sistema y el ajuste `screensaver_enabled` vale 1. Restaura la última fuente compatible y revisa la rotación cada minuto. Android decide cuándo iniciar el protector real.
- Los 20 segundos de reposo del launcher son un mecanismo separado en `MainActivity.sleepCheck`. El valor histórico guardado `idleMinutes=2` no gobierna esta pantalla. `landscape=false` tampoco desactiva ese reposo.

### Spotify

MusicPanel obtiene sesiones activas de Android mediante el acceso de SpotifyListener. Filtra `com.spotify.tv.android` y `com.spotify.music`. Solo se presenta con metadatos y estado de reproducción o pausa.

El panel está arriba a la derecha, debajo del reloj. Usa 210 × 60 dp en reposo y 291 × 60 dp con foco. Tiene logo, tema, artista, progreso, reproducción/pausa y ×. Al expandirse agrega anterior y siguiente. Al perder el foco vuelve al tamaño compacto. La pausa prolongada oculta el widget a los 30 segundos. La × envía `pause()` y `stop()`, y oculta el panel. Spotify conserva el control del proceso y puede permanecer en memoria. En las pruebas anteriores se comprobó la contracción. Falta repetir el cierre con música efectivamente sonando.

## 6. Ajustes persistentes y dependencias del dispositivo

Los siguientes valores se leyeron en el TCL. Una instalación limpia puede arrancar con otros valores. **El APK por sí solo no reproduce la personalización del televisor.**

| Área | Estado observado y efecto |
|---|---|
| Pantalla principal | `cinema=true`, `homeFocus=0` recupera última selección, `landscape=false` |
| Fila | `dockScale=75`, `gap=8`, `margin=28`, `labels=false`, `appTileFrame=false`, `iconShape=1`, `iconBorderWidth=0` |
| Foco | `focusScale=15`, `appFocusStyle=1`, `focusBorder=false`, `topButtonsPlain=true` |
| Texto y hora | `font=0`, `fontScale=80`, `textBold=true`, `showClock=true`, `format24=true`, `showWeather=true`, `showGreeting=false` |
| Superficies | `glass=false` es el ajuste genérico. La grilla, Spotify y el clima dibujan sus propios fondos. `dim=15` |
| Animación | Tema `animation=220` ms. Android devolvió 0 para `animator_duration_scale`, `transition_animation_scale` y `window_animation_scale`. El sistema puede anular animaciones aunque el código especifique una duración |
| Campos heredados | `columns=4` no define la grilla activa de cinco columnas. `showRatings=true` tampoco genera puntajes en las tarjetas actuales. `builtinWallpaper=earth_day.jpg` no es el fondo elegido con modo 8 |

### Datos que se deben preservar

| Ruta relativa a los datos de la app | Contenido y tratamiento |
|---|---|
| `files/appearance.json` | Tema de esquema 1, prioridades, apps ocultas y selección de fondo. ThemeStore escribe con AtomicFile y vuelve a valores predeterminados si la lectura falla |
| `shared_prefs/MainActivity.xml` | Última selección y preferencias de la actividad |
| `shared_prefs/wallpaper_continuity.xml`, `weather_cache.xml` | Continuidad de fondo y último informe meteorológico |
| `shared_prefs/remote.xml`, `movie_connections.xml` | Pueden contener credenciales o tokens. No incluir en entregas ni pegarlos en conversaciones |
| `cache/cinema-posters` | Imágenes regenerables. Si se eliminan se tendrán que descargar de nuevo |
| Directorio externo privado de la app, subcarpetas `wallpapers` y `themes` | Medios importados y configuraciones guardadas. Un respaldo de appearance.json no los incluye |
| `files/detail-*.json`, `files/explore-catalog`, `files/imdb-personal-ratings.bin` | Restos encontrados de versiones con catálogo y calificaciones. No fueron eliminados. Su presencia no confirma una integración activa en Inicio |

### Inicio de Android, permisos y teléfono

**Google TV continúa registrado como HOME** en `com.google.android.apps.tv.launcherx/.home.HomeActivity`. HomeService está habilitado en accesibilidad y reacciona a la ventana de Inicio de Google TV y a una pantalla de recuperación concreta. Tiene protección de 800 ms entre aperturas. Si se conecta en los primeros 90 s de arranque puede intentar una apertura 1,8 s después. La configuración escucha cambios de ventana sin recuperar su contenido.

Tras instalar la 6.5 apareció Google TV una vez. Se abrió Sala TV explícitamente y se confirmó su actividad en primer plano. La experiencia de arranque depende de accesibilidad y del firmware. No se verificó un arranque en frío en este relevamiento. Mantener Google TV disponible para recuperación.

El TV concedió Internet, estado de red y Wi-Fi, lectura de contenidos de TV, ubicación aproximada y precisa y lectura del almacenamiento externo en Android 12. El acceso especial a notificaciones de Sala TV está habilitado. Es más amplio que el uso concreto que hace el reproductor. El manifiesto incluye permisos para otras versiones, deshabilita la copia automática de Android y declara los servicios de inicio, protector y notificaciones.

**Control móvil heredado.** El servidor local arranca con la actividad y se detiene al destruirla. Usa un socket TCP en el puerto 18765. Hay estado público y vinculación temporal de nueve dígitos durante cinco minutos. El resto usa token Bearer para consultar estado, obtener una captura y previsualizar, guardar o cancelar cambios, entre otras funciones. El protocolo local carece de TLS. Mantenerlo en una LAN confiable y sin redirección de puertos a Internet. El diálogo de vinculación sobrevive en el editor heredado, fuera de la navegación principal de Cine. No se verificó el vínculo actual con el teléfono. No modificar ni instalar el módulo móvil como parte de una actualización del TCL.

## 7. Mapa del código y decisiones de producto

Las rutas Java siguientes parten de app/src/main/java/ar/local/salatv.

| Archivos | Qué mantener ahí |
|---|---|
| `MainActivity.java` | Ciclo de vida, inventario Leanback, orden y visibilidad, selección de Cine, acciones, diálogos, enlaces, reposo y servidor |
| `CinemaView.java` | Diseño activo nativo con Views de Android. Métodos clave: `select`, `compactFeed`, `fadeOld`, `card`, `fitCards`, `bindPoster`, `toggleGrid`, `gridPage`, `closeGrid`, `overlay` |
| `IconTile.java`, `AppLight.java`, `LauncherTypography.java`, `AdaptiveText.java`, `CinemaScrimDrawable.java` | Recorte del ícono, brillo de selección, pesos tipográficos, legibilidad y degradados |
| `StreamRepository.java`, `ProgramEntry.java`, `PosterCache.java` | TV Provider, selección de entradas, imágenes y cachés |
| `WeatherClient.java`, `WeatherRepository.java`, `ForecastView.java` | API, caché y dibujo del pronóstico |
| `Theme.java`, `ThemeStore.java`, `WallpaperView.java`, `BackdropCatalog.java`, `ImageRepository.java` | Preferencias, archivos, rotación y carga de fotos |
| `HomeService.java`, `SalaDreamService.java`, `SpotifyListener.java`, `MusicPanel.java` | Integraciones de Android con permisos y ciclos de vida separados |
| `RemoteServer.java` (cliente móvil excluido) | Compatibilidad con el control móvil. Mantener fuera del alcance salvo pedido explícito |
| `ExploreStore.java`, `MetadataRepository.java`, `TitleDetails.java`, `ImdbRatings.java`, `GalleryDialog.java`, clientes de Wallhaven y Unsplash | Código histórico o alternativo. No asumir que un archivo compilado representa una función visible. Las tarjetas de Cine no necesitan TMDB, IMDb ni OMDb |

**Límites acordados.** Mantener la pantalla despejada, la fila inferior sin saltos verticales, la grilla a la izquierda sin recomendaciones y el clima centrado. No reintroducir la página Explorar, las vistas previas de YouTube, un carrusel de favoritos, puntajes ni títulos duplicados. No sustituir los datos reales por ejemplos del HTML. No cambiar el sistema, deshabilitar apps o modificar el teléfono para resolver un problema visual.

**Evolución reciente.** En 6.2 se ajustaron legibilidad, Spotify y pronóstico. En 6.3 se aisló la grilla, se compactó el clima y se introdujeron marcos verticales uniformes. En 6.4 se retiró el título repetido y se usó un relleno de color. En 6.5 se retiró ese relleno y se adaptó el marco a cada imagen.

## 8. Qué probar al terminar

- Confirmar que las flechas laterales no abandonan la fila y que Netflix y Stremio respetan las proporciones originales. Probar con y sin datos disponibles.
- Abrir Apps sobre Netflix, navegar por la grilla y cerrar. No deben aparecer portadas dentro de la grilla.
- Abrir el clima, avanzar varias horas y cerrar con × o Atrás. Verificar que el panel no cambie de tamaño.
- Revisar Spotify en reproducción y en pausa si se otorgó acceso. Comprobar el cierre durante la reproducción, que quedó pendiente en el TV de referencia.
- Volver con Inicio, esperar 20 segundos, comprobar reposo y recuperar la interfaz. Verificar las escalas de animación del nuevo sistema si el fundido parece instantáneo.
- Conservar la firma usada en ese equipo para futuras actualizaciones. Evitar borrar datos o desactivar el launcher del sistema.

