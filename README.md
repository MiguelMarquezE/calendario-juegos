# calendario-juegos

Calendario de versiones de juegos, para suscribirse desde Outlook.com.

URL de suscripción:

https://raw.githubusercontent.com/MiguelMarquezE/calendario-juegos/main/calendario.ics

Juegos: Honkai: Star Rail, Wuthering Waves, Zenless Zone Zero, Neverness to Everness, Arknights: Endfield, Silver Palace y Ananta.

Reglas de mantención:

- Un evento por versión. El UID (`juego-version@calendario-juegos`) no cambia nunca; al corregir un evento se sube `SEQUENCE` y se actualiza `DTSTAMP`.
- Versiones no anunciadas: `[estimada]` en el título y `STATUS:TENTATIVE`. Al confirmarse, se quita la marca y pasa a `STATUS:CONFIRMED`.
- Horas en UTC (Outlook las muestra en hora de Chile). Si no hay hora, evento de día completo.
- Archivo con saltos de línea CRLF y líneas de 75 caracteres como máximo.
