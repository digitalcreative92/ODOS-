# ODOS — Seguimiento y Evaluación de Procesos

## Publicar en GitHub Pages
1. Crea un repositorio nuevo (por ejemplo `odos-app`).
2. Sube a la raíz únicamente `index.html`, `config.js`, `odos-icon.png` y `odos-banner.jpg`.
3. En Settings → Pages, elige Deploy from a branch, selecciona `main` y `/ (root)`, y guarda.
4. Espera a que GitHub Pages publique el sitio y abre la URL indicada.
5. En iPhone, abre la URL en Safari → Compartir → Añadir a pantalla de inicio.

## Activaciones
Los códigos se validan localmente, sin servidor. La activación queda guardada en el almacenamiento del navegador/dispositivo. Los códigos no se pueden revocar ni evitar que se reutilicen en otros dispositivos sin un servidor. Los códigos de seis dígitos dentro de un archivo público tampoco son un sistema de seguridad fuerte.

**No publiques `ODOS_codigos_activacion_PRIVADO.txt` ni lo incluyas en el repositorio.** `config.js` contiene hashes para comprobar códigos; los códigos legibles se entregan en un archivo privado separado.

## Datos y respaldos
Los datos se guardan en el dispositivo/navegador. Descarga respaldos periódicos desde Contacto. Borrar datos del navegador puede borrar la información local; restaura desde un respaldo JSON. No existe sincronización entre dispositivos sin servidor.

## Dependencias PDF
La generación de PDF usa jsPDF y AutoTable desde CDN; se requiere conexión a internet para cargar esas bibliotecas.
