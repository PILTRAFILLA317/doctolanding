# PROMPT PARA CLAUDE CODE — Landing Page "Doctolingo"

## OBJETIVO

Crea una landing page completa, moderna y de alta calidad visual para **Doctolingo**, una app móvil de preparación del examen MIR (Médico Interno Residente) que aplica la metodología gamificada de Duolingo al estudio de medicina. El público objetivo son médicos recién graduados y estudiantes de medicina en España que se preparan para el MIR. Usa la skill ui-ux-pro-max.

---

## STACK TÉCNICO

- **Astro** (última versión estable) como framework principal
- **Tailwind CSS v4** con configuración mediante `@theme` en CSS (sin `tailwind.config.js`)
- Componentes Astro (`.astro`) por sección — un componente por sección
- Tipografías vía Google Fonts importadas en el layout base
- Sin frameworks JS adicionales (React, Vue, etc.) — interactividad con scripts vanilla dentro de componentes Astro
- Responsive: mobile-first, 375px / 768px / 1280px+
- Accesible: HTML semántico, contraste WCAG AA, atributos `alt`
- Skill Ui Ux Pro Max

### Estructura de archivos esperada

```
src/
├── layouts/
│   └── Layout.astro          # Layout base con <head>, fuentes, metadatos
├── pages/
│   └── index.astro           # Página principal que compone las secciones
├── styles/
│   └── global.css            # Tokens @theme de Tailwind v4 + estilos base
└── components/
    ├── Navbar.astro
    ├── Hero.astro
    ├── Features.astro
    ├── HowItWorks.astro
    ├── FAQ.astro
    └── Footer.astro
```

---

## SISTEMA DE DISEÑO — FUENTE DE VERDAD

Implementa este sistema de diseño extraído del análisis de la app. Defínelo como tokens en la capa `@theme` de Tailwind CSS v4 en `src/styles/global.css`.

### Paleta de colores (tokens exactos)

```css
@theme {
  --color-primary: #1E5BFF;        /* Azul principal: botones, progreso, nav activa */
  --color-primary-light: #EAF1FF;  /* Fondos suaves, chips, bloques informativos */
  --color-text-primary: #0B1220;   /* Texto principal */
  --color-text-secondary: #64748B; /* Texto secundario */
  --color-border: #E2E8F0;         /* Bordes y separadores */
  --color-success: #16A34A;        /* Feedback positivo / respuesta correcta */
  --color-error: #DC2626;          /* Errores / respuesta incorrecta */
  --color-surface: #FFFFFF;        /* Superficies de tarjetas */
  --color-bg: #F8FAFF;             /* Fondo general de página */
}
```

### Tipografía

La app usa `SF Pro Display`. En la web, aplica este par tipográfico equivalente:
- **Plus Jakarta Sans** — display, titulares, números grandes
- **DM Sans** — body, UI, descripciones

Importa ambas desde Google Fonts en el `<head>` del layout con `preconnect` y `rel="preload"`.

```css
@theme {
  --font-display: 'Plus Jakarta Sans', sans-serif;
  --font-body: 'DM Sans', sans-serif;
}
```

### Espaciado y radios

```css
@theme {
  --radius-card: 20px;     /* Radio de tarjetas — igual que AppCard de la app */
  --radius-btn: 14px;      /* Radio de botones principales */
  --radius-pill: 9999px;   /* Pills / badges */
}
```

### Filosofía visual
- Interfaz **limpia, clara y educativa**: "calma + productividad"
- Tarjetas con bordes redondeados prominentes (20px), sombra ligera (`0 2px 12px rgba(0,0,0,0.06)`)
- Jerarquía fuerte: titulares grandes en `--font-display`, CTAs en azul primario
- Espaciado generoso (padding base 24px, secciones 96px vertical)
- **Azul primario** para acciones; **azul claro** para superficies secundarias; **verde/rojo** para feedback

---

## SECCIONES REQUERIDAS

### 1. NAVBAR (`Navbar.astro`)

- Logo: SVG inline de estetoscopio estilizado + texto "Doctolingo" en `--font-display` bold
- Links: `Cómo funciona`, `Funcionalidades`, `FAQ` — suaves, texto `--color-text-secondary`, hover `--color-text-primary`
- CTA: **"Empieza gratis"** — fondo `--color-primary`, texto blanco, `border-radius: var(--radius-btn)`, padding `10px 22px`
- `position: sticky; top: 0; z-index: 50`
- Al scroll, clase `scrolled` añadida vía JS: activa `backdrop-blur-md`, `bg-white/80` y `border-b` con `--color-border`
- En móvil: menú hamburguesa que despliega los links verticalmente

### 2. HERO (`Hero.astro`)

**Copy:**
- **Headline:** "Aprueba el MIR. Una pregunta a la vez."
  - Tipografía: `--font-display`, ~56px desktop / 36px móvil, peso 800, color `--color-text-primary`
  - La palabra "MIR" o "pregunta" puede tener color `--color-primary` para énfasis
- **Subheadline:** "Doctolingo aplica la metodología de Duolingo a la preparación MIR. Sesiones cortas, repaso inteligente y gamificación que te mantienen constante."
  - `--font-body`, 18px, color `--color-text-secondary`, max-width 520px
- **CTAs** (en fila, gap 12px):
  - Primario: "Descarga gratis" — fondo `--color-primary`, texto blanco, sombra `0 4px 20px rgba(30,91,255,0.35)`, hover `scale(1.03)`
  - Secundario: "Ver cómo funciona" — borde 1.5px `--color-primary`, texto `--color-primary`, fondo transparente
- **Indicadores de credibilidad** (debajo de CTAs, en fila con separadores `·`):
  - ⭐ 4.9 en App Store · 🔥 +5.200 médicos · 🏆 #1 App MIR 2025

**Mockup del teléfono (CSS puro, sin imágenes):**

Dibuja un smartphone moderno completamente en CSS/HTML:
- Cuerpo: `border-radius: 48px`, fondo `#0B1220`, sombra `0 32px 80px rgba(0,0,0,0.35)`, ancho ~280px
- Dynamic Island: óvalo negro centrado arriba, ~126px × 34px
- Pantalla: fondo `--color-bg`, padding interior, `border-radius: 40px`

Dentro de la pantalla, muestra esta UI hardcodeada (fiel al análisis):

```
┌─────────────────────────────┐
│  Hola, María 👋              │  ← greeting, --font-display, bold
│                             │
│  [🔥 12]  [⚡ 340 XP]        │  ← StatPills: bg --color-primary-light, text --color-primary
├─────────────────────────────┤
│  Lección de hoy             │  ← SectionHeader
│  Cardiología — Unidad 3     │
│  ████████░░░  65%           │  ← barra progreso, fill --color-primary
├─────────────────────────────┤
│  ¿Cuál es el tratamiento    │  ← pregunta en tarjeta (AppCard)
│  de 1ª elección en IAM      │
│  con elevación ST?          │
│                             │
│  ○ Heparina IV              │  ← opción normal: borde --color-border
│  ● Reperfusión primaria  ✓  │  ← opción correcta: bg --color-success/10, borde --color-success, tick verde
│  ○ Fibrinolisis             │
│  ○ IECA + betabloqueante    │
└─────────────────────────────┘
```

Aplica al teléfono: leve reflejo en la esquina superior izquierda de la pantalla (`radial-gradient` blanco al 8% de opacidad). Anima la entrada con `translateY(40px) opacity(0)` → normal al cargar.

**Layout:**
- Desktop: dos columnas (`grid grid-cols-2`), copy a la izquierda, teléfono a la derecha centrado
- Móvil: columna única, copy arriba, teléfono centrado debajo
- Fondo `--color-bg` con patrón de puntos muy sutil en CSS (`radial-gradient` repetido)

### 3. FUNCIONALIDADES (`Features.astro`)

**Encabezado:**
- Título: "Todo lo que necesitas para el MIR"
- Subtítulo: "Diseñado por y para médicos que se preparan en serio"

**6 tarjetas** en grid (3×2 desktop / 2×3 tablet / 1 col móvil):

| Ícono SVG | Título | Descripción |
|---|---|---|
| 🧠 | Repaso inteligente | Consolida automáticamente tus errores y preguntas marcadas. Nunca olvides lo que más te cuesta. |
| 🔥 | Racha diaria | Mantén tu racha de estudio como en Duolingo. La constancia es lo que gana el MIR. |
| ⚡ | XP y niveles | Gana puntos de experiencia con cada sesión. Sube de nivel y compite contigo mismo. |
| 📊 | Análisis de progreso | Gráfico semanal de precisión, top 5 puntos débiles y KPIs globales de tu preparación. |
| 🏥 | Módulos por especialidad | Cardiología, Neurología, Infecciosas y más. Con etiquetas "Alta rentabilidad" y "Trampa MIR". |
| 💡 | Feedback con IA | Cada pregunta incluye mini-teoría y la explicación de por qué las otras opciones son incorrectas. |

**Estilo de tarjetas:**
- Fondo `--color-surface`, borde 1px `--color-border`, `border-radius: var(--radius-card)`, padding 28px
- Ícono en círculo de fondo `--color-primary-light`, tamaño 48px
- Hover: borde `--color-primary`, sombra `0 8px 32px rgba(30,91,255,0.12)`, `translateY(-4px)`, transición `0.25s ease`
- Animación de entrada escalonada: `IntersectionObserver` + `--delay` CSS custom property (0, 80, 160, 240, 320, 400ms)

### 4. CÓMO FUNCIONA (`HowItWorks.astro`)

**Encabezado:**
- Título: "De cero a MIR en tres pasos"
- Subtítulo: "Sesiones cortas y repetibles. Sin agobios."

**3 pasos:**

1. **Configura tu plan** — Indica tu fecha MIR, especialidades y minutos diarios. Doctolingo adapta el ritmo a ti con un onboarding guiado.
2. **Practica cada día** — Responde preguntas tipo MIR con feedback inmediato, mini-teoría y explicación de por qué las otras opciones son incorrectas.
3. **Analiza y mejora** — Revisa tus puntos débiles con el gráfico semanal, mantén tu racha y sube de nivel con cada sesión.

**Estilo:**
- Número de paso: tipografía `--font-display`, ~80px, color `--color-primary`, opacidad 15%, actuando como elemento decorativo de fondo
- Encima del número: ícono + título + descripción
- **Desktop:** tres columnas conectadas por línea horizontal SVG con puntos o flechas entre ellas
- **Móvil:** timeline vertical con línea a la izquierda y punto de color en cada paso

### 5. FAQ (`FAQ.astro`)

**Título:** "Preguntas frecuentes"

**6 preguntas** en acordeón con `<details>`/`<summary>` nativo (máxima accesibilidad):

1. **¿Cuántas preguntas tiene el banco?** — Incluye preguntas de MIR reales de los últimos años, organizadas por especialidad y dificultad. Se actualiza tras cada nuevo examen MIR.
2. **¿Cuánto tiempo al día necesito?** — Con 15-20 minutos diarios es suficiente. Puedes configurar tu objetivo en el onboarding y activar recordatorios diarios.
3. **¿Funciona sin conexión?** — Sí. Las sesiones y el repaso funcionan completamente offline. El progreso se sincroniza al recuperar conexión.
4. **¿Es gratuita o tiene suscripción?** — Puedes empezar gratis con módulos básicos. El plan Pro desbloquea todos los módulos, el simulacro semanal y estadísticas avanzadas.
5. **¿En qué se diferencia de otras apps MIR?** — Aplica la metodología de Duolingo: micro-sesiones, rachas, XP, repaso por errores y feedback con IA. No es un banco de preguntas pasivo.
6. **¿Está disponible para iOS y Android?** — Sí, en App Store y Google Play. También puedes acceder desde la web.

**Estilo:**
- Cada ítem: fondo `--color-surface`, borde 1px `--color-border`, `border-radius: 12px`, `margin-bottom: 8px`
- `<summary>`: `font-weight: 600`, color `--color-text-primary`, cursor pointer, flecha SVG que rota 180° al abrirse
- Al abrirse (`details[open]`): borde izquierdo 3px `--color-primary`, fondo `--color-primary-light` muy suave
- Animar apertura con `interpolate-size: allow-keywords` + `height: 0 → auto` o fallback `max-height`

### 6. FOOTER (`Footer.astro`)

- Logo + tagline: "El MIR, un caso clínico a la vez."
- Grid dos columnas: links legales (Privacidad, Términos, Contacto) + badges App Store / Google Play (SVG inline estilizados)
- Iconos de redes: Instagram, TikTok (SVG inline)
- Fondo `--color-text-primary` (`#0B1220`), texto `#94A3B8`, links hover `white`
- Separador superior con `border-top: 1px solid rgba(255,255,255,0.08)`
- Copyright: `© 2025 Doctolingo. Hecho con 🩺 en España.`

---

## ANIMACIONES Y MICROINTERACCIONES

Implementa un script global en `Layout.astro` que gestione:

```js
// IntersectionObserver para animaciones de entrada
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('is-visible');
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.15 });

document.querySelectorAll('[data-animate]').forEach(el => observer.observe(el));
```

CSS base para animaciones:
```css
[data-animate] {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 0.5s ease, transform 0.5s ease;
  transition-delay: var(--delay, 0ms);
}
[data-animate].is-visible {
  opacity: 1;
  transform: translateY(0);
}
```

- **Contador animado** en el hero: el número "5.200" cuenta desde 0 con `requestAnimationFrame` al entrar en viewport
- **Navbar:** `scroll` event que añade/quita clase `scrolled` al `<nav>`
- **Hover botón CTA:** `scale(1.03)` + sombra intensificada
- **FAQ:** animación CSS nativa con `<details>`

---

## METADATOS Y SEO

En `Layout.astro`, incluye en el `<head>`:

```html
<title>Doctolingo — Prepara el MIR con método</title>
<meta name="description" content="Doctolingo aplica la metodología Duolingo a la preparación MIR. Sesiones cortas, repaso inteligente y gamificación. Descárgala gratis." />
<meta property="og:title" content="Doctolingo — Prepara el MIR con método" />
<meta property="og:description" content="Prepara el MIR con sesiones cortas, repaso inteligente y gamificación." />
<meta property="og:type" content="website" />
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
```

---

## REQUISITOS DE CALIDAD

- Sin `!important` salvo caso excepcional justificado
- HTML semántico: `<header>`, `<main>`, `<section id="...">`, `<footer>`
- Todos los SVGs de iconos deben ser inline (no URLs externas de imágenes)
- Verifica que `npm run dev` y `npm run build` pasen sin errores ni warnings críticos
- El scroll suave entre secciones debe funcionar con `scroll-behavior: smooth` en `:root`
