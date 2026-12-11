<p align="center">
  <img src="docs/assets/calendarplus-icon.png" width="96" height="96" alt="Icono de CalendarPlus">
</p>

<h1 align="center">CalendarPlus</h1>

<p align="center">
  Un calendario nativo para Windows, con prioridad sin conexión, escrito en
  Rust y con un complemento Fabric para Minecraft 1.21.11.
</p>

[English](README.md) · [Português (BR)](README.pt-BR.md) · [Português (PT)](README.pt-PT.md) · [Español (ES)](README.es-ES.md) · [Español (AR)](README.es-AR.md) · [简体中文](README.zh-CN.md)

CalendarPlus guarda eventos personales, tareas y recordatorios en una base de
datos SQLite local. Funciona sin cuenta y sin conexión a internet. El mod de
Minecraft muestra los próximos eventos dentro del juego mediante una conexión
local.

No hay Electron, JavaScript, TypeScript, vista web, telemetría ni servicio
alojado de CalendarPlus.

## Funciones

### Calendario de escritorio

- Ocho vistas: mes, día, semana, agenda, próximos, año, tareas y estadísticas.
- Eventos y tareas con día completo, zonas horarias, notas, ubicaciones, adjuntos
  locales, colores, categorías y prioridades.
- Eventos recurrentes (diarios, semanales, mensuales, anuales) con intervalos,
  selección de días de la semana y fin por número de repeticiones o por fecha.
- Varios recordatorios por entrada, incluidos intervalos personalizados en
  minutos.
- Búsqueda, filtros por calendario, categoría, estado y prioridad, y
  reprogramación mediante arrastrar y soltar.
- Notificaciones nativas de Windows y centro de notificaciones en la aplicación.
- Temas claro, oscuro y del sistema; seis colores de acento; tres densidades.
- Seis idiomas de interfaz con cambio inmediato y fechas, horas, inicio de
  semana y números adaptados al idioma.
- Copia de seguridad y restauración en JSON, importación y exportación ICS,
  historial de cambios e información de la base de datos.
- Inicio automático con Windows opcional y modo sin conexión.
- Todos los datos se guardan en `%APPDATA%\CalendarPlus`.

### Integración con Minecraft (opcional)

- Mod Fabric del lado del cliente para Minecraft 1.21.11, Java 21.
- HUD con los próximos eventos: posición, cantidad, escala, día completo y
  ubicación.
- Tarjetas de recordatorio en el juego enviadas desde los recordatorios del
  escritorio.
- Pantalla de resumen del calendario con paginación.
- Código de emparejamiento de un solo uso (`CAL-XXXX-XXXX`, diez minutos de
  validez).
- API HTTP/WebSocket solo local en `127.0.0.1:48765`; los tokens de los
  dispositivos se guardan con hash en el escritorio.
- Pantalla de configuración propia, con integración en Mod Menu si está
  instalado.

Consulta [Integración con Minecraft](docs/minecraft.md) y la
[referencia del protocolo](docs/protocol.md).

## Componentes

| Componente | Tecnología | Artefacto |
| --- | --- | --- |
| Aplicación de escritorio | Rust, `eframe`/`egui`, SQLite | `calendarplus.exe` |
| Instalador | Rust, `eframe`/`egui` | `CalendarPlus-Setup.exe` |
| Mod de Minecraft | Java 21, Fabric | `calendarplus-1.0.0.jar` |

## Requisitos

**Escritorio:** Windows 10 u 11, x86-64. El instalador no requiere permisos de
administrador.

**Compilación:** Rust 1.85+ y Git. El mod requiere Java 21; el wrapper de Gradle
está incluido.

**Mod en ejecución:** Minecraft 1.21.11, Fabric Loader 0.20.1+, Fabric API,
Java 21 y, opcionalmente, Mod Menu 17.0.1+. Consulta
[Integración con Minecraft](docs/minecraft.md) para las versiones exactas.


## Instalación

Cuando el mantenedor publique una versión en GitHub, incluirá el programa de
instalación, el ejecutable portátil, el jar del mod y `SHA256SUMS.txt` en
<https://github.com/hcn99/CalendarPlus/releases>. Este código fuente no afirma
que ya exista una versión publicada.

1. Ejecuta `CalendarPlus-Setup.exe`.
2. Elige el acceso directo opcional al escritorio y selecciona
   **Install CalendarPlus**.
3. Abre CalendarPlus desde el menú Inicio.
4. Añade eventos locales.

El instalador coloca la aplicación en `%LOCALAPPDATA%\CalendarPlus` y crea un
acceso directo en el menú Inicio, una entrada de desinstalación por usuario y,
opcionalmente, un acceso directo en el escritorio. Los datos del calendario se
guardan por separado en `%APPDATA%\CalendarPlus` y sobreviven a actualizaciones
y desinstalaciones, salvo que se eliminen explícitamente.

Para uso portátil, ejecuta `calendarplus.exe` directamente. Consulta
[Instalación](docs/installation.md) para las opciones silenciosas, la
desinstalación, las advertencias de SmartScreen y la solución de problemas.

## Compilar desde el código fuente

```powershell
# Escritorio
cd desktop
cargo build --release
New-Item -ItemType Directory -Force ..\dist | Out-Null
Copy-Item target\release\calendarplus.exe ..\dist\calendarplus.exe -Force

# Instalador (incorpora dist\calendarplus.exe)
cd ..\installer
cargo build --release
Copy-Item target\release\calendarplus-installer.exe ..\dist\CalendarPlus-Setup.exe -Force

# Mod de Minecraft
cd ..\minecraft-mod
.\gradlew.bat build --no-daemon --console=plain
Copy-Item build\libs\calendarplus-1.0.0.jar ..\dist\ -Force
```

Ejecuta las comprobaciones:

```powershell
cd desktop
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test
```

Consulta [Desarrollo](docs/development.md) para el flujo completo y
[Publicación](docs/releasing.md) para empaquetado, sumas de verificación, etiquetas
y comandos de publicación en GitHub.

## Primeros pasos

1. Crea un calendario o usa los calendarios locales incluidos.
2. Añade un evento o una tarea con el botón **New event**.
3. Define un recordatorio y deja la aplicación abierta para recibir una
   notificación de Windows.
4. Abre **Settings → Appearance** para cambiar el tema, el color de acento, la
   densidad, el idioma, el inicio de la semana y el formato de hora.
5. Abre **Settings → Minecraft** para emparejar el mod.

La interfaz todavía no está traducida al español; estas etiquetas son las que se
muestran en la versión inglesa.

## Idiomas

La interfaz de escritorio está disponible en:

| Configuración regional | Idioma |
| --- | --- |
| `en-US` | Inglés (Estados Unidos), predeterminado |
| `en-GB` | Inglés (Reino Unido) |
| `en-AU` | Inglés (Australia) |
| `pt-BR` | Portugués (Brasil) |
| `pt-PT` | Portugués (Portugal) |
| `zh-CN` | Chino simplificado |

El cambio de idioma es inmediato, sin reiniciar. Todos los catálogos tienen las
mismas claves de mensaje; las claves ausentes o los identificadores sin traducir
hacen fallar las pruebas.

La documentación está disponible en inglés, portugués (Brasil y Portugal),
español (España y Argentina) y chino simplificado. El español es un idioma de
documentación; la interfaz de escritorio todavía no incluye un catálogo en
español.

## Datos y privacidad

| Ruta | Contenido |
| --- | --- |
| `%APPDATA%\CalendarPlus\calendarplus.db` | Calendarios, eventos, tareas, ajustes, hashes de dispositivos emparejados y metadatos de sincronización |
| `%APPDATA%\CalendarPlus\logs\calendarplus.log` | Registro de diagnóstico rotativo |
| `%USERPROFILE%\Documents\CalendarPlus` | Carpeta predeterminada para copias de seguridad y exportaciones ICS |
| `%LOCALAPPDATA%\CalendarPlus` | Aplicación instalada y desinstalador |

- No se usa telemetría, análisis, envío de fallos ni cuenta en la nube.
- El servidor de Minecraft escucha solo en loopback.
- Las copias de seguridad y los archivos ICS exportados contienen datos privados
  del calendario; guárdalos y compártelos con cuidado.
- La aplicación lee las rutas de adjuntos locales que añadas; no las sube a
  ningún sitio.

## Estructura del repositorio

```text
desktop/          Aplicación de escritorio en Rust, catálogos Fluent, pruebas
installer/        Instalador y desinstalador por usuario en Rust
minecraft-mod/    Mod Fabric para Minecraft 1.21.11
docs/             Instalación, arquitectura, protocolo, desarrollo, publicación
docs/assets/      Icono del proyecto
dist/             Artefactos de versión compilados localmente (ignorados por Git)
```

## Documentación

- [Instalación](docs/installation.md)
- [Arquitectura](docs/architecture.md)
- [Integración con Minecraft](docs/minecraft.md)
- [Protocolo de sincronización local](docs/protocol.md)
- [Desarrollo](docs/development.md)
- [Publicación](docs/releasing.md)

## Contribuciones

Los informes de errores, las traducciones y las solicitudes de incorporación son
bienvenidos. Lee [CONTRIBUTING.md](CONTRIBUTING.md) antes de empezar. No incluyas
credenciales OAuth, tokens, bases de datos ni exportaciones personales del
calendario en incidencias o confirmaciones.

## Licencia

MIT. Consulta [LICENSE](LICENSE). Minecraft es una marca registrada de Mojang
Studios. CalendarPlus no está afiliado a Mojang, Microsoft ni Google.
