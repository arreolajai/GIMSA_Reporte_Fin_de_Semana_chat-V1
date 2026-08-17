# GIMSA – Reporte de Fin de Semana V2

Aplicación PWA offline-first.

## Funciones implementadas

* IndexedDB local.
* Crear, editar y eliminar reportes.
* Edición sobre el mismo ID/folio.
* Autosave.
* Actividades dinámicas.
* Fotografías.
* Personal sábado/domingo.
* Historial y búsqueda.
* Duplicar reporte.
* Generación de PDF local mediante canvas + PDF.
* Compartir PDF mediante Web Share API cuando el dispositivo lo permite.
* Alternativa: descargar PDF y abrir WhatsApp Web.
* Respaldo/restauración JSON.
* PWA con Service Worker.

## Uso

1. Descomprime el ZIP.
2. Para probar la PWA con Service Worker, sirve la carpeta con un servidor local (por ejemplo VS Code Live Server).
3. En celular/tablet, instala la PWA desde el navegador compatible.
4. Para compartir por WhatsApp, usa “Compartir / WhatsApp”. En dispositivos compatibles aparecerá el menú nativo de compartir.

## Nota

La función de WhatsApp no finge un envío. La app genera un PDF real y usa la capacidad de compartir archivos del sistema. Si el navegador no permite compartir archivos, descarga el PDF y ofrece WhatsApp Web como alternativa.



Autor: Jaime Arreola · v1.0



