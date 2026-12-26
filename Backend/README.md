

# ⚽ Futbot — Backend

Documentación del backend de **Futbot**, una aplicación multijugador para administrar clubes de fútbol, configurar tácticas y participar en amistosos y ligas.

## Tecnologías

- **Python 3.12+**
- **FastAPI** y Pydantic
- **SQLAlchemy** con SQLite
- **JWT** para autenticación
- **WebSockets** para eventos en tiempo real
- **pytest** y pytest-cov para pruebas

## Funcionalidades

- Registro, inicio de sesión, verificación de correo y recuperación de contraseña.
- Gestión de clubes, jugadores y comportamientos tácticos.
- Solicitudes de partidos amistosos.
- Creación e inscripción en ligas públicas y privadas.
- Actualizaciones de partidos y ligas en tiempo real.
- Carga y publicación de imágenes de los escudos de clubes.

## Ejecutar localmente

### Requisitos

- Python 3.12 o superior
- Git

### Windows (PowerShell)

Desde la raíz del backend:

```powershell
.\setup.ps1
.\start.ps1
```

Los scripts preparan el entorno virtual, instalan las dependencias y crean `.env` desde `.env.example` si todavía no existe.

### Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp -n .env.example .env
python -m fastapi dev app/main.py
```

La API queda disponible en `http://127.0.0.1:8000`. La documentación interactiva de FastAPI está en `http://127.0.0.1:8000/docs`.

## Configuración

Las variables se configuran en `.env`. Las principales son:

| Variable | Uso |
| --- | --- |
| `MAIL_USERNAME` | Cuenta SMTP que envía correos. |
| `MAIL_PASSWORD` | Contraseña o contraseña de aplicación SMTP. |
| `MAIL_FROM` | Dirección del remitente. |
| `MAIL_SERVER` | Servidor SMTP. |
| `MAIL_PORT` | Puerto SMTP. |
| `MAIL_SUPPRESS_SEND` | Con `1`, evita el envío de correos reales. |
| `VERIFICACION_EMAIL_ACTIVA` | Con `1`, requiere verificar el correo para iniciar sesión. |
| `BACKEND_URL` | URL base del backend para enlaces enviados por correo. |
| `FRONTEND_URL` | URL del frontend para redirecciones y enlaces. |

El archivo `.env.example` contiene valores de desarrollo. Antes de habilitar el envío real de correos, configura las credenciales SMTP correspondientes.

## Base de datos e imágenes

En desarrollo se utiliza SQLite y la base se guarda en `usuarios.db`. Al iniciar, la aplicación crea las tablas que falten; no elimina las tablas existentes.

Los escudos se sirven desde `/static/uploads/`. La API devuelve rutas relativas a esa ubicación; el frontend debe combinarlas con el origen del backend para cargar la imagen. Por ejemplo:

```text
http://127.0.0.1:8000/static/uploads/escudo.jpg
```

## Autenticación

Los endpoints REST protegidos reciben el JWT como token Bearer:

```http
Authorization: Bearer <token>
```

Los WebSockets reciben el token mediante el parámetro de consulta `token`. El contrato de cada flujo especifica su autenticación y formato de mensajes.

## WebSockets de partidos

El canal `/websocket/partidos/{id_partido}` entrega el contexto inicial del partido y luego sus actualizaciones en vivo. El mensaje `PARTIDO_INICIAL` incluye los clubes, sus escudos y el campo `puede_dirigir`, que indica si el usuario autenticado es dueño de uno de los clubes que juega.

`puede_dirigir` sirve para decidir qué controles mostrar en el frontend; no reemplaza la autorización del backend para las acciones del DT.

## Contratos de API

- [Perfil de usuario](./api/usuarios.md): consulta del perfil y campo `club_photo`.
- [Partidos en vivo](./api/partidos.md): conexión WebSocket, mensaje inicial y permisos de dirección.

La documentación interactiva completa de endpoints REST también está disponible en `/docs` con el backend en ejecución.

## Ejecutar las pruebas

Con el entorno virtual activado:

```bash
python -m pytest --cov=app
```