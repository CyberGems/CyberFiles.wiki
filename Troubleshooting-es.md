[English](Troubleshooting) · **Español**

# Solución de problemas

## El servidor de desarrollo entra en conflicto en el puerto 1421

El ayudante de desarrollo de escritorio y Vite usan `127.0.0.1:1421`. Antes de iniciar Tauri, el ayudante comprueba si ese puerto ya sirve una instancia de Vite de CyberFiles:

- Si es así, el ayudante la reutiliza.
- Si otra aplicación es dueña del puerto, el ayudante se detiene con un error en lugar de reutilizar un servidor ajeno.

Cierra el proceso obsoleto o ajeno en el puerto 1421 y reinicia CyberFiles con `npm run dev:desktop`.

## Una carpeta o unidad no se puede abrir en la vista previa del navegador

La vista previa en el navegador es solo para pruebas de interfaz. No puede enumerar el equipo como Este equipo en la aplicación de escritorio. La selección de carpetas depende de la compatibilidad del navegador con la File System Access API, un contexto seguro, un gesto del usuario y el permiso del navegador. Usa la aplicación de escritorio de Windows para probar el comportamiento nativo de unidades y Shell.

## La vista Plana está desactivada o incompleta

La vista Plana está disponible en la aplicación de escritorio cuando la carpeta actual tiene subcarpetas visibles. Respeta la visibilidad de elementos ocultos. Si algunas ubicaciones anidadas no se pueden leer, CyberFiles muestra un aviso y marca la lista como incompleta.

## La eliminación no está disponible en una carpeta compartida en red o una unidad mapeada

Esta es una restricción actual intencionada. La eliminación nativa a la Papelera de reciclaje acepta solo unidades fijas o extraíbles locales compatibles. Las rutas UNC y las unidades de red mapeadas se rechazan. Consulta [Operaciones de archivos y seguridad](File-Operations-and-Safety-es).

## La eliminación no pidió confirmación, o la volvió a pedir tras desactivarla

El diálogo tiene una casilla **No preguntar de nuevo** que recuerda tanto la respuesta como el modo marcado en ese momento, así que un **Mayús+Supr** posterior no devolverá el diálogo.

Abre Configuración › General › Eliminación y reactiva **Pedir confirmación antes de eliminar** para restaurarlo; el modo recordado permanece como estaba. Revisa la misma sección si las eliminaciones omiten la Papelera de reciclaje cuando esperabas que fueran allí.

## Al teclear una letra se abre el filtro en lugar de saltar a un archivo

Este es el comportamiento predeterminado. Desactiva **Al escribir se activa el filtro** en Configuración › Navegación para recuperar el salto al teclear, donde la primera letra selecciona el primer nombre coincidente y repetirla recorre las coincidencias.

## Un archivo que abrí no aparece en Recientes

Recientes registra los archivos abiertos o previsualizados dentro de CyberFiles, no los archivos abiertos desde Windows, y mantiene las 500 entradas más recientes. Eliminar una entrada de la lista la quita de ese registro, y vaciar el historial lo vacía. La ubicación enumera el contenido actual del registro; no lee los datos de elementos recientes de Windows.

## Una operación de archivos falla o informa de finalización parcial

CyberFiles informa de fallos por elemento para copiar, mover y renombrar en lote. Comprueba las rutas y los motivos informados y luego reintenta solo los elementos que no se completaron. Los enlaces simbólicos y los tipos de elemento no compatibles no se copian. Una carpeta no se puede copiar ni mover dentro de sí misma. Consulta [Operaciones de archivos y seguridad](File-Operations-and-Safety-es).

## Mi teléfono o cámara aparece en Este equipo, pero no muestra carpetas

Windows enumera los teléfonos bloqueados o dispositivos USB en modo Solo carga sin exponer sus particiones de almacenamiento. Desbloquea el dispositivo y cambia su modo de conexión USB a **Transferencia de archivos (MTP)** (o **PTP** en cámaras).

- CyberFiles actualiza automáticamente una vista de dispositivo abierta cuando Windows detecta el cambio de modo, o puedes pulsar **Actualizar** en el aviso de dispositivo vacío.
- Las unidades USB con letra de unidad estándar aparecen solo en unidades para no duplicarse.
- La detección de dispositivos portátiles requiere la aplicación de escritorio de Windows.

## Arrastrar archivos desde o hacia Windows no los suelta donde esperaba

Para soltar desde el Escritorio o el Explorador de archivos de Windows en CyberFiles, revisa la insignia flotante antes de soltar: se bloquean las sueltas en vistas virtuales (Este equipo, Papelera de reciclaje, Recientes, Red), raíces de servidor UNC, raíces de dispositivos portátiles (`mtp:\<Dispositivo>`), diálogos modales abiertos o dentro de la misma carpeta de origen. Mantén **Ctrl** para forzar copiar o **Mayús** para forzar mover.

Para arrastrar desde CyberFiles hacia el Escritorio, el Explorador de archivos o aplicaciones externas, arrastra más allá del borde exterior de la ventana de CyberFiles para activar el arrastrar y soltar nativo de Windows.

- Los elementos de dispositivos portátiles (MTP) admiten solo copiar.
- Las carpetas MTP y selecciones mayores de 25 MiB en total pueden soltarse en el Explorador o el Escritorio.
- Las selecciones de archivos MTP menores también pueden soltarse en navegadores, editores y aplicaciones de chat.
- El arrastrar y soltar con el sistema solo está disponible en la aplicación de escritorio de Windows.

## El estado de la Papelera de reciclaje no está disponible o parece distinto del resultado del vaciado

El indicador de estado consulta las unidades fijas y extraíbles locales compatibles, y puede mostrarse no disponible si esas consultas fallan o no hay unidades elegibles. Vaciar la Papelera de reciclaje usa el comportamiento de todas las unidades del Windows Shell. Su alcance puede por tanto superar el total de estado mostrado.

## Un archivo protegido no se abre ni se extrae

Comprueba la contraseña e inténtalo de nuevo. CyberFiles admite avisos de contraseña para la previsualización y extracción de ZIP y RAR. La creación de ZIP actualmente no crea archivos cifrados.

## El atajo global no se registra

El atajo solo está disponible en la aplicación de escritorio. Otra aplicación puede ya ser dueña de la combinación de teclas elegida. Elige una combinación distinta en Configuración, o desactiva el atajo.

## La ventana se abre en el monitor equivocado o con un tamaño raro

CyberFiles guarda el estado de su ventana para que el siguiente arranque se abra en la misma pantalla. El archivo es `cyberfiles-window.json`, dentro de `%APPDATA%\com.cybergems.cyberfiles` en una copia instalada, o dentro de `config` en la carpeta de datos de la versión portátil.

Solo una parte de ese archivo decide dónde aparece la ventana:

- `monitorName` elige la pantalla por nombre primero; el rectángulo guardado del monitor desempata o cubre una pantalla renombrada.
- `width` y `height` se reutilizan solo si aún caben en esa pantalla.
- `scaleFactor` es la escala de la pantalla (1.0 para 100%, 1.25 para 125%) con la que se midió el tamaño.
- `maximized` reabre la ventana maximizada.
- La ventana siempre se centra en el área de trabajo de la pantalla, así que una posición antigua no puede esconderla.

`width` y `height` están en píxeles físicos. En una pantalla al 125%, una ventana de 1200 unidades se guarda como 1500, así que divide por `scaleFactor` al comparar el archivo con lo que ves en pantalla.

Mover una ventana entre pantallas con escalas distintas conserva su tamaño aparente: un tamaño guardado al 100% se convierte a la nueva pantalla, así que no se abre al doble en una al 150%.

Desconectar una pantalla, cambiar su resolución o moverla en la Configuración de Windows puede dejar un monitor guardado que ya no coincide. CyberFiles entonces recurre al monitor más cercano por posición y tamaño y, si hace falta, al principal.

Para restablecerlo, cierra la aplicación y elimina `cyberfiles-window.json`. El siguiente arranque crea un estado nuevo en la pantalla principal. No edites el archivo a mano con la aplicación abierta: se reescribe al cerrar.

Si tienes el código fuente, `npm run window:state` lee el archivo y muestra tanto el tamaño guardado como el que ves en pantalla, además de un aviso por cada valor que la aplicación reemplazaría en el siguiente arranque.

## El comando de compilación no creó un instalador

`npm run build:desktop` crea solo un ejecutable de depuración. Usa `npm run build:installer` para el paquete NSIS distribuible, y confirma que los requisitos previos de Tauri para Windows y NSIS están instalados. Las compilaciones públicas están disponibles en la [página de versiones de GitHub](https://github.com/CyberGems/CyberFiles/releases).
