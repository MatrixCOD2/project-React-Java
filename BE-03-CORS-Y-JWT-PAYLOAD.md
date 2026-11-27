# BE-03: Configuración de CORS y Payload del Login/JWT

## Objetivo
Preparar el backend para comunicarse con el frontend en Angular sin bloqueos del navegador y verificar que la respuesta de sesión entregue todos los datos necesarios.

## Qué debe hacerse
- [ ] **Configurar CORS en Spring Security:** Habilitar explícitamente el origen `http://localhost:4200` (puerto por defecto de Angular).
- [ ] **Métodos y cabeceras permitidas:** Permitir los métodos `GET`, `POST`, `PUT`, `DELETE`, `OPTIONS` y las cabeceras `Authorization` y `Content-Type`.
- [ ] **Verificar respuesta estructurada del Login:** Confirmar que el endpoint de login devuelva un objeto JSON limpio con el token JWT, los datos básicos del usuario (`email`, `nombreCompleto`) y su `rol_administrativo` asignado.
