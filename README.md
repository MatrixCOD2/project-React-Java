# Sistema de Gestión de Usuarios, Grupos y Facturación

Aplicación web full-stack desarrollada con **Java (Spring Boot)** y **Angular (TypeScript)** para la administración de usuarios, gestión jerárquica de grupos (comunas/organizaciones), control de acceso basado en roles (RBAC), auditoría de registros y facturación.

---

## 🛠️ Stack Tecnológico

### Backend (`/BACKEND`)
* **Lenguaje:** Java
* **Framework:** Spring Boot & Spring Security
* **Autenticación:** JSON Web Tokens (**JWT**) + encriptación con `BCrypt`
* **Base de Datos:** PostgreSQL (migrando desde H2 en memoria)
* **Persistencia y Auditoría:** Spring Data JPA / Hibernate + JPA Auditing

### Frontend (`/FRONTEND`)
* **Framework:** Angular (TypeScript)
* **Estilos:** CSS puro con Variables CSS globales y soporte para **Modo Claro / Modo Oscuro** (*Nordic Mist* / *Slate Dusk*)
* **Formularios y Comunicación:** Reactive Forms, `HttpClient`, Interceptores JWT y Route Guards

---

## 👥 Modelo de Roles y Permisos

El sistema cuenta con un esquema de permisos en **dos niveles**:

1. **Roles Globales del Sistema (`rol_administrativo`):**
   * `PROGRAMADOR`: Superusuario con acceso total al sistema.
   * `OPERADOR_ADMIN`: Gestión administrativa general.
   * `OPERADOR_WEB`: Soporte y gestión vía web.
   * `OPERADOR_TELEFONICO`: Soporte y gestión telefónica.
   * `USUARIO`: Rol estándar asignado por defecto al registrarse.

2. **Roles dentro de Grupos (`rol_grupo`):**
   * `JEFE_GRUPO` *(ej. Jefe comunal)*: Puede dar de alta, editar datos y desvincular subordinados dentro de su propio grupo.
   * `MIEMBRO_NORMAL`: Puede consultar y editar únicamente sus propios datos personales.

---

## 📂 Estructura y Documentación del Proyecto

Toda la planificación, guías de diseño y tickets de desarrollo se encuentran documentados en la raíz del repositorio:

* **[`PLAN.md`](./PLAN.md)** — Plan maestro de ejecución, orden de tareas y reglas obligatorias de flujo Git.
* **[`ESTILOS.md`](./ESTILOS.md)** — Guía de diseño UI/UX, tipografías y paletas de colores Claro/Oscuro.
* **[`commitConventions.md`](./commitConventions.md)** — Guía de formato y convenciones para mensajes de commit.

### Tickets de Desarrollo
* **Backend:**
  * [`BE-01-STACK-Y-ESTADO-ACTUAL.md`](./BE-01-STACK-Y-ESTADO-ACTUAL.md) — Auditoría de seguridad, campos de usuario y roles globales.
  * [`BE-02-BD-POSTGRESQL.md`](./BE-02-BD-POSTGRESQL.md) — Migración a PostgreSQL y variables de entorno.
  * [`BE-03-CORS-Y-JWT-PAYLOAD.md`](./BE-03-CORS-Y-JWT-PAYLOAD.md) — Configuración de CORS y payload de autenticación.
  * [`BE-04-ROLES-GRUPOS-Y-AUDITORIA.md`](./BE-04-ROLES-GRUPOS-Y-AUDITORIA.md) — Grupos, jerarquía interna, auditoría y base de facturación.
* **Frontend:**
  * [`FE-01-SETUP-Y-ESTRUCTURA.md`](./FE-01-SETUP-Y-ESTRUCTURA.md) — Inicialización de Angular y arquitectura de carpetas.
  * [`FE-02-ESTILOS-Y-TEMA-CLARO-OSCURO.md`](./FE-02-ESTILOS-Y-TEMA-CLARO-OSCURO.md) — Variables CSS globales y *Theme Switcher*.
  * [`FE-03-NAVBAR-Y-HOME.md`](./FE-03-NAVBAR-Y-HOME.md) — Barra de navegación y pantalla de inicio.
  * [`FE-04-PANTALLAS-LOGIN-Y-SIGNUP.md`](./FE-04-PANTALLAS-LOGIN-Y-SIGNUP.md) — Formularios reactivos de acceso y registro.
  * [`FE-05-AUTH-SERVICE-INTERCEPTOR-GUARDS.md`](./FE-05-AUTH-SERVICE-INTERCEPTOR-GUARDS.md) — Gestión de sesión JWT, interceptor y protección de rutas.
  * [`FE-06-VISTAS-PERFIL-Y-GESTION-GRUPO.md`](./FE-06-VISTAS-PERFIL-Y-GESTION-GRUPO.md) — Edición de perfil y panel de gestión para Jefes de Grupo.

---

## ⚙️ Requisitos Previos (Entorno Local)

* **Java JDK** 17 o superior + **Maven** (o Gradle)
* **Node.js** (LTS) + **Angular CLI**
* **PostgreSQL** 14 o superior

### Variables de Entorno (Backend)
Para ejecutar el backend conectado a PostgreSQL, configurar las siguientes variables de entorno sin subir credenciales al repositorio:

```env
DB_URL=jdbc:postgresql://localhost:5432/nombre_base_datos
DB_USER=tu_usuario_postgres
DB_PASSWORD=tu_contraseña_postgres
JWT_SECRET=tu_clave_secreta_jwt
```
