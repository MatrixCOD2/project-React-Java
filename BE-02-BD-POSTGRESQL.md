# BE-02: Migración de Base de Datos a PostgreSQL

## Objetivo
Reemplazar la base de datos temporal en memoria (H2) por una conexión persistente a PostgreSQL de forma segura.

## Qué debe hacerse
- [ ] **Dependencias:** Agregar el driver oficial de PostgreSQL en el `pom.xml` (o `build.gradle`) y remover o aislar la dependencia de H2 para producción/desarrollo local.
- [ ] **Configuración de conexión:** Configurar `application.properties` (o `application.yml`) con el dialecto de PostgreSQL, la URL de conexión y la estrategia de actualización de esquema (`spring.jpa.hibernate.ddl-auto=update` para desarrollo).
- [ ] **Variables de entorno (Seguridad):** No escribir usuario, contraseña ni URL de base de datos directamente en los archivos versionados. Utilizar variables de entorno (ej. `${DB_URL}`, `${DB_USER}`, `${DB_PASSWORD}`) y asegurar que cualquier archivo `.env` esté incluido en el `.gitignore`.
- [ ] **Prueba de persistencia:** Levantar el servidor, registrar un usuario de prueba, reiniciar el backend y verificar que el registro sigue guardado en PostgreSQL.
