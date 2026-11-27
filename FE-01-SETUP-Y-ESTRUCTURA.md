# FE-01: Configuración Inicial y Estructura de Carpetas (Angular)

## Objetivo
Crear la base del proyecto frontend en Angular con TypeScript siguiendo una arquitectura limpia, modular y escalable.

## Qué debe hacerse
- [ ] **Crear proyecto Angular:** Inicializar la aplicación utilizando TypeScript y enrutamiento (`Routing`) habilitado.
- [ ] **Configurar entorno (`environments`):** Definir la variable `apiUrl` apuntando al servidor local del backend (ej. `http://localhost:8080/api`) para no hardcodear URLs en los servicios.
- [ ] **Estructura de carpetas:** Organizar `src/app/` en directorios claros:
  - `pages/` (vistas principales: Home, Login, Sign Up).
  - `components/` (componentes compartidos como Navbar).
  - `services/` (comunicación HTTP y lógica de sesión).
  - `interceptors/` (inyección automática del token JWT).
  - `guards/` (protección de rutas).
  - `models/` (interfaces TypeScript para peticiones y respuestas).
- [ ] **Actualizar repositorio:** Renombrar el repositorio en GitHub para que refleje el stack real (`project-Angular-Java`).
