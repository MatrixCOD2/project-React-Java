# Plan Maestro de Ejecución y Flujo de Trabajo

## ⚠️ REGLAS OBLIGATORIAS DE FLUJO Y GIT (LEER ANTES DE EMPEZAR)

1. **Ejecución secuencial:** Trabajar **una sola tarea a la vez** siguiendo el orden numérico indicado abajo.
2. **Notificación y revisión obligatoria:** **UNA VEZ FINALIZADA UNA TAREA, AVISAR AL USUARIO (YO) QUE ESTA ESTÁ FINALIZADA. UNA VEZ QUE SE VUELVA A REVISAR QUE SE CUMPLE TODO, SOLO AHÍ EL USUARIO (YO) PUEDE HACER EL PUSH.**
3. **Prohibición de Push automático:** **NO DEBE HACER NINGÚN `git push` SIN PEDIR PERMISO EXPRESO AL USUARIO.**
4. **Convención de Commits (SOLO COMO GUÍA):** Antes de realizar cualquier commit, revisar el archivo **`commitConventions.md`**. **IMPORTANTE:** Ese archivo es únicamente una **GUÍA de formato y estructura** tomada de otro proyecto; **NO copiar literalmente los ejemplos o nombres de commits de ese archivo**, ya que pertenecen a otro sistema. Redactar los mensajes siguiendo esa estructura, pero adaptados 100% a los cambios reales de este proyecto.
5. **Reglas de Diseño:** Para cualquier tarea de interfaz en el frontend, respetar obligatoriamente las variables y lineamientos definidos en **`ESTILOS.md`**.

---

## Orden de Ejecución de Tareas

### Fase 1: Backend (Java + Spring Boot)
- [ ] **1.** `BE-01-STACK-Y-ESTADO-ACTUAL.md` — Revisión de seguridad, encriptación, JWT y limpieza general.
- [ ] **2.** `BE-02-BD-POSTGRESQL.md` — Migración de H2 a PostgreSQL usando variables de entorno.
- [ ] **3.** `BE-03-CORS-Y-JWT-PAYLOAD.md` — Configuración de CORS para Angular y estructura de respuesta del Login.
- *(Pendiente)* `BE-04-ROLES-Y-PERMISOS.md` — Se integrará cuando se confirmen los nombres de los roles.

### Fase 2: Frontend (Angular + TypeScript)
- [ ] **4.** `FE-01-SETUP-Y-ESTRUCTURA.md` — Creación del proyecto Angular, entornos y estructura de carpetas.
- [ ] **5.** `FE-02-ESTILOS-Y-TEMA-CLARO-OSCURO.md` — Configuración de variables CSS (`ESTILOS.md`) y `ThemeService`.
- [ ] **6.** `FE-03-NAVBAR-Y-HOME.md` — Barra de navegación global (con interruptor de tema) y pantalla Home.
- [ ] **7.** `FE-04-PANTALLAS-LOGIN-Y-SIGNUP.md` — Formularios reactivos de acceso y registro con validaciones.
- [ ] **8.** `FE-05-AUTH-SERVICE-INTERCEPTOR-GUARDS.md` — Conexión con la API Java, manejo de JWT y protección de rutas.
- *(Pendiente)* `FE-06-VISTAS-POR-ROL.md` — Se integrará una vez definidos los roles en el backend.
