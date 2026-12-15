# Changelog

## v1.0.2

Versión centrada en la seguridad y coherencia de las operaciones:

- **Limpieza acotada a la unidad fijada:** al fijar una unidad concreta (por ejemplo `D:`) en resultados, tanto «Limpiar unidad» como «Revisar unidad» actúan exclusivamente sobre esa unidad y nunca incluyen archivos de otras unidades.
- **Restauración de lotes respetando filtros:** restaurar un lote en Historial con búsqueda o filtro de estado activo solo recupera los elementos visibles del filtro, sin restaurar archivos ocultos.
- **Exclusiones personales en el buscador de duplicados:** el buscador de duplicados exactos respeta las rutas excluidas en Ajustes tanto al analizar como justo antes de mover copias a la Papelera.
- **Vaciado seguro de la Papelera en dos modos:** ahora puedes elegir entre **«Vaciar solo de RescueSpace»** (elimina únicamente los archivos enviados por RescueSpace, dejando intactos los borrados desde otras aplicaciones) o **«Vaciar toda la Papelera»** con advertencia explícita e irreversible. Además, los archivos grandes y duplicados movidos a la Papelera quedan registrados en el historial local.
- **Comparador de duplicados sin tope de 16 GiB:** eliminada la cuota artificial de 16 GiB, añadida huella rápida de 3 puntos (inicio, centro y final) y comparación streaming con progreso real y cancelación inmediata en archivos muy grandes.
- **Botón «Apoyar» reubicado en la cabecera:** se elimina el pie flotante para evitar que tape botones o controles inferiores en cualquier vista.

## v1.0.1

- Nueva animación vectorial del emblema de RescueSpace en la pantalla de inicio (SVG ligero con pausa automática en segundo plano y soporte para movimiento reducido).

## v1.0.0

Primera versión pública de RescueSpace para Windows (instalador NSIS bilingüe y ejecutable portable).

### Novedades principales
- **Análisis por fases con checkpoints:** recorrido paralelo por unidad, verificación byte a byte de archivos `.zip`, `.7z` y `.rar` ya extraídos, temporales antiguos, cachés GPU/apps e instaladores antiguos en Descargas.
- **Seguridad primero:** envío por defecto a la Papelera con historial local y restauración individual o por lotes en tiempo real; exclusión automática de instaladores antiguos en «Limpieza rápida» y re-verificación justo antes de tocar cualquier archivo.
- **Compresión de juegos (Steam, Epic Games y GOG):** progreso en directo, cancelación segura, comprobación de espacio libre antes de restaurar y soporte para carpetas personalizadas.
- **Más espacio:** archivos grandes olvidados, mapa interactivo de carpetas y duplicados exactos con copia protegida y cancelación en vivo.
- **Interfaz en español e inglés** cambiable desde Ajustes, unidades estilo Windows (1024) o SI (1000) y exclusión persistente de carpetas.
