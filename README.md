# Ringside v0.1.1
PWA personal de puntuación de boxeo. HTML/CSS/JS estáticos, sin dependencias ni compilación.

## Publicación
Settings → Pages → Deploy from a branch → main → /(root) → Save. Abrir la URL HTTPS y usar «Instalar aplicación» en Chrome. Pruebas locales: python -m http.server 8000.

## Funciones
Combates manuales, puntuación 10–9/8/7 o 10–10, deducciones independientes, registro de caídas, notas, asaltos dudosos, modo juez ciego, corrección y finalización anticipada, histórico, PNG, exportación JSON (sin importación todavía), persistencia local y PWA offline tras la primera visita. No es una tarjeta oficial.

## Calendario (pendiente de validar con datos reales)
Boxerbook requiere clave para aplicaciones. Obtenerla en https://boxerbook.com/developers/account; no colocarla en Pages ni en commits. Para uso personal, desplegar integration/worker.js como Worker y configurar el secreto BOXERBOOK_KEY y la variable PAGES_ORIGIN (origen, sin ruta). Pegar su URL HTTPS en Ajustes de Ringside. El intermediario de ejemplo consulta when=today, hasta 50 elementos por solicitud, y guarda temporalmente la respuesta. Revisar esquema, paginación y cobertura cuando haya acceso real; no garantiza todo el calendario. El selector de fecha filtra el calendario descargado y permite fecha manual; consulta remota de fechas pasadas/futuras aún no implementada. No se muestran resultados ni pronósticos en la interfaz. No abrir enlaces de fuente en modo sin spoilers. Los datos se atribuyen a Boxerbook. No distribuir ni usar comercialmente sin permiso correspondiente. Restricción CORS no es autenticación del Worker; para exposición pública aplicar autenticación y límites adicionales.

API: https://boxerbook.com/developers. El entorno de desarrollo no pudo acceder al JSON real; se han usado fixtures sintéticos para verificar el adaptador. La integración no está probada de extremo a extremo. No se usa scraping de BoxRec.

## Pruebas
node --experimental-default-type=module --test core.test.js
