# BE-01: Revisión de Stack, Estado Actual y Adaptación Inicial de Auth

## Objetivo
Auditar el código existente del backend en Java (Spring Boot) antes de migrar la base de datos, asegurando que la base actual sea sólida y adaptando el registro/login a los nuevos campos y roles globales requeridos por el cliente.

## Qué debe hacerse
- [ ] **Revisar encriptación:** Verificar que el registro y el login utilicen `BCryptPasswordEncoder` (o equivalente seguro) y que nunca se guarden ni devuelvan contraseñas en texto plano.
- [ ] **Revisar generación y validación de JWT:** Confirmar que el filtro de seguridad valide correctamente la firma y la expiración del token en rutas protegidas.
- [ ] **Verificar manejo de errores:** Asegurar que las respuestas ante credenciales inválidas o datos duplicados devuelvan códigos HTTP claros (ej. `400`, `401`, `409`) y mensajes limpios en JSON, evitando errores `500` genéricos.
- [ ] **Ampliar entidad `Usuario` y Registro (`Sign Up`):** Agregar los campos requeridos por el cliente (`nombreCompleto`, `fechaNacimiento`, `telefono`, `genero`) manteniendo el email y la contraseña encriptada, y adaptar el DTO de entrada con sus validaciones.
- [ ] **Crear tabla `rol_administrativo` y precarga:** Implementar la entidad de roles globales (`PROGRAMADOR`, `OPERADOR_ADMIN`, `OPERADOR_WEB`, `OPERADOR_TELEFONICO`, `USUARIO`) con precarga automática al iniciar la app, asignando `USUARIO` por defecto al registrarse e incluyendo el rol en el JWT y respuesta del login.
- [ ] **Limpieza general:** Verificar que no queden clases de prueba sin usar, dependencias innecesarias o archivos temporales antes de migrar la base de datos.
