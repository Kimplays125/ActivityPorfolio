# Portafolio Académico — Kimberly Daza Contreras

Sitio estático personal de **Kimberly Daza Contreras**, docente de primera infancia y estudiante de Licenciatura en Educación Infantil en la UNAD (Universidad Nacional Abierta y a Distancia), zona ZCBC – CEAD Fusagasugá, Cundinamarca.

🌐 **Sitio publicado:** [https://bfpard.github.io/ActivityPorfolio](https://bfpard.github.io/ActivityPorfolio)

---

## Contenido del sitio

| Sección | Descripción |
|---|---|
| **Acerca de mí** | Presentación personal de Kimberly. |
| **Maestros, infancias y contextos** | Material del curso organizado por fases (fase 2, 3 y 4), cada una con evidencias, cartografías, análisis y video resumen. Incluye también la página de Simulación con enlaces a documentos. |
| **LabInnova** | Espacio de equipo con los perfiles de las cuatro integrantes y un conjunto de juegos educativos interactivos enfocados en el aprendizaje de las vocales y la lectura en primera infancia. |

---

## Stack técnico

- **[Astro 7](https://astro.build)** — generación estática, sin SSR.
- **[Tailwind CSS 4](https://tailwindcss.com)** — integrado vía `@tailwindcss/vite` (sin `tailwind.config.js`).
- **TypeScript** en modo `strict`.
- **Node.js >= 22.12.0**
- Componentes `.astro` con `<script>` y `<style>` scoped. Sin frameworks de UI (React/Vue/Svelte).

---

## Comandos

Todos se ejecutan desde la raíz del proyecto:

| Comando | Acción |
|---|---|
| `npm install` | Instala dependencias |
| `npm run dev` | Servidor local en `localhost:4321` (con `--host`) |
| `npm run build` | Construye el sitio en `./dist/` |
| `npm run preview` | Previsualiza el build local |
| `npm run astro` | CLI de Astro (`astro add`, `astro check`, etc.) |

> **Windows:** no lances `npm run dev` como proceso bloqueante en scripts automáticos. Para validar cambios usa `npm run build`.

---

## Estructura del proyecto

```text
ActivityPorfolio/
├── astro.config.mjs              # site, base (/ActivityPorfolio), plugin Tailwind
├── package.json
├── .github/workflows/deploy.yml  # despliegue automático a GitHub Pages
├── public/
│   ├── favicon.ico / favicon.svg
│   ├── audio/cuento.mpeg
│   └── images/*.webp             # imágenes y evidencias
└── src/
    ├── assets/                   # SVGs decorativos
    ├── components/               # componentes .astro
    │   ├── AboutMe.astro
    │   ├── ActivityContent.astro # informe de fase (dirigido por props)
    │   ├── Dashboard.astro
    │   ├── Footer.astro
    │   ├── Header.astro
    │   └── VocalGame.astro
    ├── data/json/                # contenido en JSON
    │   ├── kimberly.json
    │   ├── kimberlyInnova.json
    │   ├── anaInnova.json
    │   ├── adrianaInnova.json
    │   ├── alejaInnova.json
    │   ├── headerDefault.json
    │   ├── headerinnova.json
    │   └── Maestros/
    │       ├── fase2.json
    │       ├── fase3.json
    │       ├── fase4.json
    │       └── simulacion.json
    ├── layouts/Layout.astro      # shell: head, Header, main (flex-1), Footer
    ├── pages/                    # rutas por archivos
    │   ├── index.astro                                        → /
    │   ├── cursos/maestros-infancias-contextos/
    │   │   ├── fase2.astro                                    → /cursos/.../fase2
    │   │   ├── fase3.astro                                    → /cursos/.../fase3
    │   │   ├── fase4.astro                                    → /cursos/.../fase4
    │   │   └── simulacion.astro                               → /cursos/.../simulacion
    │   └── labinnova/
    │       ├── index.astro                                    → /labinnova
    │       ├── integrantes/
    │       │   ├── kimberly-daza-contreras.astro
    │       │   ├── ana-matilde-lozano-reyes.astro
    │       │   ├── adriana-hernandez-barbosa.astro
    │       │   └── alejandra-galeano.astro
    │       └── games/
    │           ├── cuento/
    │           ├── cuestionario/
    │           ├── explora-vocales/
    │           ├── exploradores/
    │           ├── juego-vocal-ana/
    │           ├── memoria/
    │           ├── sonido-y-vocales/
    │           ├── vocales/
    │           └── vocales-viajeras/
    ├── styles/global.css         # @import tailwindcss
    └── types/                    # Profile, ProfileCard, vocalGame
```

---

## Patrones clave

### Agregar una fase de curso con evidencias completas

1. Crea `src/data/json/Maestros/faseN.json` con la forma `{ activityInfo, tableData }`.
2. Crea `src/pages/cursos/maestros-infancias-contextos/faseN.astro` que importe el JSON y lo pase a `<ActivityContent>`.
3. Actualiza el `href` correspondiente en `src/data/json/headerDefault.json`.

### Agregar una página de solo tabla (sin evidencias)

1. Crea el JSON con `{ tableData: { columns, rows } }`.
2. Crea la página `.astro` importando el JSON y usando directamente el markup de tabla (ver `simulacion.astro` como referencia).
3. Actualiza `headerDefault.json`.

### Base path

El base path `/ActivityPorfolio` está escrito a mano en los JSON de navegación, rutas de imágenes y atributos `href`. Al crear recursos nuevos, incluye siempre ese prefijo.

---

## Despliegue

El sitio se publica automáticamente en **GitHub Pages** al hacer push a la rama `master`, mediante `.github/workflows/deploy.yml` (`withastro/action` + `actions/deploy-pages`). También puede dispararse manualmente desde la pestaña Actions del repositorio.

Los slugs públicos (`/cursos/...`, `/labinnova/...`, `/labinnova/integrantes/...`, `/labinnova/games/...`) son contrato fijo: no renombrarlos.

---

## Tokens de color

| Token | Valor |
|---|---|
| Azul principal | `#6278FF` |
| Azul claro | `#D4E5F8` |
| Crema | `#F1E4D5` |
| Terracota | `#A64B2A` |
| Azul oscuro | `#0C2340` |
