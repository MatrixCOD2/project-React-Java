# FE-02: Configuración de Estilos Globales y Theme Switcher

## Objetivo
Implementar la arquitectura de estilos base y el sistema de alternancia entre Modo Claro y Modo Oscuro siguiendo las especificaciones definidas en `ESTILOS.md`.

## Referencia Obligatoria
- Consultar el archivo **`ESTILOS.md`** en la raíz del proyecto para obtener todos los códigos hexadecimales, nombres de variables CSS, tipografías y reglas visuales.

## Qué debe hacerse
- [ ] **Definir Variables CSS en `styles.css` (o `styles.scss`):** Declarar todas las variables de la paleta *Nordic Mist* bajo `:root` (tema por defecto) y las de la paleta *Slate Dusk* bajo `[data-theme="dark"]` según la tabla de `ESTILOS.md`.
- [ ] **Configurar estilos globales del `body`:** Aplicar `--bg-main`, `--text-primary`, la fuente base y la transición suave (`transition: background-color 0.25s ease, color 0.25s ease;`) para evitar destellos al cambiar de tema.
- [ ] **Crear servicio de Tema (`ThemeService`):** Implementar la lógica en Angular para:
  - Leer la preferencia guardada en `localStorage` al iniciar la aplicación (si no existe, iniciar en modo claro).
  - Alternar el atributo `data-theme="dark"` en el `<html>` o `<body>`.
  - Guardar automáticamente el nuevo estado en `localStorage` cada vez que el usuario cambie de tema.
- [ ] **Prohibición:** No utilizar colores fijos (*hardcoded*) en ningún archivo de estilos de los componentes; usar siempre las variables CSS globales.
