# BE-03: Configuración de CORS y Payload del Login/JWT

## Objetivo
Preparar el backend para comunicarse con el frontend en Angular sin bloqueos del navegador y entregar los datos necesarios de sesión.

## Qué debe hacerse
- [ ] **Configurar CORS en Spring Security:** Habilitar explícitamente el origen `http://localhost:4200` (puerto por defecto de Angular).
- [ ] **Métodos y cabeceras permitidas:** Permitir los métodos `GET`, `POST`, `PUT`, `DELETE`, `OPTIONS` y las cabeceras `Authorization` y `Content-Type`.
- [ ] **Respuesta estructurada del Login:** Asegurar que el endpoint de login devuelva un objeto JSON limpio con el token JWT y los datos básicos del usuario (email/nombre), dejando la estructura lista para incluir el campo `role` más adelante.
