# Rota

App de coche compartido para los trabajadores de un centro logístico con turnos rotativos. Proyecto intermodular de 2º de DAM (San Valero).

Rota propone el turno que le toca a tu grupo cada día y enseña todos los viajes de ese día y turno, con la zona de la que sale cada uno. Si un conductor cancela, sus pasajeros reciben una notificación en el móvil con otras opciones.

## Estado
Fase de definición y diseño (AA1). Todavía no hay código.

## Partes
- App Android (Java)
- API con Spring Boot
- Base de datos MariaDB en Docker
- Notificaciones con Firebase Cloud Messaging
- Mapa con Mapbox

## Organización del trabajo
Cada tarea es un issue con su etiqueta de prioridad y su hito, y se sigue en el tablero del proyecto (GitHub Projects).
- Avances: la tarjeta pasa de "Por hacer" a "En curso" y a "Hecho", y cada commit lleva el número del issue (por ejemplo "#4 chat: enviar mensajes").
- Incidencias: issue con la etiqueta "incidencia".
- Cambios sobre lo planificado: issue con la etiqueta "cambio" y se actualiza la memoria.

Proyecto con datos de prueba: no usa datos reales de nadie.
