# calendario-juegos

Calendario de versiones de juegos, para suscribirse desde Outlook.com.

URL de suscripción:

https://raw.githubusercontent.com/MiguelMarquezE/calendario-juegos/main/calendario.ics

Juegos: Honkai: Star Rail, Wuthering Waves, Zenless Zone Zero, Neverness to Everness, Arknights: Endfield, Silver Palace y Ananta.

## Tipos de evento (por versión)

| Tipo | UID | Título | Duración |
| --- | --- | --- | --- |
| Versión | `juego-X.Y@calendario-juegos` | `Nombre completo X.Y - Nombre de la versión` | Desde la salida hasta la salida de la versión siguiente (TRANSP:TRANSPARENT) |
| Mantenimiento | `juego-X.Y-mant@…` | `… X.Y - Mantenimiento` | Ventana de mantenimiento (UTC) |
| Fase 2 de banners | `juego-X.Y-fase2@…` | `… X.Y - Fase 2 de banners` | Día completo |
| Livestream | `juego-X.Y-live@…` | `… X.Y - Livestream de preview` | Hora exacta si se conoce, si no día completo |

Prefijos de UID: hsr, wuwa, zzz, nte, endfield, silverpalace, ananta.

## Descripción del evento de versión

Secciones, en este orden, cuando haya datos: Estado · NUEVOS 5★ (por fase: elemento/tipo, vía/arma/especialidad, rol, arma/cono/W-Engine/Motive de firma) · RERUNS · COLABORACIÓN · CONTENIDO · EQUIPOS SUGERIDOS · TIRADAS (conteo de bookkeeping F2P) · Fuentes · Revisado. Si no hay información oficial pero sí filtraciones o guías especulativas (personajes, kits, equipos, tiradas), se incluyen con la etiqueta "(especulación)" y se reemplazan cuando salga la información oficial. "Por confirmar" solo cuando no existe ni eso.

## Reglas

- El UID no cambia nunca. Al corregir un evento: SEQUENCE + 1, DTSTAMP nuevo y fecha "Revisado" actualizada.
- No anunciado: `[estimada]` en el título y STATUS:TENTATIVE. Confirmado: sin la marca y STATUS:CONFIRMED.
- Horas en UTC. Texto sin comas ni punto y coma (usar · o /); si se usan, escaparlas.
- CRLF y líneas plegadas a 75 octetos.
