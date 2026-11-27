# FE-03: Barra de Navegación (Navbar) y Pantalla Home

## Objetivo
Construir la estructura de navegación global y la pantalla de bienvenida inicial de la aplicación.

## Referencia Obligatoria
- Seguir estrictamente las variables CSS, tipografías y reglas visuales definidas en **`ESTILOS.md`** (prohibido usar colores hexadecimales fijos).

## Qué debe hacerse
- [ ] **Componente Navbar:**
  - Mostrar enlaces a `Home`, `Login` y `Sign Up` cuando el usuario no haya iniciado sesión.
  - Mostrar botón de `Cerrar sesión` (*Logout*) cuando exista una sesión activa.
  - Conectar el botón de cambio de tema (Claro/Oscuro) al `ThemeService` (creado en `FE-02`) para que esté accesible en todo momento.
- [ ] **Pantalla Home (`/home` o `/`):**
  - Diseño limpio, minimalista y responsivo utilizando tarjetas (`--bg-card`) y bordes sutiles (`--border-color`).
  - Mensaje de bienvenida claro y botones de acción directa (`--accent-primary`) hacia el inicio de sesión y registro.
