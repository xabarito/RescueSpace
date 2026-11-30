# Seguridad y privacidad

RescueSpace funciona 100 % en local en tu equipo Windows. No tiene telemetría, analítica ni conexión a servidores externos durante el análisis.

## Protecciones integradas

- **Análisis en solo lectura:** ningún escaneo mueve ni borra archivos automáticamente.
- **Papelera por defecto:** la limpieza envía los archivos a la Papelera de reciclaje de Windows (salvo confirmación explícita de borrado permanente) y mantiene un historial local para restaurar archivos sueltos o lotes completos.
- **Carpetas protegidas:** se omiten automáticamente carpetas críticas de Windows, credenciales, enlaces simbólicos/junctions y archivos en la nube (OneDrive) no descargados localmente.
- **Verificación justo antes de limpiar:** se re-comprueba tamaño y marca temporal de cada archivo antes de reciclarlo o borrarlo para evitar tocar cualquier archivo modificado desde el análisis.

## Verificación de descargas

Cada versión oficial incluye el archivo `SHA256SUMS.txt` con las firmas SHA-256 del instalador y del ejecutable portable para que puedas comprobar que el archivo descargado está intacto.

## Reportar un problema

Si encuentras un error o quieres reportar un problema de seguridad, puedes abrir un issue en este repositorio o escribirnos en el servidor oficial de Discord: https://discord.gg/DdBSCh2HF.
