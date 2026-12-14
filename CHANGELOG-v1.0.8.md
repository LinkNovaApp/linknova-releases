# LinkNova 1.0.8

## Novedades

### Transferencia de listas entre dispositivos

- **Transferencia por código QR:** exporta tus listas a un código QR que otro 
  dispositivo puede escanear o importar desde imagen o texto pegado. Perfecto 
  para compartir listas rápidamente o migrar a un nuevo móvil.
  
- **Transferencia segura por red local:** conecta dos dispositivos en la misma 
  red WiFi mediante emparejamiento con QR. Transfiere múltiples listas de forma 
  cifrada sin límite de tamaño. Ideal para migrar toda tu colección.

- **Vista previa antes de importar:** revisa las listas que vas a importar, 
  detecta duplicados y decide qué guardar.

- **Compatible con Android TV:** navega con el mando por todas las opciones de 
  transferencia. Funciona en dispositivos con y sin cámara.

**Acceso:** botón QR en la pantalla principal de listas.

### Ordenación de listas

- Las listas muestran por defecto las categorías y el contenido en el orden
  recibido del creador, cuando el servidor proporciona el orden original.
- Puedes elegir **Orden original** u **Orden alfabético** al añadir un código o
  desde el menú de tres puntos de una lista. Cada lista guarda su preferencia.
- La fecha de actualización continúa en primer lugar y los enlaces de apoyo
  mantienen su prioridad, independientemente de la ordenación elegida.
- Favoritos e Historial disponen de una preferencia de ordenación independiente.
  Volver al orden original conserva tu orden guardado.
- Se mejora la comparación alfabética de nombres con letras y números decorativos.

## Correcciones

- **Orden alfabético + filtro "Todos"**: ahora las categorías se agrupan por tipo
  de contenido (AceStream, HLS/TS/Video, TVGRAM, Web/Telegram, Otros) antes de
  ordenarse alfabéticamente dentro de cada grupo. Anteriormente se mezclaban
  todos los tipos alfabéticamente.
  
- **Android TV - Foco durante actualizaciones**: se corrige el escape de foco
  hacia el texto del changelog cuando se inicia la descarga de una actualización.
  Ahora el foco permanece en el botón de descarga/instalación y el progreso y
  botones inferiores permanecen visibles y accesibles con el mando durante toda
  la descarga.

## Mejoras

- Los filtros y las categorías respetan la preferencia de ordenación.
- Los favoritos se ordenan dentro de su categoría antes de dividirlos en páginas.
- Se conserva el contenido guardado y se informa cuando el servidor o la caché
  no pueden confirmar el orden original.
- Los nuevos controles están disponibles en castellano e inglés y reutilizan el
  manejo de menús y diálogos de Android TV.
- Se mantienen la compatibilidad Android 7.0 o posterior, los códigos añadidos,
  los favoritos, el historial y la protección parental.

## Archivos de instalación

- ARMv7 (`armeabi-v7a`)
- ARM64 (`arm64-v8a`)
- x86_64
- Universal

El despliegue de esta versión requiere actualizar la API predeterminada para
que conserve el orden de origen.
