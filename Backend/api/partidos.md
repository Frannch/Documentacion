

# Partidos

La API de partidos combina WebSockets para observar el juego en tiempo real y endpoints REST para las acciones del director técnico (DT).

## Autenticación

Los dos WebSockets reciben el JWT en el parámetro `token`. Los endpoints REST protegidos usan:

```http
Authorization: Bearer <token>
```

## WebSockets

### Listar partidos en vivo

**Conexión:** `/websocket/partidos-en-vivo?token=<jwt>`

Al conectar, el servidor envía un mensaje `PARTIDOS_EN_VIVO` con el resumen de los partidos activos:

```json
{
  "tipo": "PARTIDOS_EN_VIVO",
  "partidos": [
    {
      "id_partido": 42,
      "tipo": "amistoso",
      "club_local": { "id": 10, "nombre": "Los Pibes" },
      "club_visitante": { "id": 20, "nombre": "Futbot FC" },
      "marcador": [1, 0]
    }
  ]
}
```

Mientras la conexión siga abierta, puede recibir:

```json
{ "tipo": "PARTIDO_DISPONIBLE", "id_partido": 42 }
```

o:

```json
{ "tipo": "PARTIDO_NO_DISPONIBLE", "id_partido": 42 }
```

Estos eventos indican que el partido se agregó o quitó del catálogo. Para obtener su estado y detalles, conectarse al canal de ese partido.

### Observar un partido

**Conexión:** `/websocket/partidos/{id_partido}?token=<jwt>`

Cualquier usuario con un JWT válido puede observar un partido activo. Al conectar —también al reconectar— el servidor envía primero `PARTIDO_INICIAL` y luego el estado actual en `PARTIDO_ESTADO`.

`PARTIDO_INICIAL` contiene los datos de contexto:

```json
{
  "tipo": "PARTIDO_INICIAL",
  "id_partido": 42,
  "puede_dirigir": true,
  "tick": 15,
  "ticks_totales": 600,
  "cancha": {
    "ancho": 100,
    "alto": 60,
    "limites": {
      "x_min": 0,
      "x_max": 100,
      "y_min": 0,
      "y_max": 60
    }
  },
  "clubes": {
    "local": {
      "id": 10,
      "nombre": "Los Pibes",
      "escudo": "/static/uploads/local.jpg"
    },
    "visitante": {
      "id": 20,
      "nombre": "Futbot FC",
      "escudo": "/static/uploads/visitante.jpg"
    }
  },
  "formaciones": {
    "local": 1,
    "visitante": 2
  },
  "alineaciones": {
    "local": {
      "titulares": [1, 2, 3],
      "suplentes": [4, 5, 6]
    },
    "visitante": {
      "titulares": [11, 12, 13],
      "suplentes": [14, 15, 16]
    }
  }
}
```

`puede_dirigir` es `true` si el usuario autenticado es dueño de uno de los clubes que juega el partido. El frontend puede usarlo para mostrar los controles del DT, pero el backend vuelve a validar los permisos en cada acción.

`escudo` es una ruta pública. Para mostrar la imagen, combínala con el origen del backend; por ejemplo, `http://127.0.0.1:8000/static/uploads/local.jpg`.

`PARTIDO_ESTADO` contiene el estado actual del juego:

```json
{
  "tipo": "PARTIDO_ESTADO",
  "id_solicitud": 7,
  "id_partido": 42,
  "tick": 15,
  "ticks_totales": 600,
  "marcador": [1, 0],
  "resultado_penales": [0, 0],
  "ganador_definicion": null,
  "equipo_ganador": null,
  "pelota": { "x": 50, "y": 30, "vx": 0, "vy": 0 },
  "jugadores": [
    { "id": 1, "equipo": 0, "x": 20, "y": 30 }
  ]
}
```

Los mensajes de estado pueden incluir `id_liga` cuando el partido pertenece a una liga. Durante el juego se reciben eventos como `PARTIDO_TICK`, `PARTIDO_PAUSADO`, `PARTIDO_REANUDADO` y `PARTIDO_FINALIZADO`. En partidos definidos por penales también se envían eventos de la tanda.

Al reconectar, el cliente debe usar el nuevo `PARTIDO_INICIAL` y el `PARTIDO_ESTADO` recibido para reconstruir la vista; no depender solamente de los ticks que pudo haber perdido mientras estaba desconectado.

**Errores de conexión:**

- Token faltante o inválido: el WebSocket se cierra por política de acceso.
- Partido no activo o no disponible: se recibe `ERROR_PARTIDO` y la conexión se cierra con código `4404`.

```json
{
  "tipo": "ERROR_PARTIDO",
  "codigo": 404,
  "id_partido": 42,
  "mensaje": "Partido finalizado o no disponible."
}
```

## Acciones del DT

Las acciones REST solo funcionan mientras el partido está en curso. El usuario debe tener un club participante; el servidor determina a qué equipo pertenece y valida que los jugadores y comportamientos usados sean de ese club.

### Encolar una sustitución

**`POST /api/partidos/{id_partido}/sustituciones`**

**Request:**

```json
{
  "id_jugador_sale": 2,
  "id_jugador_entra": 5
}
```

El jugador que sale debe estar en cancha y el que entra debe ser suplente. Se permite una sustitución por equipo en cada pausa; se aplica en la próxima pausa del partido.

**Respuesta `200 OK`:**

```json
{
  "id_partido": 42,
  "id_jugador_sale": 2,
  "id_jugador_entra": 5,
  "tick_aplicacion": 30,
  "mensaje": "Sustitución encolada para la pausa del tick 30."
}
```

### Cambiar el comportamiento de un jugador

**`PUT /api/partidos/{id_partido}/jugadores/{id_jugador}/comportamiento`**

Se debe indicar `id_comportamiento` o `nombre`. Si se envían ambos, se busca por ID.

**Request:**

```json
{
  "id_comportamiento": 3
}
```

También se puede usar:

```json
{
  "nombre": "Presionar"
}
```

**Respuesta `200 OK`:**

```json
{
  "id_partido": 42,
  "id_jugador": 1,
  "id_comportamiento": 3,
  "nombre": "Presionar",
  "mensaje": "Comportamiento actualizado para el próximo tick."
}
```

## Errores de las acciones REST

Según la acción, el backend puede responder:

- `400`: solicitud inválida, jugador fuera de cancha o que no corresponde al cambio.
- `401`: JWT ausente, inválido o vencido.
- `403`: el usuario no tiene club participante o no tiene autoridad sobre el partido/jugador.
- `404`: partido, runtime, jugador participante o comportamiento no encontrado.
- `409`: no quedan pausas o ya hay una sustitución pendiente para esa pausa.
- `422`: el cuerpo no cumple el esquema requerido.

Los errores de FastAPI suelen incluir un campo `detail`.

---

