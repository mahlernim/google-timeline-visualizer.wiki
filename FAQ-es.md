# Preguntas frecuentes

[[English|FAQ]] · [[한국어|FAQ-ko]] · [[日本語|FAQ-ja]] · **Español** · [[Português|FAQ-pt]] · [[简体中文|FAQ-zh-CN]] · [[Français|FAQ-fr]]

- Android · [Instala Timeline Visualizer Original de MahlerLab desde Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer)
- iPhone, iPad u ordenador · [Abre la aplicación web](https://ahn-lab.org/google-timeline-visualizer/)

## ¿Qué datos utiliza Timeline Visualizer?

Crea una animación de viaje a partir de un archivo JSON de Timeline exportado de Google Maps, como `Timeline.json` o `location-history.json`. No utiliza Google Fotos, los metadatos de las fotos ni la ubicación actual del dispositivo.

## ¿Funciona en iPhone, iPad o un ordenador?

Sí. Usa la [aplicación web](https://ahn-lab.org/google-timeline-visualizer/) en un navegador compatible, sin instalar nada. En iPhone o iPad puedes exportar los datos desde **Google Maps → foto de perfil → Configuración → Contenido personal → Exportar datos de Timeline** y guardar el JSON en Archivos. Para usarla en un ordenador, exporta el JSON desde el teléfono, transfiérelo al ordenador y ábrelo en la aplicación web.

Para crear MP4 en iPhone o iPad se necesita Safari 16.4 o posterior con soporte de codificación H.264. Mantén abierta la pestaña del navegador mientras se crea el vídeo. El APK descargable es solo para Android.

## ¿Cómo instalo la aplicación en Android?

Instala [Timeline Visualizer Original de MahlerLab desde Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer). Se requiere Android 8.0 o posterior. Google Play indica si tu dispositivo y tu país son compatibles.

Como alternativa, abre la [última versión de GitHub](https://github.com/mahlernim/google-timeline-visualizer/releases/latest) y descarga el archivo cuyo nombre termina en `.apk`. No necesitas los archivos de código fuente ni el archivo de suma de comprobación para instalar la aplicación. Descarga el APK únicamente desde este repositorio.

Solo al instalar el APK, Android puede pedirte que permitas temporalmente que el navegador o el gestor de archivos instale aplicaciones desconocidas. Puedes desactivar ese permiso después.

## ¿Cómo reconozco la aplicación original?

En Google Play, busca [Timeline Visualizer Original](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer) y comprueba que el desarrollador sea **MahlerLab**. El sitio oficial es [ahn-lab.org/google-timeline-visualizer/](https://ahn-lab.org/google-timeline-visualizer/) y el repositorio del código fuente es [mahlernim/google-timeline-visualizer](https://github.com/mahlernim/google-timeline-visualizer).

Otras aplicaciones o sitios pueden usar nombres similares. Comprueba el desarrollador y utiliza estos enlaces oficiales. Timeline Visualizer es independiente y no está afiliado a Google ni cuenta con su respaldo.

## ¿Cómo exporto Timeline.json?

En Android abre **Ajustes del teléfono → Ubicación → Servicios de ubicación → Timeline → Exportar datos de Timeline**. Los nombres pueden variar según el teléfono.

En iPhone o iPad abre **Google Maps → foto de perfil → Configuración → Contenido personal → Exportar datos de Timeline**.

Si el menú no aparece, consulta la [ayuda de Timeline de Google Maps](https://support.google.com/maps/answer/6258979?hl=es).

## ¿Por qué mi Timeline está vacío o faltan viajes antiguos?

Timeline Visualizer solo puede mostrar los datos de Timeline que hayas importado. El diario de viajes de Android puede conservar el historial útil de importaciones anteriores. No puede reconstruir ubicaciones de un periodo en el que Timeline de Google Maps estaba desactivado.

Si el historial desapareció después de cambiar o restablecer el teléfono, consulta primero la [guía de restauración](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/restore-google-maps-timeline.md). Restaura el historial en Google Maps y después exporta un nuevo archivo JSON.

## ¿Admite Apple Maps u otros archivos de ubicación?

Actualmente no. La entrada compatible es una exportación JSON de Timeline de Google Maps. Apple Maps utiliza un formato diferente. Consulta o comenta en [la solicitud de Apple Maps](https://github.com/mahlernim/google-timeline-visualizer/issues/100) en lugar de abrir un Issue duplicado.

## ¿Se carga mi historial de ubicaciones?

La aplicación Android procesa el JSON y crea los archivos en el dispositivo. La aplicación web los procesa dentro de la pestaña del navegador. El JSON, la ruta completa, los títulos, los fotogramas y los vídeos generados no se cargan al desarrollador.

El diario de viajes de Android guarda los viajes importados en el almacenamiento privado de este dispositivo. Está excluido de las copias de seguridad de Android y de las transferencias entre dispositivos. Al borrar el almacenamiento de la aplicación o desinstalarla, se elimina el diario. Conserva los archivos exportados originales si puedes necesitar importarlos de nuevo.

Los mapas provienen de CARTO y utilizan datos de OpenStreetMap. Las solicitudes de mosaicos y la información normal de red pueden revelar a CARTO las zonas mostradas. La aplicación web también usa Cloudflare Web Analytics de forma agregada, sin incluir el contenido de Timeline ni las coordenadas de la ruta.

Consulta la [información de privacidad de Android](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy.md) o la [información de privacidad web](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy-web.md).

## ¿Puedo ocultar mi casa, mi trabajo u otro lugar privado?

La versión estable no oculta la ubicación de tu casa, tu trabajo ni otros lugares privados. En Android y en la aplicación web, la opción **Ocultar fechas** elimina la fecha superpuesta en el vídeo y mantiene visible la distancia. No cambia el título ni oculta la ruta. Revisa el título y la ruta completa de cada vídeo o imagen antes de compartirlo públicamente.

## ¿Qué hago si falla la importación o la creación del vídeo?

1. Actualiza la aplicación Android desde [Google Play](https://play.google.com/store/apps/details?id=dev.mahlernim.timelinevisualizer) o desde la [versión oficial de GitHub](https://github.com/mahlernim/google-timeline-visualizer/releases/latest), según cómo la hayas instalado. Si usas la aplicación web, vuelve a cargar la página antes de seleccionar el archivo otra vez.
2. Confirma que seleccionaste una exportación JSON compatible de Timeline de Google Maps, como `Timeline.json` o `location-history.json`, no un ZIP ni un JSON de otro origen.
3. Si la importación funciona pero falla la creación del vídeo, prueba un intervalo de fechas más corto, especialmente en dispositivos con poca memoria.
4. Anota la versión de la aplicación, la versión de Android o del navegador, el modelo del dispositivo, el tamaño aproximado del JSON, el periodo elegido y el mensaje de error exacto.
5. Pregunta primero en [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a). Abre un Issue si el problema se puede reproducir.

Nunca adjuntes ni publiques el Timeline JSON completo. Contiene un historial de ubicaciones sensible. Si se necesita un ejemplo, crea una muestra pequeña y anonimizada que conserve solo la estructura necesaria.

## ¿Dónde hago una pregunta o sugiero una función?

- Usa [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a) para ayuda y preguntas de uso.
- Usa [Discussions Ideas](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/ideas) para sugerencias iniciales.
- Usa [Issues](https://github.com/mahlernim/google-timeline-visualizer/issues) para errores reproducibles o funciones concretas y verificables.

Busca primero en la Wiki, Discussions y los Issues abiertos y cerrados.
