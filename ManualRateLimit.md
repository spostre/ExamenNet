# Solución de Rate Limiting por Rol y Ruta

## Los valores predeterminados

Estos valores se encuentran en el archivo "appsettings.json", aqui es donde se pueden configurar todos los limites por minutos para adaptarlos a las necesidades de cada rol. Naturalmente y por defecto el administrador tiene un limite mayor que el recepcionista, asi que para probar los limites en vez de hacer 20 solicitudes con el admin yo recomendaria modificar los valores predeterminados dentro del json a un numero menor de solicitudes limite, para poder recibir el mensaje de respuesta.

## Cómo usarlo

1. Obtener token JWT con los usuarios semilla:
   - Admin:
     
     {
       "correo": "admin@taller.com",
       "password": "admin123"
     }
   - Recepcionista:
     
     {
       "correo": "recepcionista@taller.com",
       "password": "recepcionista123",
       "rol": "Recepcionista"
     }

2. Usar `POST /api/usuarios/login` para recibir el token.

3. Enviar peticiones a la API con el header `Authorization: Bearer {token}`.

## Cómo probarlo

### Pruebas de lectura

- Endpoint: `GET /api/ordenesservicio` (Este endpoint es solo de ejemplo, en realidad se puede usar el get con cualquier otro como por ejemplo con usuarios)
- Límite común: `60` solicitudes por minuto. 
- Independiente del rol.
- Se puede usar tanto token `Admin` como `Recepcionista`.

### Pruebas de escritura
- Endpoints:
  - `POST /api/repuestos`
  - `PUT /api/repuestos/{id}`
  - `DELETE /api/repuestos/{id}`
  - `POST /api/ordenesservicio`
  - `PUT /api/ordenesservicio/{id}`
  - `DELETE /api/ordenesservicio/{id}`

- Límites:
  - `Admin`: `20` solicitudes/minuto.
  - `Recepcionista`: `5` solicitudes/minuto.

### Prueba de fallback IP
- 

### Prueba de respuesta `429`
- Cuando se supera el límite, la API responde con:
  - Status: `429 Too Many Requests`
  - Body JSON:
    ```json
    {
      "message": "Demasiadas solicitudes. Intente nuevamente más tarde.",
      "timestamp": "2026-06-11T...Z"
    }
    ```

## Notas técnicas

- La validación JWT se mantiene en `Program.cs` con `AddJwtBearer(...)`.
- El rate limiter se activa con `app.UseRateLimiter();` y se coloca antes de `app.UseAuthorization();`.
- La implementación usa `SlidingWindowRateLimiterOptions` para controlar solicitudes por minuto.
- Las rutas que no son lectura ni escritura relevante no reciben limitador adicional.

