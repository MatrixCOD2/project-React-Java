# BE-04: Modelado de Grupos, Auditoría y Base de Facturación

## Objetivo
Implementar la arquitectura de pertenencia a grupos con jerarquía interna (`JEFE_GRUPO` y `MIEMBRO_NORMAL`), auditoría automática de registros y estructura inicial de facturación sobre la base de usuarios y roles globales creada en `BE-01`.

## Qué debe hacerse
- [ ] **Auditoría base (`Auditable`):** Configurar JPA Auditing para registrar automáticamente fecha de creación, fecha de modificación y usuario responsable (`created_by`, `updated_by`) en las entidades principales.
- [ ] **Tablas `grupo`, `rol_grupo` y relación (`usuario_grupo`):**
  - Crear entidad `Grupo` (ej. comunas, organizaciones).
  - Crear entidad `RolGrupo` con los perfiles internos: `JEFE_GRUPO` y `MIEMBRO_NORMAL`.
  - Crear tabla intermedia `usuario_grupo` que vincule a un `Usuario` con un `Grupo`, su `RolGrupo` asignado y un estado de membresía (`activo` / historial auditable ante conflictos o bajas).
- [ ] **Tabla `facturacion` (Estructura inicial):** Crear la entidad base vinculada a `Usuario` y `Grupo` (opcional) para dejar lista la relación en PostgreSQL.
- [ ] **Reglas iniciales de permisos en Endpoints:**
  - `MIEMBRO_NORMAL`: Solo puede consultar y editar sus propios datos personales (`email`, `password`, `nombreCompleto`, `fechaNacimiento`, `telefono`, `genero`).
  - `JEFE_GRUPO`: Puede dar de alta, editar datos y desvincular únicamente a usuarios subordinados pertenecientes a su mismo grupo.
  - `PROGRAMADOR` / `OPERADOR_ADMIN`: Acceso de gestión según nivel administrativo.
