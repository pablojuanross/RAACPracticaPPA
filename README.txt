ACTUALIZACION PARA GITHUB PAGES: SIMULACRO DE EXAMEN

Reemplazar en la raiz del repositorio RAACPracticaPPA:
- index.html
- app.js
- sw.js
- manifest.webmanifest

Conservar sin cambios:
- questions_ANAC_385.json
- questions_actualizadas_471.json
- images/

Nuevo modo: simulacro de 100 preguntas aleatorias, 120 minutos, aprobado con 75 o mas correctas. Historial por banco en localStorage del dispositivo. El reloj utiliza una fecha limite real y continua al cerrar y reabrir la web app. No borrar datos del sitio si se quiere conservar el historial. La version web requiere HTTPS para service worker.

IMPORTANTE: los dos archivos JSON ya deben estar en el repositorio. Este ZIP es una actualizacion de la interfaz, no el paquete completo.
