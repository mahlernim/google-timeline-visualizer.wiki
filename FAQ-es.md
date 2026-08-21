# Preguntas frecuentes

[[English|FAQ]] · [[한국어|FAQ-ko]] · [[日本語|FAQ-ja]] · **Español** · [[Português|FAQ-pt]] · [[简体中文|FAQ-zh-CN]] · [[Français|FAQ-fr]]

## ¿Qué datos utiliza Timeline Visualizer?

Crea una animación de viaje a partir de un archivo `Timeline.json` exportado de Google Maps. No utiliza Google Fotos, los metadatos de las fotos ni la ubicación actual del dispositivo.

## ¿Funciona en iPhone o iPad?

Sí. Usa la [aplicación web](https://ahn-lab.org/google-timeline-visualizer/) en un navegador moderno. En iPhone o iPad puedes exportar los datos desde **Google Maps → foto de perfil → Configuración → Contenido personal → Exportar datos de Timeline**.

El APK descargable es solo para Android. No intentes instalarlo en un dispositivo Apple.

## ¿Qué debo descargar para Android?

Abre la [última versión](https://github.com/mahlernim/google-timeline-visualizer/releases/latest) y descarga el único archivo cuyo nombre termina en `.apk`. No necesitas los archivos de código fuente ni el archivo de suma de comprobación para instalar la aplicación.

Descarga el APK únicamente desde este repositorio.

## ¿Por qué no aparece en Google Play?

La aplicación todavía no se puede buscar públicamente en Google Play. Instala el APK desde la última versión de GitHub. Android puede pedirte que permitas temporalmente que el navegador o el gestor de archivos instale aplicaciones desconocidas. Puedes desactivar ese permiso después.

Se requiere Android 8.0 o posterior.

## ¿Cómo exporto Timeline.json?

En Android abre **Ajustes del teléfono → Ubicación → Servicios de ubicación → Timeline → Exportar datos de Timeline**. Los nombres pueden variar según el teléfono.

En iPhone o iPad abre **Google Maps → foto de perfil → Configuración → Contenido personal → Exportar datos de Timeline**.

Si el menú no aparece, consulta la [ayuda de Timeline de Google Maps](https://support.google.com/maps/answer/6258979?hl=es).

## ¿Por qué mi Timeline está vacío o faltan viajes antiguos?

Timeline Visualizer solo puede mostrar los datos que ya existen en el archivo exportado. No puede reconstruir ubicaciones de un periodo en el que Timeline de Google Maps estaba desactivado.

Si el historial desapareció después de cambiar o restablecer el teléfono, consulta primero la [guía de restauración](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/restore-google-maps-timeline.md). Restaura el historial en Google Maps y después exporta un nuevo archivo JSON.

## ¿Admite Apple Maps u otros archivos de ubicación?

Actualmente no. La entrada compatible es una exportación JSON de Timeline de Google Maps. Apple Maps utiliza un formato diferente. Consulta o comenta en [la solicitud de Apple Maps](https://github.com/mahlernim/google-timeline-visualizer/issues/100) en lugar de abrir un Issue duplicado.

## ¿Se carga mi historial de ubicaciones?

La aplicación Android procesa el JSON y crea los archivos en el dispositivo. La aplicación web los procesa dentro de la pestaña del navegador. El JSON, la ruta completa, los títulos, los fotogramas y los vídeos generados no se cargan al desarrollador.

Los mapas provienen de CARTO y utilizan datos de OpenStreetMap. Las solicitudes de mosaicos y la información normal de red pueden revelar a CARTO las zonas mostradas. La aplicación web también usa Cloudflare Web Analytics de forma agregada, sin incluir el contenido de Timeline ni las coordenadas de la ruta.

Consulta la [información de privacidad de Android](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy.md) o la [información de privacidad web](https://github.com/mahlernim/google-timeline-visualizer/blob/main/docs/privacy-web.md).

## ¿Puedo ocultar mi casa, mi trabajo u otro lugar privado?

Se está probando una función de ubicaciones privadas, pero todavía no forma parte de la versión estable normal. Revisa cuidadosamente cada vídeo o imagen antes de compartirlo públicamente.

## ¿Qué hago si falla la importación o la creación del vídeo?

1. Actualiza a la [última versión](https://github.com/mahlernim/google-timeline-visualizer/releases/latest).
2. Confirma que seleccionaste la exportación JSON de Timeline de Google Maps, no un ZIP ni otro archivo JSON.
3. Prueba un intervalo de fechas más corto, especialmente en dispositivos con poca memoria.
4. Anota la versión de la aplicación, la versión de Android o del navegador, el modelo del dispositivo, el tamaño aproximado del JSON, el periodo elegido y el mensaje de error exacto.
5. Pregunta primero en [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a). Abre un Issue si el problema se puede reproducir.

Nunca adjuntes ni publiques el Timeline JSON completo. Contiene un historial de ubicaciones sensible. Si se necesita un ejemplo, crea una muestra pequeña y anonimizada que conserve solo la estructura necesaria.

## ¿Dónde hago una pregunta o sugiero una función?

- Usa [Discussions Q&A](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/q-a) para ayuda y preguntas de uso.
- Usa [Discussions Ideas](https://github.com/mahlernim/google-timeline-visualizer/discussions/categories/ideas) para sugerencias iniciales.
- Usa [Issues](https://github.com/mahlernim/google-timeline-visualizer/issues) para errores reproducibles o funciones concretas y verificables.

Busca primero en la Wiki, Discussions y los Issues abiertos y cerrados.
