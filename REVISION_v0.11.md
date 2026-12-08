# AnatoMed v0.11 — Registro de revisión

## Alcance
Revisión estructural de 30 guías (426 apartados), 1.500 preguntas y 295 entradas de Neoplasias. Cotejo académico focalizado: 26 datos de frecuencia con sus páginas docentes, discrepancias ya anotadas de von Willebrand, NII e hipertensión pulmonar, y examen de referencias temáticas. No constituye certificación académica de cada afirmación ni cotejo exhaustivo línea por línea de las 30 guías.

## Cambios verificables
- Texto de las 30 guías, títulos, identificadores y respuestas correctas conservados. Se actualizan los pies de figura con procedencia y página del archivo docente.
- Enlace de la alternativa sobre lesión irreversible (C1, clase 1, mv09-03) corregido al tema de causas y respuesta al estrés. Pregunta sobre seminoma (C2, clase 13, rv010-18) distingue marcadores inmunohistoquímicos de marcador sérico; pauta no cambia. Frecuencia de Wilms precisa que se trata de tumor primario maligno.
- 593 JPEG nativos recuperados directamente de los apuntes/presentaciones sin recomprimir; 40 paneles y 1 recortes/conversiones conservados; nueve imágenes sustituidas por la misma figura de Robbins con más resolución, cotejadas visualmente.
- Imágenes pequeñas (<400 px de lado mayor): 172 antes, 163 después. Se señala la resolución limitada en el visor. No se utilizó escalado artificial.
- Validación de respaldos reforzada, conservación de archivos de progreso ilegibles, actualización inmediata del índice de lectura y bloqueo del modo de examen al responder. Retiradas las etiquetas internas sobre el proceso de reescritura del inicio y evaluación.
- Los 600 ítems MC conservan 4 opciones y distribución 5/5/5/5 por clase. Máximo de 10 palabras por opción; 8 preguntas tienen diferencia de 4 palabras entre extremos. No se alteraron opciones para evitar invalidar respuestas guardadas.

## Figuras sustituidas (Robbins 10.ª edición)
| Figura | Página impresa | Resolución anterior | Nueva resolución |
|---|---:|---:|---:|
| Carcinoma urotelial papilar del uréter | 954 | 305×245 | 696×560 |
| Extrofia vesical | 955 | 309×269 | 705×614 |
| Patrones morfológicos de neoplasia vesical | 957 | 306×264 | 699×601 |
| Tumores papilares vesicales, aspecto macroscópico | 959 | 306×280 | 699×639 |
| Carcinoma in situ (enfermedad de Bowen) | 965 | 313×258 | 714×589 |
| Carcinoma epidermoide invasor del pene | 965 | 306×229 | 699×523 |
| Epididimitis aguda supurativa | 968 | 310×251 | 707×573 |
| Torsión testicular e infarto hemorrágico | 968 | 311×211 | 709×481 |
| Seminoma, aspecto macroscópico | 970 | 321×213 | 732×486 |

## Pendiente antes de declarar una revisión académica exhaustiva
- Cotejo individual de las 1.500 preguntas y de todos los párrafos de las guías con las páginas originales. Los enlaces y respuestas se verificaron estructuralmente, no se certificaron clínicamente.
- Revisión semántica individual de las 295 entradas del catálogo, de las 34 asociaciones y de las figuras restantes; sustitución de imágenes de baja resolución cuando se disponga de una correspondencia exacta.
- Verificar derechos de redistribución de imágenes antes de cualquier publicación pública. La edición sigue siendo de estudio personal y no oficial.

## Pruebas funcionales
Comprobadas en Chromium mediante documento y scripts inyectados y almacenamiento local simulado (el entorno bloquea la navegación al origen de prueba). Se verificaron las 30 guías y sus 30 evaluaciones, recuentos de preguntas y figuras, actualización de progreso y notas, puntuación de alternativas y completaciones, banco de errores, rechazo de respaldo inválido, exportación/importación válida, búsqueda, filtros y modo de memorización de Neoplasias, visor con una imagen real de mayor resolución, modo oscuro y ancho móvil. No se certifica el comportamiento de file:// en todos los navegadores. Las 643 imágenes se decodificaron y sus rutas se verificaron.
