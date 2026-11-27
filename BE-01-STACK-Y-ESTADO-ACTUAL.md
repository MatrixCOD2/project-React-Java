# BE-01: Revisión de Stack y Estado Actual

## Objetivo
Auditar el código existente del backend en Java (Spring Boot) antes de sumar nuevas integraciones, asegurando que la base actual sea sólida y esté limpia.

## Qué debe hacerse
- [ ] **Revisar encriptación:** Verificar que el registro y el login utilicen `BCryptPasswordEncoder` (o equivalente seguro) y que nunca se guarden ni devuelvan contraseñas en texto plano.
- [ ] **Revisar generación y validación de JWT:** Confirmar que el filtro de seguridad valide correctamente la firma y la expiración del token en rutas protegidas.
- [ ] **Verificar manejo de errores:** Asegurar que las respuestas ante credenciales inválidas o datos duplicados devuelvan códigos HTTP claros (ej. `400`, `401`, `409`) y mensajes limpios en JSON, evitando errores `500` genéricos.
- [ ] **Limpieza general:** Verificar que no queden clases de prueba sin usar, dependencias innecesarias o archivos temporales antes de migrar la base de datos.
