# MI TEAM v1.1 — Piensa, analiza y dirige

Aplicación web progresiva (PWA), independiente de CRONOS. No necesita cuenta ni servidor de datos. El ZIP contiene la aplicación completa, no un parche.

## Instalación
1. Extrae todos los archivos. Conserva sus nombres y súbelos a la raíz de un repositorio NUEVO, separado de CRONOS.
2. Para usar GitHub Pages, configura el alojamiento según los permisos de tu cuenta. Antes de publicar considera que el código contiene tablas matemáticas privadas: no uses un repositorio o una página accesible al público si deseas mantenerlas en reserva. Alternativamente, sirve los archivos en un alojamiento privado HTTPS.
3. Abre la dirección web en Chrome Android y selecciona Instalar aplicación o Añadir a pantalla de inicio, si aparece. No es un APK. La instalación PWA requiere HTTPS (o localhost). Puedes abrir index.html localmente para una prueba básica, pero el almacenamiento desde archivos locales depende del navegador.
4. Exporta respaldos JSON periódicamente. Los datos se guardan en el navegador y origen web específicos. Cambiar de dirección, navegador o limpiar datos puede hacer que no aparezcan.

## Uso
- Mis equipos: crea cada equipo por separado (5, 8, 11).
- Mi equipo: registra jugadores, posiciones múltiples, titulares, disponibilidad y retiros recuperables. Ordena por valoración externa, propia o entrenamiento.
- Importar valoración: carga una foto e intenta leerla; revisa o edita el texto `Nombre;posición;puntuación;minutos;dorsal` (una línea por jugador). Las posiciones pueden separarse por / y las puntuaciones o minutos desconocidos quedan vacíos. OCR nativo si está disponible o Tesseract.js 5.1.1 descargado bajo demanda desde CDN; puede necesitar internet y no se verificó con fotografías reales en este entorno. Las imágenes se procesan en el navegador. Alternativa manual. No publiques capturas privadas.
- Entrenamientos: registra una sesión y sus valoraciones manuales. No se inventan entrenamientos ausentes.
- Quinto partido: registra cinco marcadores propios (más reciente primero) y expulsiones. Se reutilizan las tablas y funciones de Doctor Strange del CRONOS V12.5. Origen no tiene equivalencia automática. El Tensiómetro también conserva su fórmula original. Se requieren cinco resultados con rojas conocidas para la actualización desde historial.
- Situación: registra posición, puntos, vecinos de tabla, partidos restantes, diferencia de goles, objetivo y valoración manual. La propuesta de formación es provisional, no una fórmula de clasificación validada.
- Formaciones: compara motores A/B, elige manualmente, sugiere titulares disponibles por posición y fuente de puntuación. Las cinco formaciones de fútbol 11 interpretan los dibujos; fútbol 5 y 8 dispone de dos esquemas manuales cada uno, sin equivalencias cualitativas aún.
- Partido: modo director técnico o solo resultado. Minuto manual, marcador, dos pulsaciones de cada signo por jugador y franja, adición a 4,5 en fútbol 11 de 90 min, amarilla -2,5, roja -5, sustituciones con límite 0–10 o sin límite (sin reingreso en esta versión). Segunda amarilla se registra como expulsión con -5 adicional. Los avisos de sustitución de un amonestado en ventaja usan diez minutos del partido; si se pierde la ventaja se cancela y al recuperarla se inicia un nuevo plazo. Las sugerencias de rotación y cambio táctico son experimentales; umbrales provisionales explícitos en pantalla. No sustituyen al entrenador ni aplican automáticamente cambios.
- Historial: estadísticas por motor y coincidencia, únicamente para la formación elegida y objetivo evaluable. Valoraciones propias, externas y de entrenamiento separadas. Las valoraciones históricas son promedios simples de los datos disponibles. Para evitar sumar minutos dos veces vincula la captura con el partido propio (o usa misma fecha y rival cuando ya existe).
- Respaldo: exporta y restaura todos los equipos en JSON. No utiliza el almacenamiento de CRONOS.

## Pruebas y límites
Se verificó sintaxis JavaScript y mediante pruebas de lógica en Node: cinco lecturas, tensión, renderizado de módulos con DOM simulado, límite de pulsaciones, amonestación/contador, sustituciones, expulsiones, guardado y separación de equipos. El entorno bloqueó la navegación del navegador de pruebas a direcciones locales y archivos, por lo que no se comprobó visualmente en un navegador real ni la instalación PWA ni OCR. Versión inicial experimental.

## Actualización V1.1 — Posiciones
Se mantienen los códigos internos de V1.0 y su almacenamiento. Se muestran nombres completos de posiciones, con volante 6/8/10 y defensa 2/4 (por ahora 2 lateral derecho y 4 lateral izquierdo). Extremo genérico permite cubrir ambos lados; extremo específico conserva su lado. La importación acepta nombres o códigos, separados por /. No se cambiaron tablas ni puntuaciones. Para actualizar, reemplaza los archivos en el mismo alojamiento, sin borrar datos; exporta antes un respaldo.
