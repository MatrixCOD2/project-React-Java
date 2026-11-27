# FE-05: Servicio de Autenticación, Interceptor JWT y Guards

## Objetivo
Conectar el frontend con la API de Java, gestionar el ciclo de vida del token JWT y proteger las rutas de navegación.

## Qué debe hacerse
- [ ] **Modelos TypeScript (`models/`):** Crear interfaces tipadas para las peticiones y respuestas de Login y Registro.
- [ ] **`AuthService`:**
  - Implementar métodos para enviar peticiones `POST` a los endpoints de login y registro del backend.
  - Guardar y recuperar el JWT en `localStorage`.
  - Exponer un estado reactivo o método para saber si el usuario está autenticado y una función `logout()` que limpie el almacenamiento y redirija al Login.
- [ ] **`AuthInterceptor`:** Interceptar todas las peticiones HTTP salientes hacia la API e inyectar automáticamente la cabecera `Authorization: Bearer <token>` si hay un token guardado.
- [ ] **`AuthGuard`:** Proteger las rutas `/login` y `/signup` para que, si el usuario ya inició sesión, sea redirigido automáticamente a `/home` (y dejar lista la base para futuros guards por rol).
