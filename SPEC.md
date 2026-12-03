# SPEC: Refactor de Planes (/planes) + Nueva Sección Cómo Trabajamos (/proceso)

## 1. Contexto y Principios Visuales
- **Estética:** Dark mode profundo (`#050505` / `#000000`), azul eléctrico (`#0044FF`), bordes sutiles (`#1F1F23` / `rgba(255, 255, 255, 0.08)`), glassmorphism oscuro (`rgba(15, 15, 20, 0.7)`), club/underground minimalista, 100% mobile-first.
- **Tipografía:**
  - Display / Condensada: `Anton` (`--font-head`)
  - Técnica / Metadatos: `IBM Plex Mono` (`--font-mono`)
  - Lectura / Features / Descripciones: `Plus Jakarta Sans` (`--font-sans`), tamaño mínimo `14px` (`0.875rem`), `line-height: 1.55`.
- **Soporte Bilingüe:** Todos los textos nuevos y modificados mantendrán atributos `data-es` / `data-en` o bloques `.lang-es-el` / `.lang-en-el`.
- **Restricciones Mobile:** Cero overflow horizontal en 375px–430px, touch targets mínimos de `44x44px`.

---

## 2. Tarea 1: Refactor de `#planes`
1. **Jerarquía Tipográfica:**
   - Mantener `--font-mono` / `--font-head` únicamente en: `[ESSENTIAL]`, `[PROFESSIONAL]`, `[GLOBAL]`, `USD`, `100` / `150` / `250`, `+ Dominio` / `Todo incluido`, títulos de plan, badge `MÁS ELEGIDO` y CTA `EMPEZAR →`.
   - Aplicar `--font-sans` (`Plus Jakarta Sans`) a `.plan-desc` y `.plan-list` con `font-size: 0.875rem` (`14px`), `line-height: 1.55` y `gap: 10px` entre ítems.
2. **Contraste y Limpieza:**
   - Eliminar todos los ítems `.plan-list-dim` tachados (`line-through`).
   - `.plan-desc` en `#A1A1AA`; `.plan-list li` en `#E4E4E7`.
   - Viñetas/checks SVG minimalistas en `#0044FF`.
   - Primera línea destacada tipo badge técnico en `PROFESSIONAL` (`Todo lo incluido en Essential +`) y `GLOBAL` (`Todo lo incluido en Professional +`) en `#60A5FA` / `#FFFFFF` semi-bold.
   - Alineación inferior exacta de `.btn-plan` mediante flexbox (`display: flex; flex-direction: column;` + `margin-top: auto`).

---

## 3. Tarea 2: Nueva Sección `#proceso` (Cómo Trabajamos)
1. **Ubicación y Navegación:**
   - Insertar `<section id="proceso">` inmediatamente antes de `<section id="planes">`.
   - Agregar enlace `/PROCESO` (`/PROCESS` en EN) en navbar desktop, menú mobile y footer.
2. **Estructura Visual:**
   - Header: Eyebrow `// WORKFLOW`, Título `CÓMO TRABAJAMOS`, Subtítulo en sans-serif `#A1A1AA`.
   - Grid de 4 tarjetas (`.workflow-grid`) conectadas por una línea técnica en `#0044FF` con glow sutil:
     - Desktop (`>= 1024px`): 4 columnas horizontales con línea conectora superior y nodos luminosos.
     - Tablet (`769px – 1023px`): 2x2 columnas limpias.
     - Mobile (`<= 768px`): Timeline vertical con línea conectora izquierda en `#0044FF` y nodos alineados.
   - Cada tarjeta (`.workflow-card`):
     - Fondo `rgba(15, 15, 20, 0.7)`, `backdrop-filter: blur(12px)`, borde `1px solid rgba(255, 255, 255, 0.08)`, hover con borde `#0044FF` y glow azul.
     - Micro-componente UI técnica en la parte superior:
       - `01 // MATERIAL`: Intake pills (`RAW.ZIP`, `SC_LINK`, `RIDER.PDF`) + barra de subida.
       - `02 // DISEÑO & DEV`: Mini wireframe modular de EPK con señal de grilla.
       - `03 // REVISIÓN`: Barra `STAGING` + toggle de validación.
       - `04 // DEPLOY`: Indicador `STATUS: ONLINE` con LED luminoso y barras de señal.
     - Paso en monospace azul eléctrico, título en display blanco y descripción en sans-serif `14px` `#A1A1AA`.
   - Cierre inferior: botón/link secundario `VER PLANES ↓` con scroll suave hacia `#planes`.

---

## 4. Archivos a Modificar
- `index.html`: Fuente `Plus Jakarta Sans`, links `/PROCESO`, nueva sección `#proceso`, refactor semántico de `#planes`, cache bust `styles.css?v=3.8.0`.
- `styles.css`: Variable `--font-sans`, estilos completos + responsive de `#proceso`, refactor tipográfico/contraste de `#planes`.
- `script.js`: Agregar `.workflow-card` al selector interactivo del precision cursor.
