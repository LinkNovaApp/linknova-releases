# LinkNova 1.0.7

## Novedades

- Mejora la navegación con el mando en Android TV, incluidos el D-pad, Atrás y
  el cierre de menús de tres puntos.
- Conserva mejor el foco al volver de un menú, una edición o una cancelación,
  para continuar desde la misma fila.
- Mantiene el orden guardado de listas, favoritos e historial y evita mezclar
  elementos al usar filtros.
- Amplía la compatibilidad con Android 7.0 y versiones posteriores.
- Actualiza la comprobación de disponibilidad de actualizaciones y la instalación
  mediante el instalador de Android.
- Reforza la protección parental: los códigos protegidos siguen solicitando el
  PIN antes de abrirlos.
- Añade variantes específicas para ARMv7, ARM64 y x86_64, además de la versión
  universal.

## Correcciones

- Atrás cierra primero el menú o diálogo abierto y no debe intentar salir de
  LinkNova desde la pantalla principal.
- Se recupera el foco en filas y acciones después de cancelar una edición,
  cerrar un menú o finalizar una operación.
- Se estabiliza la navegación entre favoritos e historial al cambiar de filtro
  o reordenar elementos.
- Se mejora la apertura protegida de enlaces y la navegación posterior al
  introducir el PIN.
- El actualizador conserva mejor las descargas y valida identidad, firma,
  tamaño y versión antes de instalar.
- Se corrigen problemas de compatibilidad encontrados en Android Lint sin cambiar
  el mínimo Android 7.0 ni el identificador de la aplicación.

## Validación de esta versión

- Flutter Analyze: sin errores ni incidencias.
- 119 pruebas Flutter superadas.
- Android Lint Release, Lint Vital Release y Lint Debug superados.
- Pruebas Kotlin superadas.
- Las cuatro APK fueron verificadas.
- Firma, identidad, versión, arquitectura y alineación 16 KB comprobadas.

No se han realizado pruebas en dispositivos físicos.
