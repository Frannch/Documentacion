

# Usuarios y autenticación

Base REST: `http://127.0.0.1:8000`

Los endpoints protegidos reciben el JWT en el header:

```http
Authorization: Bearer <token>
```

## Registro

### `POST /api/auth/registro`

Crea una cuenta. `username` admite entre 1 y 25 caracteres; `email` debe ser válido y la contraseña debe tener al menos 4 caracteres.

**Request:**

```json
{
  "username": "entrenador",
  "email": "entrenador@example.com",
  "password": "mi-clave"
}
```

**Respuesta `201 Created`:**

```json
{
  "id": 12,
  "username": "entrenador",
  "email": "entrenador@example.com",
  "mensaje": "Usuario registrado exitosamente. Revisa tu correo para verificar la cuenta"
}
```

Si la verificación de email está activa, el backend envía un enlace que vence en 15 minutos. Si está desactivada, la cuenta queda verificada al registrarse.

**Error `400 Bad Request`:** username o email ya registrados. La respuesta usa `detail`.

## Iniciar sesión

### `POST /api/auth/login`

**Request:**

```json
{
  "username": "entrenador",
  "password": "mi-clave"
}
```

**Respuesta `200 OK`:**

```json
{
  "token": "<jwt>",
  "user_id": 12,
  "mensaje": "autenticación exitosa",
  "tiene_club": 34
}
```

`token` es un JWT válido por 24 horas. `tiene_club` contiene el ID del club del usuario o `null` si todavía no tiene uno.

**Errores:**

- `400`: campos vacíos.
- `401`: usuario o contraseña incorrectos.
- `403`: cuenta con email sin verificar.

Los errores de login usan `error` en el JSON; otros endpoints pueden usar `detail`.

## Verificar email

### `GET /api/auth/verificar-email?token=<token>`

Se accede normalmente desde el enlace enviado por correo. El backend redirige al frontend configurado en `FRONTEND_URL`:

```text
/verificacion?estado=ok
```

El estado puede ser `ok`, `expirado` o `invalido`.

## Reenviar verificación

### `POST /api/auth/reenviar-verificacion`

**Request:**

```json
{
  "email": "entrenador@example.com"
}
```

**Respuesta `200 OK`:**

```json
{
  "mensaje": "Si el email esta registrado y sin verificar, te enviamos un nuevo enlace"
}
```

El mensaje es intencionalmente neutral. El backend solo envía otro enlace si la cuenta existe, no está verificada y pasó el intervalo de espera de reenvío.

## Recuperar contraseña

### `POST /api/auth/forgot-password`

Solicita un enlace de recuperación.

**Request:**

```json
{
  "email": "entrenador@example.com"
}
```

**Respuesta `200 OK`:**

```json
{
  "mensaje": "Si el correo está registrado, recibirás un enlace para restablecer tu contraseña"
}
```

El mensaje no revela si el correo está asociado a una cuenta. El enlace vence en 15 minutos.

### `POST /api/auth/reset-password`

Usa el token recibido por correo para establecer una contraseña nueva de al menos 4 caracteres.

**Request:**

```json
{
  "token": "<token-de-recuperacion>",
  "new_password": "nueva-clave"
}
```

**Respuesta `200 OK`:**

```json
{
  "mensaje": "Contraseña actualizada exitosamente."
}
```

Un token inválido o vencido devuelve `400`; si no se encuentra el usuario, devuelve `404`.

## Consultar perfil privado

### `GET /api/users/{id}`

Requiere JWT y solo permite consultar el perfil del usuario autenticado.

**Respuesta `200 OK`:**

```json
{
  "id": 12,
  "username": "entrenador",
  "email": "entrenador@example.com",
  "club_photo": "/static/uploads/escudo.jpg"
}
```

`club_photo` es `null` si el usuario aún no tiene club. Para mostrar la imagen, combina la ruta con el origen del backend, por ejemplo:

```text
http://127.0.0.1:8000/static/uploads/escudo.jpg
```

Consultar el perfil de otro usuario devuelve `403 Forbidden`.

## Actualizar perfil

### `PATCH /api/users/{id}`

Requiere JWT y solo permite modificar el perfil del usuario autenticado. Se puede enviar uno o más campos:

```json
{
  "username": "nuevo-nombre",
  "email": "nuevo@example.com",
  "password": "nueva-clave-segura"
}
```

Todos los campos son opcionales; la contraseña debe tener al menos 8 caracteres. Si no se envían cambios, devuelve `400`. Si el username o email ya está registrado, devuelve `409`.

**Importante:** los cambios no se aplican inmediatamente. El backend envía un email de confirmación y los aplica cuando se abre el enlace. La respuesta del `PATCH` contiene el perfil actual; no representa cambios ya confirmados.

## Confirmar cambios del perfil

### `GET /api/users/confirmar-cambios?token=<token>`

Se accede desde el enlace de confirmación enviado por email. El backend redirige al frontend:

```text
/perfil?actualizacion=ok
```

Si el token venció o no es válido, `actualizacion` indica el estado correspondiente.

## Notas del contrato

- Los errores de validación de FastAPI pueden responder con `422 Unprocessable Entity`.
- Los endpoints de verificación, recuperación y confirmación no requieren JWT; usan tokens específicos enviados por email.
- Las rutas públicas de imágenes se sirven desde `/static/`.

