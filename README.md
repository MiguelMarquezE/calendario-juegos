# calendario-juegos

Calendarios de versiones de juegos, uno por juego, para suscribirse desde Outlook.com (o Calendario de Apple).

| Juego | Archivo | URL de suscripción |
| --- | --- | --- |
| Honkai: Star Rail | hsr.ics | https://raw.githubusercontent.com/MiguelMarquezE/calendario-juegos/main/hsr.ics |
| Wuthering Waves | wuwa.ics | https://raw.githubusercontent.com/MiguelMarquezE/calendario-juegos/main/wuwa.ics |
| Zenless Zone Zero | zzz.ics | https://raw.githubusercontent.com/MiguelMarquezE/calendario-juegos/main/zzz.ics |
| Neverness to Everness | nte.ics | https://raw.githubusercontent.com/MiguelMarquezE/calendario-juegos/main/nte.ics |
| Arknights: Endfield | endfield.ics | https://raw.githubusercontent.com/MiguelMarquezE/calendario-juegos/main/endfield.ics |
| Silver Palace | silverpalace.ics | https://raw.githubusercontent.com/MiguelMarquezE/calendario-juegos/main/silverpalace.ics |
| Ananta | ananta.ics | https://raw.githubusercontent.com/MiguelMarquezE/calendario-juegos/main/ananta.ics |

Cada archivo es un VCALENDAR propio con X-WR-CALNAME = nombre del juego y su color sugerido (X-APPLE-CALENDAR-COLOR y COLOR). El color real lo fija el usuario en su app de calendario. Un juego nuevo = un archivo nuevo con el mismo encabezado, más una fila en esta tabla.

## Tipos de evento (por versión)

| Tipo | UID | Título | Duración |
| --- | --- | --- | --- |
| Versión | `juego-X.Y@calendario-juegos` | `Nombre completo X.Y - Personaje1 / Personaje2` (personajes promocionales 5★/6★ nuevos de la versión, en orden de fase; el nombre de la versión va en la primera línea de la descripción) | Desde la salida hasta la salida de la versión siguiente (TRANSP:TRANSPARENT) |
| Mantenimiento | `juego-X.Y-mant@…` | `… X.Y - Mantenimiento` | Ventana de mantenimiento (UTC) |
| Fase 2 de banners | `juego-X.Y-fase2@…` | `… X.Y - Fase 2: Personaje` (el 5★/6★ nuevo de la fase; si no hay, el rerun principal con "(rerun)") | Día completo |
| Livestream | `juego-X.Y-live@…` | `… X.Y - Livestream de preview` | Hora exacta si se conoce, si no día completo |

Si los personajes no se conocen: "por confirmar"; si solo hay filtraciones: nombres con "(especulación)".

Prefijos de UID: hsr, wuwa, zzz, nte, endfield, silverpalace, ananta.

## Descripción del evento de versión

Secciones, en este orden, cuando haya datos: Estado · NUEVOS 5★ (por fase: elemento/tipo, vía/arma/especialidad, rol, arma/cono/W-Engine/Motive de firma) · RERUNS · COLABORACIÓN · CONTENIDO · EQUIPOS SUGERIDOS · TIRADAS (conteo de bookkeeping F2P) · Fuentes · Revisado. Si no hay información oficial pero sí filtraciones o guías especulativas (personajes, kits, equipos, tiradas), se incluyen con la etiqueta "(especulación)" y se reemplazan cuando salga la información oficial. "Por confirmar" solo cuando no existe ni eso.

## Reglas

- El UID no cambia nunca. Al corregir un evento: SEQUENCE + 1, DTSTAMP nuevo y fecha "Revisado" actualizada.
- No anunciado: `[estimada]` en el título y STATUS:TENTATIVE. Confirmado: sin la marca y STATUS:CONFIRMED.
- Horas en UTC. Texto sin comas ni punto y coma (usar · o /); si se usan, escaparlas.
- CRLF y líneas plegadas a 75 octetos.
