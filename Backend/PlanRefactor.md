

## Diagnóstico actual

### Acoplamientos críticos
- **`app/websoket/partido.py` (888 líneas) concentra demasiadas responsabilidades:** DTOs en memoria (`PartidoAmistoso`, `Sustitucion`), adaptador ORM (`AdaptadorConvocado`), creación de partidos de amistoso y liga, formaciones, sustituciones, simulación de penales 1v1, loop tick a tick, persistencia directa en SQLAlchemy (`_persistir_partido`), estado global en memoria (`_partidos_en_memoria`, `_partidos_en_ejecucion`, `_tareas_actualizacion_liga`), broadcasting WS y recálculo diferido de tabla/fixture de liga.
- **Dependencia circular real en tiempo real:** [partido.py] usa imports diferidos hacia [espectadores.py] (`registrar_partido_activo`, `quitar_partido_activo`, `publicar_estado`), mientras que `espectadores.py` importa `crear_mensaje_partido` de `partido.py`.
- **Inversión de capas en el ejecutor de ligas:** [ejecutor_liga.py] importa `crear_partido_liga` y `lanzar_partido_amistoso` desde `app.websoket.partido` y difiere el import de `emitir_liga_no_disponible` desde `app.websoket.ws_ligas`.
- **Acoplamiento entre routers:** [liga.py] importa `hash_password` desde `app.routers.user`.
- **Lógica de negocio mezclada en routers y CRUD:**
  - Validación de convocatorias de 6 jugadores duplicada/triplicada entre [amistosos.py], [lista_amistosos.py] y [crud/liga.py].
  - [crud/liga.py] mezcla queries SQL, `HTTPException`, serialización Pydantic, round-robin puro y cálculo de posiciones.
  - [comportamiento.py] ejecuta la simulación de preview dentro del endpoint.
  - [club.py] valida y escribe archivos de imagen en disco dentro del endpoint.
  - [verification.py] y [recuperacion.py] mezclan SMTP, cooldown, generación de JWT y `db.commit()`.
- **`motor/` es la parte mejor aislada**, aunque [vista.py] importa la función privada `_esta_a_distancia_de_pateo` desde [step.py].

### Duplicaciones, config dispersa y detalle de carpetas
- `get_user_jwt` está duplicado idéntico en [auth/jwt.py] y [api/deps.py].
- `PasswordHash((BcryptHasher(),))` se instancia en 4 archivos (`auth/jwt.py`, `routers/user.py`, `routers/perfil.py` y sin usar en `routers/liga.py`).
- `RolConvocadoEnum` está duplicado entre [models.py] y [schemas.py].
- Configuración hardcodeada/dispersa (`SECRET_KEY` en `auth/jwt.py`, `sqlite:///./usuarios.db` en `database.py`, `allow_origins` en `main.py`, `os.getenv` en `email/config.py`), aunque `pydantic-settings` ya está instalado en [requirements.txt].
- `app/websoket/` tiene error tipográfico, mezcla emisores con routers (`ligas.py` define un `APIRouter` vacío) y tiene código muerto.

### Bugs concretos detectados al analizar
Conviene corregirlos en una fase inicial o al mover cada archivo:
1. [auth/jwt.py]: `timedelta(VERIFICATION_TOKEN_EXPIRE_MINUTES)` pasa `15` como **días**, no como `minutes=15`.
2. [routers/club.py]: filtra por `models.Club.nombre` cuando la columna real es `name`.
3. [routers/liga.py]: `cantidad_actual < 3` contradice el mensaje `"más de 3 integrantes"` y `Field(gt=3)` en `LigaBase`.
4. [schemas.py] y [L140]: `comportamientoresponse` está definido dos veces; el segundo pisa al primero.
5. [main.py]: `app.include_router(ligas_ws_router)` está registrado dos veces.
6. [ws_manager.py]: `CanalLigas` no se usa y llama a `websocket.connect()` / `self.desconectar(ws)` con firmas rotas.
7. [user.py] vs [perfil.py]: validación de contraseña inconsistente (`min_length=4` en registro/reset vs `8` en perfil).
8. `tests/user_test.py` no cumple el patrón `test_*.py` de pytest.

---

## Distribución de carpetas

La mejor relación claridad/complejidad para este backend (FastAPI + SQLAlchemy + motor puro) es una **arquitectura por capas dentro de `app/` con un módulo `runtime/` separado de `realtime/`**, manteniendo `motor/` en la raíz sin dependencias de FastAPI ni BD.

```text
Backend-main/
├── app/
│   ├── __init__.py
│   ├── main.py                      # Factory create_app(), CORS, static, registro de routers
│   │
│   ├── core/                        # Infraestructura y configuración transversal
│   │   ├── __init__.py
│   │   ├── config.py                # [NUEVO] Settings (pydantic-settings): DB, JWT, CORS, mail, URLs
│   │   ├── database.py              # Engine, SessionLocal, Base, get_db (usa settings.DATABASE_URL)
│   │   ├── security.py              # [NUEVO] hash_password, verify_password, tokens JWT (sin FastAPI Depends)
│   │   ├── exceptions.py            # [NUEVO] Excepciones de dominio (NotFound, Conflict, Forbidden, etc.) + handlers HTTP
│   │   ├── storage.py               # [NUEVO] Validación/guardado de escudos y url_imagen_publica (absorbe media.py)
│   │   └── time.py                  # [NUEVO] Helper único utc_now_naive() (evita mezcla aware/naive)
│   │
│   ├── models/                      # Modelos SQLAlchemy divididos por dominio
│   │   ├── __init__.py              # Re-exporta todos los modelos para Base.metadata y compatibilidad
│   │   ├── enums.py                 # [NUEVO] Enumeraciones compartidas (RolConvocado, EstadoSolicitud, etc.)
│   │   ├── user.py                  # User
│   │   ├── club.py                  # Club, Jugador, Comportamiento
│   │   ├── amistoso.py              # SolicitudAmistoso, ConvocatoriaDelAmistoso, ConvocadoAmistoso
│   │   ├── liga.py                  # Ligas, Convocatoria, Detalle_Convocatoria
│   │   └── partido.py               # Partido
│   │
│   ├── schemas/                     # Contratos Pydantic (sin duplicados ni lógica)
│   │   ├── __init__.py
│   │   ├── common.py                # MensajeResponse, ErrorResponse
│   │   ├── auth.py                  # Registro, login, verificación, recuperación
│   │   ├── user.py                  # UserPrivateResponse, UserUpdateRequest
│   │   ├── club.py                  # Club*, ClubSolicitudBase
│   │   ├── jugador.py               # Player*
│   │   ├── comportamiento.py        # Comportamiento* (corrige doble definición), Preview*
│   │   ├── convocatoria.py          # [NUEVO] ConvocadoItem / DetalleConvocatoria* unificados
│   │   ├── amistoso.py              # SolicitarAmistoso*, AmistososPendientes*
│   │   ├── liga.py                  # Liga*, Fixture, Posiciones, Lobby_Liga
│   │   └── partido.py               # PartidoAmistosoResponse, Sustitucion*, CambiarComportamiento*
│   │
│   ├── repositories/                # Solo consultas SQLAlchemy (sin HTTPException ni commits sueltos)
│   │   ├── __init__.py
│   │   ├── user_repo.py             # [NUEVO]
│   │   ├── club_repo.py             # Evolución de crud/club.py
│   │   ├── jugador_repo.py          # [NUEVO]
│   │   ├── comportamiento_repo.py   # Queries + DEFAULT_COMPORTAMIENTOS (o mover defaults a services/)
│   │   ├── amistoso_repo.py         # Evolución de crud/amistosos.py
│   │   ├── liga_repo.py             # Queries de ligas, convocatorias, cupos y partidos de liga
│   │   └── partido_repo.py          # [NUEVO] Carga y persistencia de Partido y resultados
│   │
│   ├── services/                    # Reglas de negocio puras (lanzan excepciones de core/exceptions.py)
│   │   ├── __init__.py
│   │   ├── auth_service.py          # [NUEVO] Registro, login, verificación, reset/forgot + cooldown
│   │   ├── user_service.py          # [NUEVO] Perfil privado y confirmación de cambios
│   │   ├── club_service.py          # [NUEVO] Crear club (+ storage + comportamientos default), listar, detalle
│   │   ├── jugador_service.py       # [NUEVO] Crear (validación 300 stats), listar
│   │   ├── comportamiento_service.py# [NUEVO] CRUD, reglas de bloqueo, preview usando motor.ciclo
│   │   ├── convocatoria_service.py  # [NUEVO] Validación única de 3 titulares / 3 suplentes / pertenencia
│   │   ├── amistoso_service.py      # [NUEVO] Solicitar, listar pendientes, aceptar, rechazar
│   │   ├── liga_service.py          # [NUEVO] Crear, unirse, abandonar, cancelar, iniciar, lobby, alineación
│   │   ├── fixture_service.py       # [NUEVO] Round-robin puro y cálculo de tabla de posiciones
│   │   └── partido_service.py       # [NUEVO] Sustituciones y cambio de comportamiento en vivo
│   │
│   ├── runtime/                     # [NUEVO] Ejecución en memoria y tareas async (fuera de WebSockets)
│   │   ├── __init__.py
│   │   ├── models.py                # PartidoEnMemoria (ex PartidoAmistoso), Sustitucion
│   │   ├── registry.py              # Registro único de partidos activos, tareas y locks
│   │   ├── formations.py            # Cálculo de posiciones según formación (1/2/3)
│   │   ├── factory.py               # crear_partido_amistoso / crear_partido_liga (con mapper limpio)
│   │   ├── persistence.py           # Persistir goles, ganador y puntos al finalizar (usa partido_repo)
│   │   ├── penalties.py             # Definición 1v1 al mejor de 5
│   │   ├── match_runner.py          # Loop tick a tick, pausas, sustituciones y fin de partido
│   │   ├── league_scheduler.py      # Evolución de ejecutor_liga.py (jornadas y descansos 1/4/6)
│   │   └── league_updater.py        # Debounce de recálculo de tabla/fixture tras fin de partido
│   │
│   ├── notifications/               # Envío externo (SMTP) sin acoplarse a BD ni FastAPI
│   │   ├── __init__.py
│   │   ├── mailer.py                # [NUEVO] FastMail configurado desde core.config
│   │   └── templates.py             # [NUEVO] Asunto y cuerpo HTML (verificación, recuperación, cambios)
│   │
│   ├── realtime/                    # Reemplaza app/websoket/ (solo transporte WS y publicación)
│   │   ├── __init__.py
│   │   ├── manager.py               # ConnectionManager (personal, partidos activos, ligas, espectadores)
│   │   ├── serializers.py           # [NUEVO] Armar payloads JSON (PARTIDO_*, liga_a_dict, snapshot_liga)
│   │   ├── event_bus.py             # [NUEVO] Protocol/cola liviana para desacoplar runtime de WS
│   │   ├── publishers/
│   │   │   ├── __init__.py
│   │   │   ├── partidos_publisher.py# Publicar ticks/estado a jugadores, espectadores y partidos activos
│   │   │   └── ligas_publisher.py   # Fusión de emisores de websoket/ligas.py y ws_ligas.py
│   │   └── routes/
│   │       ├── __init__.py
│   │       ├── amistosos_ws.py      # /ws/{user_id} y /ws/mis-partidos-activos
│   │       ├── ligas_ws.py          # /ws/ligas y /ws/ligas/{id_liga}
│   │       └── espectadores_ws.py   # /websocket/partidos-en-vivo y /websocket/partidos/{id_partido}
│   │
│   └── api/                         # Capa HTTP fina (solo parseo, auth Depends y retorno)
│       ├── __init__.py
│       ├── deps.py                  # ÚNICO get_user_jwt, get_current_club, re-export get_db
│       ├── router.py                # [NUEVO] Agrega todos los routers REST y WS en un solo punto
│       └── routers/
│           ├── __init__.py
│           ├── auth.py              # Ex routers/user.py (/api/auth)
│           ├── users.py             # Ex routers/perfil.py (/api/users)
│           ├── clubes.py            # Ex routers/club.py (/api/clubes)
│           ├── jugadores.py         # (/api/jugadores)
│           ├── comportamientos.py   # (/api/comportamientos)
│           ├── amistosos.py         # Fusión de amistosos.py + lista_amistosos.py
│           ├── ligas.py             # (/api/ligas)
│           └── partidos.py          # (/api/partidos)
│
├── motor/                           # Motor puro (0 imports de FastAPI/SQLAlchemy)
│   ├── __init__.py                  # [NUEVO] Exporta avanzar_tick, simular_partido, validar_script
│   ├── constantes.py
│   ├── estado.py
│   ├── reglas.py                    # [NUEVO] Helpers públicos compartidos (esta_a_distancia_de_pateo, radio, cooldown)
│   ├── step.py                      # Física, colisiones y gol (sin helpers privados consumidos desde afuera)
│   ├── vista.py                     # Usa motor.reglas en lugar de importar privado de step.py
│   ├── primitivas.py
│   ├── sensores.py
│   ├── compuestas.py
│   ├── seguridad.py
│   ├── namespace.py
│   ├── ejecutor.py
│   └── ciclo.py
│
├── docs/
├── static/uploads/                  # Configurable vía settings.UPLOAD_DIR
├── tests/
│   ├── conftest.py                  # Fixtures compartidas (TestClient, DB en memoria, factories)
│   ├── unit/
│   │   ├── motor/                   # test_motor_*.py
│   │   └── services/                # fixture round-robin, tabla, validaciones de convocatoria
│   ├── integration/
│   │   ├── api/                     # Tests REST agrupados por dominio (incluye renombrar user_test.py -> test_user.py)
│   │   └── ws/                      # Tests de WebSockets, espectadores y runtime
│   └── e2e/                         # Opcional: flujo completo de liga/penales
├── .env.example
├── requirements.txt
├── setup.ps1
└── start.ps1
```

---

## Flujo de dependencias objetivo

```mermaid
flowchart TD
    API["app/api/ (REST)"] --> Services["app/services/"]
    RT_Routes["app/realtime/routes/ (WS)"] --> Services
    RT_Routes --> Pub["app/realtime/publishers/"]
    Services --> Repos["app/repositories/"]
    Services --> Runtime["app/runtime/"]
    Services --> Notif["app/notifications/"]
    Services --> Core["app/core/"]
    Runtime --> Repos
    Runtime --> Motor["motor/ (puro)"]
    Runtime --> Bus["app/realtime/event_bus.py"]
    Pub --> Bus
    Pub --> Manager["app/realtime/manager.py"]
    Repos --> Models["app/models/"]
    Models --> Core
```

- `motor/` no importa nada de `app/`.
- `app/runtime/` no importa rutas WS ni `ConnectionManager`: emite eventos a través de `event_bus` (o un callback/puerto inyectado).
- `app/repositories/` no conoce `HTTPException` ni `BackgroundTasks`.
- `app/api/routers/` nunca se importan entre sí.

---

## 4. Plan de refactorización incremental (sin romper tests)

Como los ~40 archivos en `tests/` importan hoy directamente rutas internas (`app.websoket.partido`, `app.crud.liga`, `app.auth.jwt`, etc.), conviene hacerlo por fases pequeñas manteniendo `pytest` en verde en cada paso:

| Fase | Objetivo | Cambios principales | Riesgo |
| :--- | :--- | :--- | :--- |
| **1. Base y correcciones** | Eliminar duplicación crítica y bugs inmediatos | Crear `app/core/{config,security,time,exceptions,storage}.py`. Unificar `get_user_jwt` en `app/api/deps.py` y `hash_password` en `core/security.py`. Corregir los bugs listados (`timedelta(minutes=...)`, `Club.nombre -> Club.name`, router duplicado en `main.py`, doble `comportamientoresponse`, `cantidad_actual < 4`, `CanalLigas`). Dejar re-exports finos en `app/auth/jwt.py` mientras migran imports. | Bajo |
| **2. Contratos y datos** | Partir monolitos `models.py` y `schemas.py` | Crear `app/models/` y `app/schemas/` por dominio, unificando enums en `models/enums.py` y `schemas/convocatoria.py`. Mantener `__init__.py` con todos los símbolos exportados para compatibilidad con tests existentes. | Bajo |
| **3. Motor limpio** | Quitar acoplamiento interno de `motor/` | Agregar `motor/__init__.py` y `motor/reglas.py` moviendo `esta_a_distancia_de_pateo`, `radio_pateo_jugador` y `cooldown_pateo_ticks`. Actualizar `step.py` y `vista.py`. | Bajo |
| **4. Extraer `runtime/`** | Desarmar el God Module `partido.py` | Mover `PartidoAmistoso`, formaciones, fábricas, penales, runner, persistencia y `ejecutor_liga.py` a `app/runtime/`. Reemplazar los imports diferidos con `espectadores.py` y `ws_ligas.py` por un `event_bus` / callbacks. Dejar un shim temporal en `app/websoket/partido.py` si algún test aún no migró. | Medio |
| **5. `realtime/`** | Ordenar y renombrar `websoket/` | Mover `ws_manager`, `espectadores`, `ligas`, `ws_ligas`, `amistosos` y `partidos_activos` a `app/realtime/`. Separar `serializers/`, `publishers/` y `routes/`. Unificar `ligas_publisher.py`. | Medio |
| **6. `repositories/` + `services/`** | Sacar reglas de negocio de routers y CRUD | Crear `convocatoria_service.py` (elimina la triple duplicación entre amistosos y ligas), `fixture_service.py`, `amistoso_service.py`, `liga_service.py`, `comportamiento_service.py`, `club_service.py`, `auth_service.py`, `user_service.py`. Mover envío SMTP a `app/notifications/`. | Medio |
| **7. `api/routers/` finos y limpieza** | Adelgazar endpoints y eliminar shims | Fusionar `amistosos.py` + `lista_amistosos.py`, usar `app/api/router.py` en `main.py`, actualizar imports en `tests/`, reorganizar `tests/` en `unit/` e `integration/`, renombrar `user_test.py` -> `test_user.py`, y borrar carpetas/shims legacy (`websoket/`, `crud/`, `auth/`, `email/`, `media.py`). | Bajo |