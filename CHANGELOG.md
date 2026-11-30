# Changelog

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
