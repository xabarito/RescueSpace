<p align="center">
  <img src="assets/social-preview.png" alt="RescueSpace" width="760" />
</p>

# RescueSpace

Utilidad gratuita para Windows pensada para recuperar espacio en disco sin sustos. Funciona 100 % en local, sin telemetría, sin cuentas y sin borrar nada sin tu confirmación.

Empecé RescueSpace porque casi todos los limpiadores de Windows o borran cosas a ciegas o están llenos de bloqueos de pago, y entre cachés gráficas, instaladores olvidados, comprimidos ya extraídos y juegos de 100 GB es facilísimo quedarse sin sitio en el SSD.

## Descarga (Windows 10 / 11 · 64 bits)

Descarga la última versión desde la pestaña **[Releases](https://github.com/xabarito/RescueSpace/releases/latest)**:

- **`RescueSpace_1.0.1_x64-setup.exe`** — Instalador rápido para tu usuario (no pide administrador, crea acceso directo en Inicio y desinstala limpio).
- **`RescueSpace-1.0.1-portable-x64.exe`** — Ejecutable único portable, doble clic y listo.

> **¿Sale el aviso azul de Windows SmartScreen?**  
> Como RescueSpace es un proyecto independiente gratuito y no cuenta todavía con un certificado comercial de firma digital, Windows puede mostrar «Editor desconocido» la primera vez (*Más información → Ejecutar de todas formas*). En cada Release incluimos `SHA256SUMS.txt` y los enlaces de análisis en **VirusTotal** para que puedas comprobar cada archivo antes de abrirlo.

## Qué hace

- **Limpieza con verificación real:** encuentra temporales antiguos, cachés de GPU y apps, descargas rotas, instaladores antiguos (incluyendo `.exe` verificados por firma de instalador) y archivos `.zip` / `.7z` / `.rar` que ya tienen una copia extraída completa e idéntica al lado.
- **Papelera e historial:** por defecto todo va a la Papelera de reciclaje y queda guardado en un historial local desde el que puedes restaurar archivos sueltos o lotes enteros. Los instaladores antiguos y los comprimidos sin verificación completa nunca se marcan solos en «Limpieza rápida».
- **Compresión reversible de juegos:** detecta juegos de **Steam**, **Epic Games** y **GOG Galaxy** (o cualquier carpeta que añadas) y reduce lo que ocupan en disco sin afectar tus partidas ni mods, con progreso en directo, cancelación y restauración en un clic.
- **Más espacio:** archivos grandes olvidados, mapa de carpetas por tamaño y buscador de duplicados exactos byte a byte (protegiendo siempre una copia original).
- **Español e inglés:** cambiable al momento desde Ajustes.

## Privacidad y seguridad

- Funciona completamente sin conexión: no envía datos ni estadísticas a ningún servidor.
- Omite automáticamente carpetas críticas de Windows, archivos en la nube (OneDrive), enlaces simbólicos y credenciales.
- Re-comprueba cada archivo justo antes de moverlo o borrarlo para no tocar nada que haya cambiado desde el análisis.

## Comunidad y apoyo

- **Discord** (soporte, avisos de nuevas versiones y sugerencias): https://discord.gg/DdBSCh2HF
- **Apoyar el proyecto (Ko-fi):** https://ko-fi.com/xaba3 — RescueSpace es y seguirá siendo gratuito; las donaciones son 100 % voluntarias y ayudan a mantenerlo y mejorarlo.

## Licencia

RescueSpace es **Freeware** gratuito para uso personal (Todos los derechos reservados). Consulta `LICENSE` y `UnRAR-License.txt` incluidos en cada release.
