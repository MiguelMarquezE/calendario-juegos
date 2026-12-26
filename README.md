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

## Alcance

Siempre se cubre la versión en curso (aunque le queden pocos días) y todas las versiones futuras: con eventos, personajes, equipos y tiradas. Las versiones terminadas no se actualizan más.

## Tipos de evento (por versión)

| Tipo | UID | Título | Duración |
| --- | --- | --- | --- |
| Fase | `juego-X.Y-f1@…`, `juego-X.Y-f2@…` (f3 si hay) | `Nombre completo X.Y · Fase N - Personaje` (5★/6★ nuevo de la fase; varios con " / "; si no hay nuevo, el rerun principal con "(rerun)") | Desde el inicio de la fase hasta el inicio de la siguiente (o de la versión siguiente). TRANSP:TRANSPARENT. Cada fase lleva la descripción completa de la versión |
| Versión sin fases anunciadas | `juego-X.Y@calendario-juegos` | `Nombre completo X.Y - Personaje1 / Personaje2` | Desde la salida hasta la salida de la versión siguiente. Cuando se anuncien las fases, se reemplaza por eventos de fase (el UID sin sufijo se elimina) |
| Mantenimiento | `juego-X.Y-mant@…` | `… X.Y - Mantenimiento` | Ventana de mantenimiento (UTC) |
| Livestream | `juego-X.Y-live@…` | `… X.Y - Livestream de preview` | Hora exacta si se conoce, si no día completo |

Si los personajes no se conocen: "por confirmar"; si solo hay filtraciones: nombres con "(especulación)".

Prefijos de UID: hsr, wuwa, zzz, nte, endfield, silverpalace, ananta.

## Descripción del evento de versión o fase

Primera línea: "Nombre de la versión: …". Todo evento de versión o de fase, incluida la versión en curso, lleva la sección EQUIPOS SUGERIDOS.

Secciones, en este orden, cuando haya datos: Estado · NUEVOS 5★ (por fase: elemento/tipo, vía/arma/especialidad, rol, arma/cono/W-Engine/Motive de firma) · RERUNS · COLABORACIÓN · CONTENIDO · EQUIPOS SUGERIDOS · TIRADAS (conteo de bookkeeping F2P) · Fuentes · Revisado. Si no hay información oficial pero sí filtraciones o guías especulativas (personajes, kits, equipos, tiradas), se incluyen con la etiqueta "(especulación)" y se reemplazan cuando salga la información oficial. "Por confirmar" solo cuando no existe ni eso.

## Reglas

- El UID no cambia nunca. Al corregir un evento: SEQUENCE + 1, DTSTAMP nuevo y fecha "Revisado" actualizada.
- No anunciado: `[estimada]` en el título y STATUS:TENTATIVE. Confirmado: sin la marca y STATUS:CONFIRMED.
- Horas en UTC. Texto sin comas ni punto y coma (usar · o /); si se usan, escaparlas.
- CRLF y líneas plegadas a 75 octetos.

## Fuentes de confianza del usuario (YouTube)

| Canal | Juegos |
| --- | --- |
| IWinToLose Gaming | Todos |
| Haruki Raiden | Wuthering Waves |
| Kanen | Wuthering Waves |
| Godlon | Honkai: Star Rail |
| Edyssey | Zenless Zone Zero · Silver Palace |

Para los demás juegos: fuentes transversales (Prydwen, Icy Veins, Game8, HoYoLAB) y, si no hay nada, blogs; hasta que el usuario indique otra fuente.

Reglas de precedencia para EQUIPOS SUGERIDOS y TIRADAS:

1. Cada línea termina con su fuente entre paréntesis, p. ej. "(Fuente: Godlon, 2026-12-15)" o "(Fuente: Icy Veins)". No hay líneas sin fuente.
2. Orden: primero las líneas de canales de la tabla (fuentes de confianza), después las de fuentes generales.
3. Por personaje: si al menos un canal de confianza ya habla de un personaje, se eliminan TODAS las líneas de fuentes generales sobre ese personaje (aunque digan algo distinto). Las fuentes generales solo se usan para personajes que ningún canal de confianza ha cubierto aún.
3b. Sin repeticiones: si una fuente de confianza ya cubre un equipo (mismo personaje y mismos compañeros, o la misma alternativa), se elimina la línea de fuente general que lo repite. Una línea general solo se mantiene si aporta algo que las de confianza no dicen.
4. Si dos fuentes de confianza dicen lo mismo, se fusionan en una sola línea con ambas fuentes: "(Fuente: Edyssey, 2026-12-08 · IWinToLose Gaming, 2026-12-02)".
5. La revisión en la nube nunca reemplaza ni borra líneas de fuentes de confianza; solo agrega líneas generales que no repitan lo ya cubierto. Lo de confianza lo reemplaza únicamente la revisión de YouTube (video más reciente del mismo canal) o una instrucción del usuario.
6. Si la información oficial contradice algo, se mantiene la línea y se agrega "(desactualizado: kit oficial distinto)".

Búsqueda de la revisión de YouTube (por par personaje–canal):

- Fecha de corte = fecha del último commit cuyo mensaje contenga "desde YouTube".
- Si un canal YA tiene una línea sobre un personaje: en ese canal se buscan solo videos de ese personaje publicados después de la fecha de corte.
- Si un canal AÚN NO tiene ninguna línea sobre un personaje (aunque otro canal sí la tenga): en ese canal se hace búsqueda amplia, desde unas 4 semanas antes de la salida de la versión del personaje hasta hoy.
