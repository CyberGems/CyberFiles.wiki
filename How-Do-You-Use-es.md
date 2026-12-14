[English](How-Do-You-Use) · **Español**

# ¿Cómo se usa CyberFiles?

## Empieza desde Este equipo

La aplicación de escritorio se abre en una vista de Este equipo en lugar de elegir una carpeta por ti. Muestra:

- Las unidades disponibles.
- Los dispositivos portátiles conectados (teléfonos, tabletas y cámaras mediante MTP/PTP).
- Accesos directos a carpetas comunes de Windows: Escritorio, Documentos, Descargas, Imágenes, Música y Vídeos.

Selecciona una unidad, un dispositivo o una carpeta para empezar a explorar. Las ubicaciones poco comunes, como Objetos 3D, se excluyen intencionadamente.

La barra lateral contiene solo ubicaciones: Acceso rápido, unidades, dispositivos portátiles conectados, carpetas avanzadas de Windows, la Papelera de reciclaje y Recientes.

- Abrir una ubicación de la barra lateral en una pestaña nueva está activado de forma predeterminada y se puede cambiar en [Configuración](Settings-es).
- Oculta el panel con **Ctrl+L**, el botón junto al conmutador de propiedades o la paleta de comandos. Ambos paneles ocupan entonces todo el ancho y la elección se guarda en este dispositivo automáticamente.
- Los directorios grandes se cargan de forma progresiva: al desplazarte cerca del final se añaden más filas automáticamente mientras la barra de estado mantiene el recuento completo de archivos, carpetas y elementos.

## Dispositivos portátiles (MTP/PTP)

Los teléfonos, tabletas y cámaras conectados aparecen automáticamente en **Este equipo**, en la barra lateral y en la paleta de comandos (**Ctrl+K**) con iconos de dispositivo y barras de capacidad de almacenamiento. Los dispositivos de almacenamiento USB que ya tienen una letra de unidad estándar aparecen solo como unidades para que nada se duplique.

Al abrir un dispositivo se navega mediante rutas virtuales `mtp:\` (por ejemplo, `mtp:\Nombre del dispositivo\Almacenamiento interno\DCIM`). Dentro de una carpeta de almacenamiento puedes:

- Explorar subcarpetas y ver miniaturas y vistas previas de archivos (texto, imágenes, PDF, audio y vídeo).
- Crear carpetas o archivos de texto y pegar imágenes desde el portapapeles.
- Renombrar elementos.
- Ejecutar transferencias en cola de copia o movimiento con progreso.
- Abrir la carpeta en el Explorador de archivos de Windows o inspeccionar las propiedades de Windows.

CyberFiles te avisa cuando se conecta o desconecta un dispositivo portátil.

Si un teléfono está bloqueado o en modo Solo carga, sigue apareciendo para que puedas abrirlo y ver la indicación de desbloquear la pantalla y elegir **Transferencia de archivos (MTP)**, junto con un botón **Actualizar**. CyberFiles también actualiza automáticamente una vista de dispositivo abierta en cuanto Windows detecta el cambio de modo USB.

Consulta [Operaciones de archivos y seguridad](File-Operations-and-Safety-es#dispositivos-portátiles-mtpptp) para ver el borrado permanente y los límites actuales de MTP.

## Acceso rápido

Añade una carpeta desde el botón **+** de la barra lateral o haz clic derecho en una carpeta de la lista de archivos y elige **Añadir al Acceso rápido**. Los accesos directos personalizados se pueden renombrar o quitar de la barra lateral.

Elige **Manual** para ordenar los accesos directos arrastrando su agarrador. Con un agarrador enfocado, **Alt+Arriba** y **Alt+Abajo** también lo mueven. Elige **A–Z** o **Z–A** para ordenar por nombre. CyberFiles recuerda el modo de orden y el orden manual seleccionados en este dispositivo.

## Recientes

**Recientes** es una ubicación virtual de la barra lateral que enumera los archivos que abriste o previsualizaste en CyberFiles, los más recientes primero. Se alimenta del propio registro de acceso de la aplicación, no de Windows. En la vista Detalles, la columna modificado se convierte en **Última apertura**, para que puedas ordenar por ella.

Haz clic derecho en una entrada para quitarla de la lista, o vacía todo el historial desde el menú del panel.

Las acciones de pegar, soltar, crear y comprimir no están disponibles allí, como en la Papelera de reciclaje, porque la ubicación no tiene una carpeta propia.

## Navega por las carpetas

- Haz doble clic en una carpeta o pulsa **Entrar** para abrirla.
- Usa la barra de direcciones para moverte: cada segmento es clicable, un segmento padre retrocede y hacer clic en el segmento actual actualiza el listado. El chevrón del borde derecho abre las carpetas recientes. Escribir o pegar la ruta de un archivo lo abre con la app predeterminada de Windows.
- Pulsa **Retroceso** para ir a la carpeta padre.
- Cuando está activado, hacer doble clic en un área vacía del panel de archivos también va a la carpeta padre. Este comportamiento se puede desactivar en Configuración.
- Usa las pestañas de carpeta para mantener ubicaciones abiertas. Cada panel tiene sus propias pestañas y su propio estado de navegación. Haz clic derecho en una pestaña para ver opciones para duplicar, renombrar, colorear, bloquear, reabrir o cerrar pestañas. Haz clic derecho en la barra de pestañas para moverla encima o debajo de la lista o a cualquiera de los lados del panel. Cuando la barra se llena, las pestañas parcialmente recortadas se muestran al pasar el cursor.
- El botón de **lista de pestañas** de la barra de pestañas abre todas las pestañas abiertas con una búsqueda por nombre o ruta.

  - Haz clic en una entrada para saltar a esa pestaña, usa su X para cerrarla o cierra todo excepto la pestaña activa desde el pie.
  - Cuando la barra de pestañas se llena, las flechas de desplazamiento (pulsa y mantén para deslizar) mantienen cada pestaña al alcance, y el botón de añadir está junto a la última pestaña mientras haya espacio.
- Usa los controles de disposición para alternar entre un panel único, división vertical o división horizontal.

Con los gestos del ratón activados, mantén pulsado el botón derecho del ratón en la lista de archivos y arrastra a la izquierda para retroceder, a la derecha para avanzar, arriba para llegar al principio de la lista o abajo para llegar al final. Cambiar de dirección bruscamente o mantener dos segundos cancela el gesto, y un clic derecho simple sigue abriendo el menú contextual.

La barra lateral nunca cambia del árbol de ubicaciones cuando navegas o seleccionas algo, así que el árbol permanece disponible mientras trabajas. Copia la ruta de la carpeta actual, crea un ZIP de ella o abre el diálogo de propiedades de Windows desde la barra de acciones del panel y el menú contextual.

## Elige una vista

Hay cuatro vistas disponibles: Detalles, Lista, Cuadrícula y Mosaicos. **Ctrl+1** a **Ctrl+4** alternan entre ellas, y los menús de vista del panel, el menú contextual y la cabecera ofrecen las mismas opciones.

En la vista Detalles, las columnas muestran nombre, tipo, tamaño, fecha de creación y fecha de modificación. Haz clic derecho en cualquier cabecera para mostrar extensión o atributos de Windows (`R`, `H`, `S`), arrastra un divisor para redimensionar y pulsa las cabeceras para ordenar.

La Cuadrícula y los Mosaicos dibujan las mismas previsualizaciones que el Explorador de archivos de Windows, a través de la propia canalización de miniaturas del Shell:

- Fotogramas de vídeo y portadas de audio.
- Primeras páginas de PDF y Office.
- Pilas de fotos para carpetas que contienen imágenes.
- HEIC o AVIF cuando Windows tiene un códec para ellos.

Los formatos sin proveedor de previsualización recurren al icono del archivo, y el conmutador **Miniaturas en las vistas de archivos** en [Configuración](Settings-es) desactiva las miniaturas de los elementos.

**Ctrl+rueda del ratón** o **Ctrl+=** / **Ctrl+-** recorre las celdas de previsualización de Cuadrícula y Mosaicos por cuatro tamaños, recordados por carpeta; los menús de vista ofrecen los mismos tamaños.

El control de bloqueo mantiene el estilo de vista, el orden de ordenación y el ancho de las columnas Detalles al navegar a otra carpeta. El bloqueo está desactivado de forma predeterminada, así que cada carpeta usa su estilo guardado o abre con una vista predeterminada automática (imágenes, música, vídeo o carpetas con vista de iconos en el Explorador usan Cuadrícula automáticamente).

Usa la vista Plana en la aplicación de escritorio para enumerar elementos de todas las subcarpetas visibles en una sola lista recursiva. El control está disponible cuando la carpeta abierta tiene subcarpetas visibles. Desactívalo para volver solo a los contenidos directos.

## Disposiciones, sesiones y áreas de trabajo

Las preferencias diarias de los paneles se conservan por sí solas. La disposición de los paneles (panel único, división vertical u horizontal), la visibilidad de la barra lateral y la previsualización, los tamaños de división, la posición de las pestañas de carpeta y el orden y ancho de las columnas Detalles se guardan en este dispositivo tras cada cambio, y CyberFiles se reabre con la misma disposición.

El gestor de **Disposiciones y sesiones** (botón de la barra de herramientas en la cabecera, también accesible desde la paleta de comandos) almacena instantáneas con nombre además de eso:

- Un **perfil de disposición** conserva la disposición, los tamaños de división, las columnas y la posición de la pestaña en el momento de guardarlo. Cargar un perfil aplica su instantánea de inmediato; esto es lo esperado, porque restaurar un perfil debe reproducir exactamente lo que almacenó. El gestor marca el perfil en uso como **Activo** y muestra **Guardado** o **Sin guardar** según si la disposición actual coincide con su instantánea.
- Un **perfil de sesión** conserva las pestañas, carpetas e historial de navegación de ambos paneles.
- Un **área de trabajo** empareja un perfil de disposición y un perfil de sesión en un solo conmutador que puedes cargar en cualquier momento.

Cerrar CyberFiles con cambios de disposición o sesión sin guardar pregunta qué hacer antes de salir: **Guardar y continuar** escribe el estado actual en los perfiles activos, y **Descartar cambios** deja los perfiles como estaban. Cargar un perfil, área de trabajo o sesión diferente solicita la misma pregunta primero.

Si CyberFiles se cierra por la fuerza, se bloquea o se corta la energía, las pestañas en uso (incluido su historial y sus filtros activos) se guardan continuamente en disco mediante escrituras atómicas.

El próximo arranque abre un diálogo de **Recuperación de sesión** que compara lo que estaba en vuelo con la sesión que arrancaría normalmente:

- Recuentos de pestañas.
- Estado por pestaña.
- La pestaña activa de cada panel.

Elige recuperar o descartar. Una salida limpia borra la instantánea, así que el diálogo solo aparece tras un fallo real. Con varias instancias permitidas, la instantánea se comparte entre instancias y la última escritura gana.

La primera vez que se ejecuta una versión de CyberFiles con este sistema de perfiles, la apariencia en uso en ese momento se conserva en perfiles llamados **Disposición anterior** y **Sesión anterior** (en la interfaz en español, **Diseño anterior** y **Sesión anterior**), siempre que difiera del valor predeterminado integrado. Puedes cargarlos, renombrarlos o eliminarlos como cualquier otro perfil.

## Selecciona e inspecciona elementos

Haz clic en un elemento para seleccionarlo. Usa **Ctrl+A** para seleccionar todos los elementos visibles. Mantén **Mayús** mientras haces clic o pulsas una tecla de flecha para seleccionar un rango. Con la lista de archivos enfocada, al escribir se rellena el filtro del panel; desactiva **Al escribir se activa el filtro** en [Configuración](Settings-es) para saltar a un nombre de archivo coincidente.

Cada panel tiene una sola fila de acciones:

- Sin selección contiene el filtro, el recuento de elementos y el menú.
- Con una selección cambia al chip de recuento, las acciones del panel (copiar, mover, renombrar, copiar ruta, eliminar) y el mismo menú.

Al hacer clic en el nombre de un elemento ya seleccionado se inicia un renombrado en línea.

Seleccionar un elemento también llena el panel derecho de previsualización y propiedades:

- Los archivos de audio y vídeo se reproducen en su sitio con controles del reproductor, transmitidos desde el disco.
- Los formatos que el reproductor no puede manejar ofrecen abrir el archivo con su aplicación.
- En la aplicación de escritorio, el botón de propiedades de Windows (**Alt+Enter**) abre el diálogo original de Windows, mientras que **Ctrl+Enter** abre el editor integrado de **Fechas y atributos**.
- El panel de propiedades muestra insignias de atributos `R` (Solo lectura), `H` (Oculto) y `S` (Sistema) junto con el resto de metadatos.
- Los escaneos de carpetas en tooltips, columna Tamaño, Propiedades y vista previa de archivos comprimidos se cancelan de inmediato al retirar el puntero o cambiar de selección.
- Al enfocar la barra de filtrado se abre el historial persistente con filtros fijados, y los menús contextuales integran **Mostrar más opciones** del Explorador como flyout con sus iconos nativos.

Cuando se borra la selección, el panel derecho puede mostrar la carpeta que se está explorando. Al hacer clic en un área sin usar del panel de archivos se borra la selección actual. Si el panel derecho está cerrado, usa la acción de previsualización o Propiedades para abrirlo.

La barra de estado resume el contenido de la carpeta, el tamaño de la selección y la capacidad de la unidad activa. Sus contadores son botones:

- El recuento de elementos abre los accesos directos de selección (todos, solo archivos, solo carpetas).
- El recuento seleccionado borra la selección.
- El tamaño de la carpeta explica qué suma.

Pasa el puntero sobre sus detalles de almacenamiento o reloj para ver desgloses mayores, incluida la fecha y hora completas.

## Arrastrar y soltar

Dentro de CyberFiles, arrastra elementos entre paneles o sobre carpetas, migas de pan, pestañas y ubicaciones de la barra lateral para copiarlos o moverlos, con una insignia flotante que muestra el destino y la acción antes de soltar.

- **Sobre la barra de direcciones**: suelta una carpeta en la parte vacía de la barra para abrirla, o suelta un archivo para mostrar la carpeta que lo contiene con el archivo seleccionado. Soltar varios elementos a la vez funciona solo cuando todos están en la misma carpeta; si no, CyberFiles explica por qué no se hizo nada. Los segmentos de las migas dentro de la barra conservan su comportamiento de copiar o mover.

  - La insignia cambia a **Ir a** con una flecha, así queda claro que soltar navega en lugar de copiar.
  - Funciona con elementos arrastrados desde un panel y con elementos arrastrados desde Windows.
- **Desde Windows hacia CyberFiles**: arrastra archivos o carpetas desde el Escritorio o el Explorador de archivos de Windows hacia cualquier panel de archivos, fila o tarjeta de carpeta, segmento de la barra de direcciones, pestaña inactiva (mantener el puntero la activa según tu ajuste de pestañas al pasar el cursor), tarjeta de carpeta o unidad de Este equipo o ubicación de la barra lateral (Acceso rápido, árbol de carpetas o unidades).

  - Acercarse a los bordes de una lista desplazable la desplaza automáticamente.
  - Mantén **Ctrl** para copiar o **Mayús** para mover; la insignia flotante se actualiza en vivo mientras arrastras.
- **Desde CyberFiles hacia Windows**: arrastra elementos seleccionados más allá del borde exterior de la ventana de CyberFiles para ceder el arrastre de forma fluida al sistema nativo de Windows sobre el Escritorio, el Explorador de archivos u otras aplicaciones de escritorio.

  - Las rutas locales y de red permiten copiar, mover y enlazar, actualizando el panel de origen al terminar.
  - Los elementos de dispositivos portátiles (MTP) permiten solo copiar.
  - Consulta [Operaciones de archivos y seguridad](File-Operations-and-Safety-es#reglas-de-arrastrar-y-soltar-con-windows) para ver las reglas y límites completos.

## Archivos de archivo

Selecciona un archivo ZIP o RAR para previsualizar sus entradas en el panel derecho. Los archivos protegidos por contraseña solicitan una contraseña cuando es necesario. Usa las acciones contextuales para extraer el archivo aquí o en una carpeta con el nombre del archivo. CyberFiles puede crear archivos ZIP a partir de elementos seleccionados o de la carpeta actual; la creación de ZIP actualmente no añade contraseña.

## Comandos y navegación

Pulsa **Ctrl+K** para buscar comandos y ubicaciones en la paleta de comandos.

## Búsqueda

Pulsa **Ctrl+F** para buscar por nombre, ruta y contenido que CyberFiles pueda leer. El contenido disponible depende del tipo de archivo y de la implementación de búsqueda actual. La búsqueda no promete que todos los formatos estén indexados. Usa el control de historial de búsqueda para reutilizar o quitar consultas recientes, o vacía el historial.

## Importante antes de cambiar archivos

En la aplicación de escritorio de Windows, Copiar, Mover, Renombrar, Renombrar en lote, Nueva carpeta y las operaciones de archivo cambian el sistema de archivos real.

- Revisa el origen y el destino antes de confirmar una operación.
- Los conflictos de nombre reciben un nombre distinto en lugar de sobrescribir el elemento existente.
- Algunas operaciones pueden informar de finalización parcial cuando fallan rutas individuales.
- Las operaciones compatibles recientes se pueden deshacer desde el historial de la barra de herramientas o desde el menú contextual del panel.

Consulta [Operaciones de archivos y seguridad](File-Operations-and-Safety-es) para conocer los límites actuales. La vista previa del navegador es para pruebas de interfaz y no realiza estas operaciones nativas de disco.
