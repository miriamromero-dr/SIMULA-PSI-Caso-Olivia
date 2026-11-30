# Caso Olivia para GitHub Pages · modelo local de 4B

Abre `index.html` desde GitHub Pages para realizar una primera entrevista con Oli. El modelo se descarga y ejecuta en el navegador mediante WebLLM. Las instrucciones de la paciente y los criterios del feedback están en `app.js` y pueden inspeccionarse desde el navegador.

## Publicación

1. En el repositorio público existente, sube los cuatro archivos de este ZIP a la raíz. Confirma la sustitución de `index.html`, `style.css`, `app.js` y `README.md` con **Commit changes**.
2. Mantén GitHub Pages configurado con **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
3. Tras la publicación, abre la URL habitual del caso, actualiza la página y pulsa **Empezar evaluación**.

No necesita clave API. Requiere un navegador compatible con WebGPU, una conexión adecuada para la primera descarga y suficiente memoria en el dispositivo. La aplicación no envía las conversaciones a un servidor propio ni guarda su contenido. Los archivos del modelo se descargan desde la distribución de WebLLM y pueden quedar almacenados en la caché del navegador. La página y el prompt serán públicos al publicarlos en GitHub Pages desde una cuenta gratuita.

## Funcionamiento y revisión docente

La primera pantalla expone el caso y abre la entrevista mediante «Empezar evaluación». Un cierre escrito por el estudiante, por ejemplo «Vamos a dejarlo aquí por hoy», hace que Oli se despida y se active el feedback. El botón «Finalizar sesión» también inicia el feedback. «Empezar una nueva entrevista» borra la conversación de la pestaña.

El feedback utiliza los cinco criterios de la rúbrica 2026, puntúa cada uno de 0 a 2 y muestra una intervención literal procedente de la conversación para justificar una puntuación positiva. Cuando no puede verificar una respuesta del modelo, no presenta una nota y permite reintentar. Para entrevistas largas, procesa todos los tramos y conserva la mejor evidencia por criterio. Este método puede perder relaciones entre tramos y las puntuaciones automáticas necesitan supervisión docente.

El botón «Descargar conversación» genera un TXT local con toda la entrevista. Tras finalizar con éxito, el mismo botón añade las puntuaciones, explicaciones y evidencias literales del feedback. La descarga no envía el archivo a la profesora ni a ningún servidor; para recogerlo se necesita una entrega posterior o un servicio de recepción configurado aparte.

Esta versión utiliza Qwen3 de 4B con contexto de 4K, sin modo de razonamiento para la entrevista ni el feedback, y una adaptación abreviada de la ficha original de Olivia. La respuesta aparece progresivamente mientras se genera; eso reduce la espera percibida, pero no la duración total del cálculo. Se ajustan los parámetros y las instrucciones para reducir repeticiones. Para responder en conversaciones largas, conserva las diez intervenciones más recientes. La calidad clínica del rol y del feedback debe probarse con entrevistas reales antes de usarla como actividad evaluable. El modelo requiere aproximadamente 3,4 GB de memoria gráfica según WebLLM y se dirige a ordenadores compatibles, no a un uso general en móviles o tabletas.

Se fija WebLLM en la versión 0.2.82 por un fallo de versiones posteriores que puede producir «Object has already been disposed» en algunas GPU durante la generación. Si aparece ese error, cierra por completo el navegador antes de probar de nuevo. Esta corrección aún requiere validación en el dispositivo afectado.
