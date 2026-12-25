[English](Installation-and-Setup) · **Español**

# Instalación y configuración

CyberFiles es una aplicación de escritorio para Windows construida con Tauri, Rust y una interfaz web. Sigue los [requisitos previos oficiales de Tauri para Windows](https://v2.tauri.app/start/prerequisites/) para la cadena de herramientas de Rust, las herramientas de compilación de Microsoft C++ y el entorno WebView2.

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 u 11 de 64 bits |
| **Arquitectura** | x64 |
| **Procesador** | Doble núcleo a 2 GHz o equivalente |
| **Memoria** | 4 GB |
| **Espacio en disco** | ~150 MB |
| **Entorno de ejecución** | WebView2 Evergreen Runtime |
| **Privilegios** | Usuario estándar (la instalación global puede pedir Administrador) |

## Descargar e instalar una versión

La versión preliminar para Windows x64 figura en [GitHub Releases](https://github.com/CyberGems/CyberFiles/releases/latest). Descarga el instalador recomendado o el ZIP portátil de la última versión; el archivo `SHA256SUMS.txt` contiene las sumas de comprobación de ambos paquetes.

El instalador NSIS ofrece instalación para el usuario actual o para todo el sistema. Elegir la instalación para todo el sistema puede requerir aprobación de administrador.

- La instalación usa el material gráfico de CyberFiles y ofrece los seis idiomas de la suite en un diálogo de selección que solo se aplica al instalador; la app conserva su propio ajuste de idioma y sigue Windows en el primer inicio.
- Una página localizada de Opciones de inicio ofrece iniciar CyberFiles con Windows; refleja una entrada existente al reinstalar y se omite en las actualizaciones automáticas.
- La página final de instalación ofrece ejecutar CyberFiles en cuanto termine.
- Si falta el runtime de WebView2, la instalación descarga su cargador de arranque, por lo que se necesita conexión a internet durante la instalación.

Para una copia portátil, extrae el ZIP y ejecuta `CyberFiles.exe`. Almacena la configuración y los datos de usuario en la carpeta `CyberFiles_Data` junto al ejecutable; conserva esa carpeta al mover o hacer una copia de seguridad de la aplicación. El perfil portátil es independiente de la aplicación instalada y requiere el runtime WebView2 Evergreen.

## Primer arranque

En el primer inicio con un perfil nuevo, CyberFiles abre la configuración rápida de tres pasos:

1. **Apariencia**: elige el idioma de la interfaz, el tema visual y el tinte de acento
2. **Configuración**: decide si las carpetas mantienen la misma vista, orden y anchos de columna, elige el comportamiento al iniciar (continuar donde lo dejaste, abrir Este equipo o cargar una sesión de pestañas guardada) y activa **Añadir Abrir en CyberFiles al menú contextual del Explorador**
3. **Listo**: revisa el resumen del estilo de carpetas, el comportamiento al iniciar y la integración con el Explorador

Usa **Saltar**, `Esc` o el botón de cerrar para terminar. Tus elecciones se guardan y la configuración rápida no vuelve a aparecer automáticamente. Para volver a abrirla, usa **Configuración → General → Configuración rápida → Abrir configuración rápida**.

## Actualizaciones

CyberFiles consulta el manifiesto de versiones al iniciar y cada seis horas cuando **Avisos de actualización** está activado en Configuración. **Acerca de** también permite buscar actualizaciones y muestra el resultado. Puedes volver al aviso desde la barra de título.

1. El aviso flotante muestra un adelanto de las notas de la versión. Elige **Ver en GitHub**, **Omitir versión**, **Más tarde** o **Actualizar ahora**.
2. Al elegir **Actualizar ahora**, el aviso muestra el progreso. Puedes continuar en segundo plano o cancelar la descarga.
3. Una vez que CyberFiles verifique la firma del instalador, elige **Más tarde** o **Reiniciar para actualizar**. El instalador conserva el tipo de instalación existente.

La edición portátil descarga el ZIP en `Descargas\CyberFiles` y verifica la suma SHA-256 publicada. Usa **Abrir carpeta de descarga** para localizar el archivo y reemplazar manualmente los archivos de la aplicación. Conserva la carpeta `CyberFiles_Data` junto al ejecutable.

El manifiesto se publica en la rama `updater` en lugar de como un archivo de la versión `latest`, porque cada versión 0.x se marca como prelanzamiento y el endpoint `releases/latest` de GitHub las omite.

## Integración con Windows

Configuración › General tiene una sección **Integración con Windows** con dos integraciones opcionales. Ambas escriben solo datos de registro por usuario, así que ninguna necesita aprobación de administrador, y ambas están disponibles solo en la aplicación de escritorio de Windows.

**Menú contextual Abrir en CyberFiles.** Añade una entrada **Abrir en CyberFiles** al menú contextual de cada carpeta, incluido el fondo de carpeta dentro de una ventana del Explorador.

- Elegirla abre esa carpeta en una pestaña nueva de CyberFiles.
- Desactivar la opción elimina la entrada, y desinstalar CyberFiles también la elimina.
- Si CyberFiles ya se está ejecutando, usar la entrada abre la carpeta en una pestaña nueva de la ventana en ejecución.

**Iniciar con Windows.** Lanza CyberFiles automáticamente al iniciar sesión, registrado mediante la entrada de ejecución de Windows por usuario.

- Cuando esto está activado, aparece una opción **Iniciar minimizado**, activada de forma predeterminada: los arranques por inicio de sesión permanecen en el área de notificación en lugar de mostrar la ventana, mientras que cualquier arranque que hagas tú siempre muestra la ventana.
- Desactivar la opción elimina la entrada de ejecución, y desinstalar CyberFiles también la elimina.

## Ejecutar desde el código fuente

Desde la raíz del repositorio:

```powershell
npm ci
npm run dev:desktop
```

La aplicación de escritorio se inicia con la vista de Este equipo. Usa la aplicación nativa para probar la detección de unidades, las propiedades de Windows, el atajo global, la exploración de archivos, las operaciones de archivos y el comportamiento de la Papelera.

## Compilar un ejecutable de depuración

```powershell
npm run build:desktop
```

Esto crea un ejecutable de depuración local sin empaquetar un instalador. Es útil para desarrollo, no para distribución.

## Compilar el instalador de Windows

```powershell
npm run build:installer
```

Esto crea el instalador NSIS x64 en `src-tauri/target/release/bundle/nsis`. La primera compilación de versión puede tardar varios minutos mientras se compilan las dependencias de Rust.

## Compilar el paquete portátil

```powershell
npm run build:portable
```

Esto compila el ejecutable de escritorio y lo empaqueta como un ZIP portátil en `src-tauri/target/release/bundle/portable`.

## Comprobaciones y pruebas

```powershell
npm run lint
npm test
npm run test:native
npm run version:check
npm run i18n:check
```

`npm test` ejecuta las pruebas unitarias de TypeScript y las comprobaciones de los scripts de mantenimiento. `npm run test:native` ejecuta las pruebas de Rust y debe ejecutarse en el entorno de compilación de Windows compatible. `npm run check` ejecuta las comprobaciones de lint y de compilación del frontend.

Dos guardas cubren la integridad de la versión. `npm run version:check` falla cuando la versión difiere entre `package.json`, los dos campos de `package-lock.json`, `tauri.conf.json`, `Cargo.toml` y la entrada de `Cargo.lock`. `npm run i18n:check` falla cuando falta una clave de traducción en un catálogo, o cuando un componente lleva texto que los catálogos no conocen.

`npm run window:state` es un diagnóstico, no una comprobación: muestra el estado guardado de la ventana con el tamaño convertido a lo que ves en pantalla. La página de [Solución de problemas](Troubleshooting-es#la-ventana-se-abre-en-el-monitor-equivocado-o-con-un-tamaño-raro) explica cuándo usarlo.

## Vista previa en el navegador solo para pruebas

`npm run dev:vite-internal` inicia Vite en `http://127.0.0.1:1421` para la resolución de problemas solo de interfaz. El comando normal de escritorio, `npm run dev:desktop`, inicia Tauri y gestiona este servidor automáticamente. La vista previa en el navegador es solo para desarrollo y pruebas; no puede enumerar las unidades de Windows ni usar las funciones nativas de Windows Shell, Papelera de reciclaje o atajo global.

En un navegador compatible, la vista previa puede pedir al usuario que seleccione una carpeta mediante la File System Access API.

- La compatibilidad del navegador es limitada, la API requiere un contexto seguro y un gesto del usuario, y el acceso se rige por los permisos del navegador.
- Consulta la [documentación de `showDirectoryPicker()` de MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/showDirectoryPicker).

Estas restricciones del navegador no definen las capacidades de la aplicación de escritorio de Windows.

## Desinstalación

### Desinstalación estándar
1. Configuración de Windows → Aplicaciones → Aplicaciones instaladas
2. Busca CyberFiles → Haz clic en **Desinstalar**

La página de confirmación ofrece una casilla **Eliminar datos de la aplicación**, desactivada de forma predeterminada. Márcala para también eliminar tu configuración y el perfil de WebView2; déjala desactivada para conservarlos para una reinstalación futura.

La edición portátil no tiene desinstalador. Elimina la carpeta extraída, incluida `CyberFiles_Data`, cuando ya no la necesites.

### Qué se elimina
- Archivos del programa
- Accesos directos del menú Inicio y del escritorio, si se crearon
- La carpeta de instalación recordada (guardada en el registro para que una reinstalación aterrice en el mismo lugar)
- La entrada de menú **Abrir en CyberFiles** del Explorador, si estaba activada
- La entrada de ejecución al iniciar con Windows, si estaba activada
- La configuración y el perfil de WebView2, solo cuando se marca **Eliminar datos de la aplicación**

### Qué se conserva
- La configuración (`%APPDATA%\com.cybergems.cyberfiles`) y el perfil de WebView2 (`%LOCALAPPDATA%\com.cybergems.cyberfiles`), conservados de forma predeterminada
- Tus archivos: desinstalar elimina solo lo que añadió el instalador, nunca tus documentos o carpetas

> ⚠️ Para eliminar todos los datos, marca **Eliminar datos de la aplicación** durante la desinstalación, o elimina ambas carpetas después.

## Versiones futuras

Publicar una etiqueta `v*` cuya versión coincida con `package.json`, `src-tauri/tauri.conf.json` y `src-tauri/Cargo.toml` compila y publica una versión. Antes de etiquetar, rellena `.github/release-template.md` con las notas; la CI valida esa plantilla y la usa como cuerpo del release. El mensaje de la etiqueta no se usa como resumen.
