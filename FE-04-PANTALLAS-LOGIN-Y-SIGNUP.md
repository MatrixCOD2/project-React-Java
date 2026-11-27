# FE-04: Pantallas de Login y Sign Up (Formularios Reactivos)

## Objetivo
Desarrollar las vistas de acceso y registro de usuarios con validaciones en el cliente y buena experiencia de usuario, sincronizadas con los campos requeridos por el backend.

## Referencia Obligatoria
- Seguir estrictamente los lineamientos de formularios, estados visuales y variables CSS definidos en **`ESTILOS.md`** (prohibido usar colores hexadecimales fijos).

## Qué debe hacerse
- [ ] **Pantalla Login (`/login`):**
  - Usar `ReactiveFormsModule` con campos para correo electrónico y contraseña.
  - Validar campos obligatorios y formato de email válido antes de habilitar el envío.
  - Mostrar indicador de carga en el botón (estado `disabled` visualmente claro) mientras el backend responde, y alertas con `--error-color` si las credenciales fallan.
- [ ] **Pantalla Sign Up (`/signup`):**
  - Usar `ReactiveFormsModule` con los campos exactos requeridos por el backend: `nombreCompleto`, `email`, `fechaNacimiento`, `telefono`, `genero`, `password` y confirmación de contraseña (validando que ambas coincidan).
  - Mostrar mensaje de confirmación con `--success-color` al crearse la cuenta y redirigir fluidamente al Login.
- [ ] **Estilos y estructura de formularios (según `ESTILOS.md`):**
  - Contenedor centrado en tarjeta (`--bg-card`) con bordes redondeados suaves (`8px` a `12px`).
  - Etiquetas visibles por encima de cada input (no depender solo del *placeholder*) y estado `focus` resaltado con `--accent-primary`.
  - Diseño adaptable (*Mobile-first* o fluido) para escritorio y celular.
