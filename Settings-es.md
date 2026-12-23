[English](Settings) · **Español**

# Configuración

Abre Configuración desde la barra de herramientas de la aplicación, pulsando **Ctrl+,** o desde la paleta de comandos (**Ctrl+K**). Las preferencias se guardan localmente en el dispositivo.

El campo de búsqueda de la parte superior (**Ctrl+F** para enfocar, **Esc** para limpiar) filtra las cinco pestañas a la vez: **General**, **Apariencia**, **Navegación**, **Carpetas** y **Atajos**.

Las opciones coincidentes permanecen visibles con su etiqueta de categoría y el conteo de resultados en vivo. El botón **Cerrar** está al pie de la barra de pestañas, bajo una confirmación **Guardado** que aparece brevemente tras cada cambio. El pie del panel abre **Acerca de** y muestra la versión de la aplicación.

## General

| Opción | Predeterminado | Descripción |
| --- | --- | --- |
| Idioma | Inglés | La interfaz está disponible en inglés, español, alemán, francés, italiano y portugués. |
| Formato de fecha y hora | Sistema | Elige cómo mostrar las fechas de creación y modificación: **Aplicación** (usa el idioma de CyberFiles con etiquetas relativas en fechas recientes), **Sistema** (configuración regional del sistema) o **Universal (ISO)** (año, mes, día y hora local ordenables), con vista previa en vivo. |
| Al cerrar el buscador de archivos (Ctrl+F) | Preguntar siempre | Elige si al cerrar el buscador con una búsqueda activa pide confirmación (**Preguntar siempre**), mantiene la consulta (**Conservar búsqueda**) o la limpia automáticamente (**Descartar búsqueda**). |
| Al iniciar CyberFiles | Continuar donde lo dejé | Elige qué abrir al arrancar: **Continuar donde lo dejé** (restaura el último espacio de trabajo o la última sesión y diseño utilizados), **Abrir Equipo** o **Abrir una sesión de carpetas guardada**. Cambiarlo aquí no cambia la sesión abierta en ese momento. |
| Sesión de pestañas | Sesión inicial | Se muestra solo cuando el inicio está configurado en **Abrir una sesión de carpetas guardada**. Elige la sesión inicial o cualquiera de los perfiles de sesión guardados en Disposiciones y sesiones. |
| Permitir varias instancias | Desactivado | Solo en escritorio. CyberFiles permite una sola instancia por defecto. Al activarlo se abre otra ventana en próximos lanzamientos, mientras las ventanas ya abiertas siguen activas. |

Las preferencias de disposición de paneles, columnas y vistas se guardan automáticamente en este dispositivo con independencia del comportamiento al iniciar. Consulta [¿Cómo se usa CyberFiles?](How-Do-You-Use-es#disposiciones-sesiones-y-áreas-de-trabajo) para ver cómo encajan los perfiles de disposición y sesión.

### Integración con Windows

| Opción | Predeterminado | Descripción |
| --- | --- | --- |
| Iniciar con Windows | Desactivado | Abre CyberFiles automáticamente al iniciar sesión mediante una entrada de ejecución por usuario en el registro de Windows. Desactivarlo elimina la entrada. |
| Iniciar minimizado | Activado | Se muestra solo mientras **Iniciar con Windows** está activado. Al iniciar sesión, CyberFiles abre discretamente en la bandeja del sistema en lugar de mostrar la ventana; los lanzamientos manuales siempre muestran la ventana. Consulta [Bandeja del sistema](System-Tray-es). |
| Añadir Abrir en CyberFiles al menú contextual del Explorador | Desactivado | Añade una entrada **Abrir en CyberFiles** al menú contextual de carpetas (y dentro de ellas) para abrirlas en CyberFiles. Se elimina al desactivar la opción o al desinstalar la aplicación. |
| Abrir carpetas y unidades con CyberFiles de forma predeterminada | Desactivado | Disponible solo en la edición instalada para Windows. Se aplica a tu cuenta de Windows para carpetas y unidades estándar del sistema de archivos; al desactivarlo se restaura la asociación anterior. Windows sigue gestionando `Win+E`, carpetas virtuales y diálogos del sistema. Muestra un botón para restaurar si otra app o Windows altera el registro. |
| Excepciones por carpeta (abrir en el Explorador de Windows) | Ninguna | Disponible cuando el manejador de carpetas predeterminado es compatible. Añade rutas absolutas o con variables de entorno (como `%USERPROFILE%\Carpeta`) o elige carpetas, activa **Incluir subcarpetas** por entrada, abre una entrada en el Explorador, quita entradas o usa **Importar JSON** y **Exportar JSON**. También se pueden alternar desde los menús contextuales de carpeta o panel y muestran una insignia. |
| Abrir CyberFiles al pulsar Win+E | Desactivado | Disponible solo en la edición instalada para Windows, de forma independiente al manejador de carpetas. Asigna el atajo del sistema `Win+E` a CyberFiles para tu usuario y restaura el Explorador de Windows al desactivarlo (u ofrece restaurarlo si se modificó externamente). |
| Al pulsar Win+E cuando CyberFiles ya está abierto | Solo traer la ventana al frente | Se muestra solo mientras **Abrir CyberFiles al pulsar Win+E** está activado. Elige **Solo traer la ventana al frente**, **Abrir una pestaña nueva en Este equipo** o **Abrir una pestaña nueva en la carpeta predeterminada**. |

Todas las opciones de integración con Windows escriben solo datos de registro por usuario (sin requerir aprobación de administrador) y leen el estado real del registro. Están disponibles únicamente en la aplicación de escritorio de Windows, y Configuración informa de un error si no se puede leer o actualizar el registro.

### Eliminación

| Opción | Predeterminado | Descripción |
| --- | --- | --- |
| Pedir confirmación antes de eliminar | Activado | Desactívalo para eliminar sin diálogo. Si lo desmarcaste desde el propio diálogo de eliminación, vuelve a activarlo aquí. |
| Borrado permanente por defecto | Desactivado | Se muestra cuando la confirmación está desactivada. Las eliminaciones omiten la Papelera de reciclaje y no se pueden deshacer. |

El diálogo de eliminación tiene una casilla **No preguntar de nuevo** que recuerda el modo marcado en ese mismo diálogo.

- La confirmación y esa respuesta recordada son independientes: volver a activar la confirmación restaura el diálogo sin perder el modo recordado.
- Al eliminar elementos en dispositivos portátiles (MTP/PTP) siempre se pide confirmación para el borrado permanente, sin importar este ajuste; consulta [Operaciones de archivos y seguridad](File-Operations-and-Safety-es#dispositivos-portátiles-mtpptp).

### Restablecer

**Restablecer ajustes de fábrica** devuelve las preferencias locales a su valor inicial:

- Ajustes, estilos de carpeta guardados, entradas del Acceso rápido, historial de Recientes y disposiciones y sesiones guardadas.
- Preferencias nativas almacenadas fuera de la interfaz: atajo global, preferencia de instancias, manejador predeterminado de carpetas de Windows, asociación de `Win+E` y excepciones de carpetas guardadas.

Tus archivos no se tocan, y la aplicación se recarga para aplicar los valores predeterminados.

## Apariencia

| Opción | Predeterminado | Descripción |
| --- | --- | --- |
| Tema | CyberFiles | Elige entre **CyberFiles** (oscuro), **Gris** (gris neutro) y **Claro** (superficie clara con contraste suave). Cada tarjeta previsualiza el tema con el tinte de acento en vivo, que eliges en la fila siguiente. |
| Tinte de acento | Cian | Elige entre diez tintes de acento: **Cian**, **Azul**, **Violeta**, **Fucsia**, **Rosa**, **Rojo**, **Coral**, **Ámbar**, **Verde** y **Plata**. |
| Tamaño de texto del lister | Normal | Escala a la vez el texto de las filas y de los encabezados de columnas de la lista de archivos: **Chico**, **Normal**, **Grande** o **Muy grande**. |
| Mostrar banners de notificación | Activado | Muestra confirmaciones y avisos breves con cierre automático. |
| Conteo de operaciones completadas | Activado | Muestra en el botón del centro de operaciones cuántas operaciones terminaron desde tu última revisión; el conteo se reinicia al abrir el panel. |
| Duración de los avisos | 3.2 s | Se muestra mientras los banners de notificación están activados. Ajusta cuánto tiempo permanecen en pantalla, de 1.5 a 15 segundos (en pasos de 0.5 s). Pasar el puntero sobre un aviso pausa la cuenta atrás y un botón de cierre lo descarta. |
| Calcular automáticamente el tamaño de carpetas | Activado | Calcula el tamaño total tras mantener el cursor sobre una carpeta durante 2 segundos; se pausa al salir y se cancela si no regresas pronto. |
| Mostrar tooltips | Activado | Muestra ayuda contextual al pasar el cursor o enfocar un control. |
| Etiquetas de la barra de herramientas | Inferior | Muestra el nombre de cada acción junto a su icono (**Sin etiqueta**, **Derecha**, **Izquierda**, **Inferior** o **Superior**). Los atajos de teclado siguen disponibles en la ayuda emergente de cada botón. |
| Estilo para elementos recientes | Activado | Aplica estilo a archivos y carpetas creados o modificados durante las últimas 24 horas (negrita y color automático del tema por defecto). Personaliza color del texto, negrita, cursiva, fondo de realce opcional, previsualiza el ejemplo o restablece el estilo. |
| Estilo para elementos ocultos | Activado | Aplica estilo a archivos y carpetas ocultos del sistema cuando se muestran desde la barra de la lista de archivos (cursiva y color automático del tema por defecto). Personaliza color del texto, negrita, cursiva, fondo de realce opcional, previsualiza el ejemplo o restablece el estilo. |
| Miniaturas de imágenes en tooltips | Activado | Muestra una miniatura al pasar el cursor sobre un archivo de imagen. |
| Miniaturas en las vistas de archivos | Activado | Muestra vistas previas al estilo del Explorador en Cuadrícula y Mosaicos (fotogramas de vídeo, documentos PDF y de Office, portadas de audio, pilas de fotos de carpetas y HEIC o AVIF si hay códecs) mediante la canalización de miniaturas de Windows Shell. Desactivarlo puede mejorar la velocidad en carpetas de red. |

## Navegación

| Opción | Predeterminado | Descripción |
| --- | --- | --- |
| Posición de las pestañas de carpetas | Arriba del listado | Coloca la barra de pestañas encima o debajo de la lista o a la izquierda o derecha de ambos paneles. Cámbialo aquí o desde el menú de la barra de pestañas. |
| Arrastre sobre pestañas | Activado (640 ms) | Activa una pestaña inactiva al mantener archivos arrastrados sobre ella (tanto arrastres internos como desde Windows). Espera configurable de 100 a 3000 milisegundos. |
| Tamaño de las pestañas | Ancho automático | Configura pestañas horizontales (**Ancho automático** con opción de mismo ancho [Desactivado] y reducción al mínimo [Activado, mínimo 100 px, máximo 220 px], o **Ancho fijo** [160 px]) y pestañas verticales (**Ancho automático** o **Ancho fijo** [160 px]) en píxeles lógicos que respetan la escala de pantalla. |
| Botón de cerrar pestaña (X) | Solo al pasar el cursor | Elige cuándo mostrar el botón de cierre en pestañas horizontales y verticales: **Solo al pasar el cursor (Hover)**, **Pestaña activa y al pasar el cursor** o **Siempre visible**. |
| Marquesina de títulos de pestaña | Activado | Desplaza los títulos de pestaña que no caben al pasar el cursor o enfocarlos con el teclado hasta mostrarlos completos; desactívalo para conservar siempre los puntos suspensivos. |
| Mostrar botón de pestaña nueva | Activado (Carpeta predeterminada) | Controla la visibilidad del botón `+` y configura qué abre una pestaña nueva (**Carpeta actual**, **Duplicar pestaña**, **Carpeta predeterminada**, **Carpeta personal**, **Pestaña vacía** o una **Ubicación** concreta). **Ctrl+T** y Nueva pestaña usan la acción elegida aunque el botón esté oculto. |
| Doble clic en la barra para abrir una pestaña | Activado (Carpeta predeterminada) | Abre una pestaña al hacer doble clic en un espacio vacío de la barra de pestañas, con su propia acción de contenido configurable. |
| Carpeta predeterminada para pestañas nuevas | Este equipo | Define la carpeta usada cuando una acción de pestaña nueva (o `Win+E`) apunta a **Carpeta predeterminada**, con selector de carpeta y botón **Usar Este equipo**. |
| Abrir ubicaciones de la barra lateral en pestaña nueva | Activado | Abre en una pestaña nueva una unidad, dispositivo portátil o carpeta frecuente elegida desde la barra lateral. |
| Insertar pestañas nuevas junto a la actual | Activado | Coloca las pestañas nuevas inmediatamente a la derecha de la pestaña activa; desactivado, se agregan al final. |
| Abrir carpetas y archivos con un clic | Desactivado | Desactivado, un clic selecciona y el doble clic abre. Activado, un clic abre elementos (en la Papelera de reciclaje sigue requiriendo doble clic). |
| Doble clic en el fondo para subir un nivel | Activado | Hacer doble clic en un área vacía del panel abre la carpeta padre. |
| Escribir activa el filtro | Activado | La primera letra que escribes en un panel rellena la barra de filtro (también con selección activa) en lugar de saltar al primer archivo que empieza por ella. Desactívalo para usar el salto clásico al teclear. |

La ordenación del Acceso rápido (**Manual**, **A–Z** o **Z–A**) se controla directamente desde la barra lateral.

## Carpetas

| Opción | Predeterminado | Descripción |
| --- | --- | --- |
| Mantener estilo entre carpetas (Lock) | Desactivado | Conserva vista, orden y ancho de las columnas Detalles al navegar cuando está activado. Desactivado, cada carpeta usa los valores predeterminados. Sincronizado con el conmutador Lock en la barra de herramientas del panel. |
| Estilos de carpeta guardados | Ninguno | Enumera estilos por carpeta guardados mediante **Guardar estilo para esta carpeta** en el menú contextual. Edita Vista, Ordenar por, Dirección y Agrupar por de cada ruta, o quita estilos guardados aquí. |

## Atajos

| Opción | Predeterminado | Descripción |
| --- | --- | --- |
| Atajo global | Activado (Alt+Shift+F) | Solo en escritorio. Muestra u oculta CyberFiles incluso cuando está en la bandeja del sistema. Actívalo o desactívalo, graba una combinación nueva (debe incluir al menos una tecla modificadora: Alt, Ctrl, Shift o Windows; **Esc** cancela) o restaura `Alt+Shift+F`. Informa de un error si otra aplicación ya usa esa combinación. |
| Gestos de mouse con clic derecho | Activado | Mantén pulsado el clic derecho en la lista de archivos y arrastra a izquierda o derecha para retroceder o avanzar, o hacia arriba o abajo para ir al principio o al final de la lista. Cambiar bruscamente de dirección o mantener 2 segundos cancela el gesto; un clic derecho normal abre el menú contextual. |

Las opciones exclusivas de escritorio, incluidos el atajo global, el control de varias instancias y la integración con Windows, solo están disponibles en la aplicación de escritorio para Windows.
