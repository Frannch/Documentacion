# Flujo de datos del frontend

Este documento describe cómo el frontend de Futbot recibe, transforma, conserva y presenta datos del backend. Refleja la implementación actual; la arquitectura todavía está en refactorización y algunos módulos siguen usando llamadas directas a `fetch`.

## Arquitectura relevante

El código de la aplicación vive en `Frontend/src/`:

| Ubicación | Responsabilidad |
| --- | --- |
| `app/` | Arranque de React, selección de vistas y estado global de navegación. |
| `features/` | Pantallas agrupadas por dominio: `auth`, `club`, `ligas`, `amistosos` y `partidos`. |
| `components/ui/` | Elementos visuales genéricos y reutilizables. |
| `components/layout/` | Componentes de interfaz compartidos que conocen el dominio de Futbot. |
| `core/api/` | Transporte HTTP y creación de conexiones WebSocket compartidos. |
| `core/context/` | Estado compartido de sesión y de WebSocket. |
| `core/utils/` | Adaptadores y transformaciones comunes de datos. |
| `services/` | Servicios de dominio todavía centralizados; se está migrando gradualmente su contenido a `features/`. |
| `hooks/` | Hooks reutilizables que todavía no se han movido a una feature. |
| `types/` | Contratos documentados en JSDoc para ciertos mensajes del backend. |

El flujo general de datos es:

```text
acción del usuario o evento en tiempo real
        ↓
componente/página o hook
        ↓
servicio de dominio o cliente API
        ↓
HTTP (fetch) o WebSocket
        ↓
validación/adaptación del payload recibido
        ↓
estado de React/contexto
        ↓
componentes que presentan los datos
```

## Comunicación HTTP

### Cliente HTTP común

`Frontend/src/core/api/httpClient.js` concentra `GET`, `POST`, `PUT` y `DELETE`. Las funciones de `services/ligas.js` lo utilizan.

El cliente:

- Usa `VITE_API_URL` como origen y, si no está definida, `http://127.0.0.1:8000`.
- Lee el JWT de `localStorage` y lo envía como `Authorization: Bearer <token>`.
- Convierte cuerpos normales a JSON y agrega `Content-Type: application/json`.
- No establece manualmente el `Content-Type` para `FormData`; el navegador debe generar el `boundary` multipart.
- Intenta interpretar la respuesta como JSON.
- Lanza `ErrorHttp`, que contiene `status` y un mensaje. Para errores del backend prioriza `error`, luego `detail`; si no hay mensaje, usa uno genérico. Los errores de red usan estado `0`.

Ejemplo conceptual:

```js
const lobby = await httpGet(`/api/ligas/${idLiga}/lobby`);
```

La página o componente que invoca el servicio espera el resultado y lo guarda en estado React. Ante un error, normalmente muestra `error.message` junto con su estado de carga.

### Llamadas directas

No todas las operaciones usan todavía `httpClient.js`. Hay servicios y páginas que llaman `fetch` directamente, leen el token o construyen los encabezados por su cuenta. Entre los ejemplos actuales están autenticación, creación del club, clubes/jugadores, comportamientos y partidos.

Estas llamadas suelen:

1. Leer el token de `localStorage`.
2. Ejecutar `fetch`.
3. Intentar parsear JSON.
4. Comprobar `response.ok` o un status específico.
5. Adaptar la respuesta o lanzar un `Error` para que la interfaz muestre el mensaje.

El manejo de errores y la configuración de origen no están completamente unificados. Antes de crear un nuevo patrón, revisar si la operación ya usa el cliente común; las llamadas antiguas pueden diferir en el texto del error y los campos que aceptan.

### Endpoints HTTP usados por los flujos principales

| Dominio | Endpoints observados | Uso |
| --- | --- | --- |
| Autenticación | `POST /api/auth/login`, `POST /api/auth/registro`, `/api/auth/reenviar-verificacion` | Inicio de sesión, registro y reenvío del correo de verificación. |
| Clubes | `/api/clubes`, `/api/clubes/{id}` | Listar clubes, consultar un club y fundar un club. |
| Plantel | `/api/jugadores`, `/api/comportamientos` | Cargar jugadores y comportamientos para pantallas, alineaciones y convocatorias. |
| Amistosos | `/api/clubes/{id}/amistosos/solicitar`, `/api/amistosos/solicitudes/`, `/api/amistosos/solicitudes/{id}/aceptar`, `/api/amistosos/solicitudes/{id}/rechazar` | Crear y consultar solicitudes, aceptar o rechazar una invitación. |
| Ligas | `/api/ligas`, `/api/ligas/{id}/unirse`, `/iniciar`, `/lobby`, `/alineacion` | Explorar ligas, inscribirse, consultar el lobby y gestionar la alineación. |
| Partidos | `/api/partidos/{id}/sustituciones`, `/api/partidos/{id}/jugadores/{jugador}/comportamiento` | Solicitar cambios durante un partido dirigido. |
| Perfil | `/api/users/{id}` | Consultar o actualizar datos del perfil. |

Los métodos y cuerpos exactos están definidos en cada servicio; la tabla resume rutas usadas, no reemplaza el contrato del backend.

## Autenticación y datos persistidos

`AuthProvider` en `core/context/authContext.js` inicializa la sesión desde `localStorage` y expone `token`, `userId`, `clubId`, `autenticado` y las operaciones para iniciar/cerrar sesión o actualizar el club. Los componentes consumen el contexto mediante `useAuth()`.

El flujo de inicio de sesión es:

1. `LoginPage` envía `username` y `password` a `/api/auth/login`.
2. Comprueba que la respuesta contenga `token` y `user_id`.
3. Llama a `iniciarSesion`, que persiste `token`, `userId` y, si existe, `clubId`.
4. Conecta el WebSocket del usuario y navega a crear club o a Mi Club según `tiene_club`.

El cierre de sesión limpia esos tres valores y desconecta el socket. La pantalla actual se guarda por separado como `pantallaActual`.

Persistencia adicional usada por algunos flujos:

| Clave | Uso |
| --- | --- |
| `token`, `userId`, `clubId` | Sesión; gestionada por `AuthProvider`, aunque algunos servicios todavía leen `localStorage` directamente. |
| `pantallaActual` | Restaurar la vista después de recargar la aplicación. |
| `ligasClub-{clubId}` | Datos locales de ligas asociadas al club mediante `services/ligasClub.js`. |
| `partidoEspectadoId` | Recordar temporalmente el partido elegido para espectar. |

No guardar en `localStorage` copias de datos sensibles o efímeros del partido si pueden mantenerse en estado React/WebSocket.

## Adaptación de respuestas de la API

El frontend adapta algunos nombres de campos y estructuras del backend a los usados por sus componentes. Esas adaptaciones se encuentran principalmente en servicios y utilidades, no en los componentes visuales.

Ejemplos actuales:

- `obtenerClubes` acepta `id_club` o `id`, y `nombre` o `name`; devuelve objetos con `id_club` y `nombre`.
- `obtenerClubPorId` acepta distintas variantes del nombre y normaliza el resultado a `id_club` y `nombre`.
- `obtenerJugadores` traduce `id`, `name`, `speed`, `strength`, `power`, `agility` y `control` a la estructura usada por el selector: `id_jugador`, `nombre`, `club_id` y `skills`.
- `obtenerComportamientos` acepta `id_comportamiento` o `id`, y `nombre` o `name`.
- `obtenerDatosDireccionLiga` consulta alineación, jugadores y comportamientos en paralelo; combina cada jugador convocado con el registro correspondiente para completar sus datos.
- `adaptarFixture` acepta un fixture plano y lo agrupa por fecha, traduce los estados de partido y determina qué fecha está actual o próxima. Si el fixture ya está agrupado con `numero_fecha`, lo devuelve sin transformación.
- `normalizarOrdenPartido` y `combinarPartido` preparan los objetos recibidos por WebSocket para que clubes, marcador, jugadores y posiciones mantengan un orden coherente al presentar el partido.

Cuando se agregue un campo del backend, revisar qué forma consume el componente y adaptar el dato en el servicio/utilidad que corresponde. No asumir que la respuesta ya coincide con los nombres de la UI.

## WebSockets y datos en tiempo real

### Cliente de transporte

`core/api/socketClient.js` construye URLs y crea el objeto `WebSocket`. Usa `VITE_WS_URL` si está definida; en caso contrario deriva la dirección desde `VITE_API_URL`, convirtiendo `http` a `ws` y `https` a `wss`.

`crearSocket(ruta, parametros)` se ocupa del transporte y de codificar la query. El consumidor asigna `onopen`, `onmessage`, `onerror` y `onclose`; la lógica de eventos y reconexión pertenece al proveedor/servicio/hook del dominio.

### Socket de usuario y amistosos

`services/websocket.jsx` implementa `WebSocketProvider`. El socket `/ws/{userId}?token=...`:

- Recupera invitaciones pendientes al conectarse.
- Recibe nuevas solicitudes amistosas y eventos de aceptación/rechazo.
- Mantiene el estado de partido amistoso, convocatoria, pausa, finalización y penales.
- Expone esos datos y acciones mediante `SocketContext` y `useWebSocket()`.
- Reintenta la conexión después de una desconexión mientras conserva credenciales.

Al aceptar una invitación, el proveedor carga jugadores/comportamientos para completar la convocatoria; luego actualiza el contexto con los datos del partido. `AmistososPage` consume esos valores y presenta la invitación/temporizador.

### Ligas

`hooks/useWebSocketLigas.js` abre `/ws/ligas` para el listado o `/ws/ligas/{id}` para una liga. Lee el token de sesión y procesa mensajes JSON como:

- `listado` y `snapshot_liga`: reemplazan los datos de ligas recibidos.
- `evento_liga_creada`: agrega o reemplaza una liga.
- `evento_liga_actualizada`: actualiza cupos, estado, clubes o fechas.
- `evento_partido_liga`: actualiza marcador y finalización de un partido asociado.
- `evento_liga_no_disponible`: quita una liga del listado.

El hook normaliza aliases como `id_liga`/`id`, `estado_liga`/`estado`/`status`, y devuelve `ligas`, `estado`, `error` y `listadoRecibido`. La reconexión y limpieza del socket se manejan en el hook.

### Partidos en vivo

`services/partidosEnVivo.js` abre primero `/websocket/partidos-en-vivo?token=...` para recibir el listado y eventos de disponibilidad. Después abre una conexión independiente por partido en `/websocket/partidos/{id}?token=...`.

Los estados se combinan con el estado previo en memoria y se notifican a `PartidosEnVivoPage` mediante callbacks. La página guarda la lista en estado React y, si el usuario puede dirigir, carga alineación/jugadores/comportamientos para los controles. El servicio cierra todos sus sockets al desmontarse.

Para los mensajes de partido hay typedefs JSDoc en `src/types/partido.js`; los mensajes incluyen estados de partido, errores y finalización. Confirmar el protocolo con el backend antes de cambiar nombres de eventos o campos.

## Estado de interfaz y ciclo de vida

- Los formularios, indicadores de carga y errores de pantalla pertenecen al estado local de cada página/componente.
- Los datos compartidos entre vistas, como invitaciones o partido amistoso, se distribuyen por `SocketContext`.
- Los datos de autenticación se distribuyen por `AuthContext`.
- Los listados y estados en vivo se mantienen en estado React del hook/página que los consume.
- Para cargas asíncronas que ya no son relevantes, las páginas usan banderas de cancelación, referencias de cargas en curso o limpiezas de efectos según el flujo.
- No usar un socket directamente desde componentes visuales genéricos. Inyectar datos y callbacks desde la capa de feature o desde el contexto.

## Configuración y puntos de atención

Variables reconocidas por el código:

| Variable | Efecto |
| --- | --- |
| `VITE_API_URL` | Origen HTTP del cliente común y de algunos servicios/páginas. Valor por defecto: `http://127.0.0.1:8000`. |
| `VITE_WS_URL` | Origen WebSocket explícito; si falta, se deriva de `VITE_API_URL`. |
| `VITE_MOCK_PERFIL` | Afecta el servicio de perfil. Actualmente `PERFIL_MOCK_ACTIVO` se establece cuando su valor es exactamente `'false'`; revisar esta convención antes de cambiarla. |

La configuración no está totalmente centralizada: algunas llamadas directas todavía fijan `http://127.0.0.1:8000`, y `socketClient` usa `http://localhost:8000` como valor base cuando no hay `VITE_API_URL`. Para desplegar en otro origen, confirmar que HTTP y WebSocket apunten al backend correcto y contemplar esta mezcla.

No hay en el frontend un esquema único generado automáticamente del backend. La fuente de verdad para rutas, campos, estados y códigos es el backend; las pruebas de Vitest documentan comportamientos esperados de los adaptadores y servicios del frontend.

## Pruebas relacionadas

Las pruebas usan Vitest y están agrupadas en `Frontend/src/test/`. Ejecutarlas desde `Frontend/`:

```powershell
npm test -- src/test/services/ligas.test.js
npm test -- src/test/services/websocket.test.jsx
npm test -- src/test/pages/PartidosEnVivo.test.jsx
npm test -- src/test/core/utils/fixture.test.js
```

Para validar la compilación:

```powershell
npm run build
```
