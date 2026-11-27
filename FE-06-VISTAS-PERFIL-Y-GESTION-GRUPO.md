# FE-06: Vistas por Rol, Edición de Perfil y Gestión de Grupo

## Objetivo
Adaptar la interfaz en Angular según el rol global y de grupo del usuario autenticado, respetando los lineamientos de `ESTILOS.md`.

## Referencia Obligatoria
- Aplicar estrictamente las variables CSS y reglas visuales definidas en **`ESTILOS.md`**.

## Qué debe hacerse
- [ ] **Actualizar `AuthService` y `RoleGuard`:** Leer el rol global (`rol_administrativo`) y los grupos/roles del usuario desde el JWT o endpoint de perfil para controlar el acceso a rutas.
- [ ] **Vista "Mi Perfil" (Todos los usuarios):** Formulario reactivo para que el usuario edite sus propios datos (`email`, `password`, `nombreCompleto`, `fechaNacimiento`, `telefono`, `genero`).
- [ ] **Panel "Mi Grupo" (Solo `JEFE_GRUPO`):**
  - Listado de miembros pertenecientes a su grupo.
  - Acciones para dar de alta, editar datos o desvincular subordinados del grupo.
- [ ] **Base de Panel Administrativo (`PROGRAMADOR` / Operadores):** Estructura inicial de menú/vista diferenciada para el equipo administrativo y de soporte.
