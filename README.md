# Caso Olivia para GitHub Pages

Abre `index.html` desde GitHub Pages para realizar una primera entrevista con Oli. El modelo se descarga y ejecuta en el navegador mediante WebLLM. Las instrucciones de la paciente y los criterios del feedback están en `app.js` y pueden inspeccionarse desde el navegador.

## Publicación

1. Crea un repositorio público en GitHub y sube `index.html`, `style.css` y `app.js` a su raíz.
2. En **Settings → Pages**, selecciona **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`.
3. Abre el enlace que indique GitHub Pages, pulsa **Empezar evaluación** y espera a que termine la descarga.

No necesita clave API. Requiere un navegador compatible con WebGPU, una conexión adecuada para la primera descarga y suficiente memoria en el dispositivo. La aplicación no envía las conversaciones a un servidor propio ni guarda su contenido. Los archivos del modelo se descargan desde la distribución de WebLLM y pueden quedar almacenados en la caché del navegador. La página y el prompt serán públicos al publicarlos en GitHub Pages desde una cuenta gratuita.

## Funcionamiento y revisión docente

La primera pantalla expone el caso y abre la entrevista mediante «Empezar evaluación». Un cierre escrito por el estudiante, por ejemplo «Vamos a dejarlo aquí por hoy», hace que Oli se despida y se active el feedback. El botón «Finalizar sesión» también inicia el feedback. «Empezar una nueva entrevista» borra la conversación de la pestaña.

El feedback utiliza los cinco criterios de la rúbrica 2026, puntúa cada uno de 0 a 2 y muestra una intervención literal procedente de la conversación para justificar una puntuación positiva. Cuando no puede verificar una respuesta del modelo, no presenta una nota y permite reintentar. Para entrevistas largas, procesa todos los tramos y conserva la mejor evidencia por criterio. Este método puede perder relaciones entre tramos y las puntuaciones automáticas necesitan supervisión docente.

El botón «Descargar conversación» genera un TXT local con toda la entrevista. Tras finalizar con éxito, el mismo botón añade las puntuaciones, explicaciones y evidencias literales del feedback. La descarga no envía el archivo a la profesora ni a ningún servidor; para recogerlo se necesita una entrega posterior o un servicio de recepción configurado aparte.

Esta versión utiliza Qwen2.5 de 1,5B con contexto de 4K y una adaptación abreviada de la ficha original de Olivia. Para responder en conversaciones largas, conserva las diez intervenciones más recientes. La calidad clínica del rol y del feedback debe probarse con entrevistas reales antes de usarla como actividad evaluable. Es posible que algunos móviles y tabletas no tengan WebGPU o memoria suficiente para cargar el modelo.

Se fija WebLLM en la versión 0.2.82 por un fallo de versiones posteriores que puede producir «Object has already been disposed» en algunas GPU durante la generación. Si aparece ese error, cierra por completo el navegador antes de probar de nuevo. Esta corrección aún requiere validación en el dispositivo afectado.
