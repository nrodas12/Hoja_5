# 📘 README

## Proyecto: Hoja de Trabajo 5 – Desarrollo Web

Este proyecto corresponde a la **Hoja de Trabajo 5** del curso de Desarrollo Web.  
Se implementan estilos utilizando **SCSS** (Sass) y se compila a **CSS**.

### 📂 Archivos incluidos
- `HT5-2.html` → Estructura base en HTML.  
- `style.scss` → Hoja de estilos en **SCSS**, con variables, mixins y anidación.  
- `style.css` → Hoja de estilos compilada desde `style.scss`.  

### 🎨 Características de la hoja de estilos
1. **Variables**  
   - Definen colores, tamaños de fuente y márgenes.  
   - Ejemplo: `$color-primary`, `$font-size-h1`, `$space-2`.  

2. **Anidación en el header**  
   - Los estilos del encabezado (`.header`, `.header__title`, `.header__nav`, etc.) están organizados jerárquicamente en SCSS.  

3. **Mixin para enlaces de navegación**  
   - Se creó el mixin `nav-link` para aplicar estilos reutilizables a los `<a>` del menú.  

4. **Mixin para botones**  
   - Se creó el mixin `button($bg, $size)` que permite modificar:  
     - Color de fondo.  
     - Tamaño (`sm`, `md`, `lg`).  

5. **Footer**  
   - Usa variables para colores y tamaño de fuente.  
   - Estilo sencillo y centrado.  

### ▶️ Cómo compilar SCSS a CSS
Si tienes Sass instalado en tu equipo, puedes compilar con:

```bash
sass style.scss style.css
```

### 📸 Vista previa
El resultado final muestra:
- **Header** con título y menú de navegación.  
- **Sección principal** con un subtítulo, párrafo y botón estilizado.  
- **Footer** con texto centrado y fondo gris claro.  
