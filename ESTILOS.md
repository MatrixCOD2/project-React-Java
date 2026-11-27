# Guía de Estilos y Sistema de Temas (UI/UX)

## 1. Objetivo Visual
Mantener una interfaz limpia, minimalista y descansada para la vista, evitando contrastes extremos (como negro puro `#000000` sobre blanco puro `#FFFFFF`) para prevenir la fatiga visual tanto en usuarios finales como en el equipo administrativo.

---

## 2. Arquitectura de Temas (Claro / Oscuro)
- **Tema por defecto:** Modo Claro (*Nordic Mist*).
- **Alternancia (Theme Switcher):** Botón accesible desde la barra de navegación superior (*Navbar*) que permite cambiar entre modo claro y oscuro mediante un atributo en el documento (ej. `data-theme="dark"`).
- **Persistencia:** La elección del usuario debe guardarse en `localStorage` para mantener el tema seleccionado al recargar o volver a ingresar a la aplicación.
- **Implementación:** Uso estricto de **Variables CSS** globales (`:root` y `[data-theme="dark"]`). Prohibido usar colores hexadecimales fijos (*hardcoded*) dentro de los componentes.
- **Transiciones:** Aplicar una transición suave (`0.25s ease`) en colores de fondo y texto para evitar destellos bruscos al cambiar de modo.

---

## 3. Paleta de Colores

### Modo Claro por defecto ("Nordic Mist")

| Rol del Color | Variable Sugerida | Código Hex | Uso Principal |
| :--- | :--- | :--- | :--- |
| **Fondo Principal** | `--bg-main` | `#F4F6F8` | Fondo general de las pantallas (gris hielo suave) |
| **Fondo de Tarjetas** | `--bg-card` | `#FFFFFF` | Contenedores de formularios (Login, Sign Up) y cards |
| **Texto Principal** | `--text-primary` | `#1E293B` | Títulos, etiquetas y texto de lectura principal |
| **Texto Secundario** | `--text-secondary` | `#64748B` | Subtítulos, placeholders y textos de ayuda |
| **Primario (Acción)** | `--accent-primary` | `#3B6E8C` | Botones principales (Iniciar sesión, Registrarse) y enlaces |
| **Primario Hover** | `--accent-hover` | `#2C546C` | Estado *hover* de botones y enlaces activos |
| **Secundario / Acento** | `--accent-secondary` | `#5A8F7B` | Destacados suaves, badges (ej. rol VIP) |
| **Bordes e Inputs** | `--border-color` | `#CBD5E1` | Contornos de campos de texto y divisores sutiles |
| **Error** | `--error-color` | `#C85A53` | Mensajes de validación y alertas de fallo |
| **Éxito** | `--success-color` | `#4A8B71` | Confirmaciones de registro exitoso |

### Modo Oscuro ("Slate Dusk")

| Rol del Color | Variable Sugerida | Código Hex | Uso Principal |
| :--- | :--- | :--- | :--- |
| **Fondo Principal** | `--bg-main` | `#121619` | Fondo general de las pantallas (carbón azulado) |
| **Fondo de Tarjetas** | `--bg-card` | `#1C2226` | Contenedores de formularios y cards elevadas |
| **Texto Principal** | `--text-primary` | `#E2E8F0` | Títulos y texto principal (blanco hueso suave) |
| **Texto Secundario** | `--text-secondary` | `#94A3B8` | Subtítulos, placeholders y textos de ayuda |
| **Primario (Acción)** | `--accent-primary` | `#569CD6` | Botones principales y enlaces |
| **Primario Hover** | `--accent-hover` | `#4282B8` | Estado *hover* de botones y enlaces activos |
| **Secundario / Acento** | `--accent-secondary` | `#6BBF9B` | Destacados suaves, badges |
| **Bordes e Inputs** | `--border-color` | `#2D363D` | Contornos de campos de texto y divisores |
| **Error** | `--error-color` | `#E07A73` | Mensajes de validación y alertas de fallo |
| **Éxito** | `--success-color` | `#6BBF9B` | Confirmaciones de registro exitoso |

---

## 4. Tipografía y Espaciado
- **Fuente principal:** Fuentes limpias sin serifa del sistema (`system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif`) o tipografía moderna legible como `Inter`.
- **Jerarquía clara:** Títulos bien diferenciados, etiquetas de formularios visibles por encima de cada input (no depender solo del *placeholder*) y buen espaciado interno (*padding*) en botones y campos de texto para facilitar el uso en escritorio y móvil.

---

## 5. Lineamientos de Componentes (MVP)
- **Formularios (Login / Sign Up):** Centrados en pantalla dentro de una tarjeta (`--bg-card`) con bordes redondeados suaves (`8px` a `12px`) y sombra muy sutil en modo claro.
- **Estados visuales:**
  - *Focus* en inputs resaltado con `--accent-primary`.
  - Botones con estado deshabilitado (`disabled`) visualmente claro mientras se envía una petición al servidor o si el formulario es inválido.
- **Responsividad:** Diseño adaptable (*Mobile-first* o fluido) que funcione correctamente tanto en monitores de escritorio como en pantallas de celular.
